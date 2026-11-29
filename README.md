import json
import os
import shutil
import time
from datetime import datetime
from pathlib import Path
from typing import Any, Dict, List, Optional

import requests
from apscheduler.schedulers.background import BackgroundScheduler
from fastapi import FastAPI
from fastapi.responses import HTMLResponse
from fastapi.staticfiles import StaticFiles
from google import genai
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
from pydantic import BaseModel

app = FastAPI(title="AI Mission Control — Multi-Channel Auto-Publisher")

YT_SCOPES = ["https://www.googleapis.com/auth/youtube.upload"]
QUEUE_DIR = Path(os.getenv("VIDEO_QUEUE_DIR", "video_queue"))
PUBLISHED_DIR = QUEUE_DIR / "published"
QUEUE_DIR.mkdir(parents=True, exist_ok=True)
PUBLISHED_DIR.mkdir(parents=True, exist_ok=True)

# Serves queued videos publicly if PUBLIC_BASE_URL points to this server
app.mount("/media", StaticFiles(directory=str(QUEUE_DIR)), name="media")

AGENTS: List[Dict[str, str]] = [
    {"name": "Rudra", "role": "CEO Orchestrator", "status": "Active"},
    {"name": "Nova", "role": "AI Copy & Hook Strategist (Gemini)", "status": "Ready"},
    {"name": "Reel", "role": "Video Queue Manager", "status": "Monitoring"},
    {"name": "Spark", "role": "Multi-Channel Publisher", "status": "Scheduled"},
    {"name": "Oracle", "role": "Audit & Status Logger", "status": "Online"},
]

ACTIVITY_LOG: List[Dict[str, str]] = [
    {
        "time": datetime.now().strftime("%H:%M:%S"),
        "agent": "Rudra (CEO)",
        "message": "Mission Control initialized. Multi-channel scheduler & Gemini copywriter armed.",
    }
]


def log_event(agent: str, message: str) -> None:
    ACTIVITY_LOG.insert(
        0,
        {
            "time": datetime.now().strftime("%H:%M:%S"),
            "agent": agent,
            "message": message,
        },
    )
    del ACTIVITY_LOG[150:]


def load_channels_config() -> Dict[str, List[Dict[str, str]]]:
    raw = os.getenv("CHANNELS_CONFIG", "")
    if raw:
        try:
            data = json.loads(raw)
            return {
                "youtube": data.get("youtube", []),
                "instagram": data.get("instagram", []),
            }
        except json.JSONDecodeError as exc:
            log_event("Oracle (Audit)", f"Invalid CHANNELS_CONFIG JSON: {exc}")

    # Fallback single-channel env vars
    yt_list = []
    if os.path.exists(os.getenv("YT_CLIENT_SECRETS", "client_secret.json")):
        yt_list.append(
            {
                "name": "Default YouTube",
                "client_secrets": os.getenv("YT_CLIENT_SECRETS", "client_secret.json"),
                "token_file": os.getenv("YT_TOKEN_FILE", "yt_token.json"),
            }
        )

    ig_list = []
    if os.getenv("IG_USER_ID") and os.getenv("IG_ACCESS_TOKEN"):
        ig_list.append(
            {
                "name": "Default Instagram",
                "ig_user_id": os.getenv("IG_USER_ID", ""),
                "access_token": os.getenv("IG_ACCESS_TOKEN", ""),
            }
        )

    return {"youtube": yt_list, "instagram": ig_list}


def generate_ai_metadata(topic_hint: str) -> Dict[str, str]:
    api_key = os.getenv("GEMINI_API_KEY", "")
    if not api_key:
        log_event("Nova (AI Strategist)", "GEMINI_API_KEY not set; using fallback metadata.")
        return {
            "yt_title": f"{topic_hint} #shorts",
            "yt_description": f"{topic_hint}\n\nSubscribe for daily updates! #shorts #ai",
            "ig_caption": f"{topic_hint} 🚀✨\n\n#reels #daily #trending",
        }

    try:
        client = genai.Client(api_key=api_key)
        prompt = (
            f"You are Nova, an expert social media strategist. Generate high-retention metadata "
            f"for a short vertical video based on this topic/filename: '{topic_hint}'.\n"
            f"Return ONLY valid JSON with exact keys: "
            f"'yt_title' (under 70 chars, punchy, include #shorts), "
            f"'yt_description' (2 short lines + 5 relevant hashtags), "
            f"'ig_caption' (engaging hook + CTA + 8 relevant hashtags)."
        )
        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt,
        )
        text = response.text.strip().removeprefix("```json").removeprefix("```").removesuffix("```").strip()
        parsed = json.loads(text)
        log_event("Nova (AI Strategist)", f"Generated AI title: '{parsed.get('yt_title', topic_hint)}'")
        return {
            "yt_title": parsed.get("yt_title", f"{topic_hint} #shorts")[:95],
            "yt_description": parsed.get("yt_description", topic_hint),
            "ig_caption": parsed.get("ig_caption", topic_hint),
        }
    except Exception as exc:
        log_event("Nova (AI Strategist)", f"Gemini generation failed ({exc}); using fallback.")
        return {
            "yt_title": f"{topic_hint} #shorts",
            "yt_description": f"{topic_hint}\n\n#shorts",
            "ig_caption": f"{topic_hint}\n\n#reels",
        }


def get_youtube_client(client_secrets: str, token_file: str):
    creds = None
    if os.path.exists(token_file):
        creds = Credentials.from_authorized_user_file(token_file, YT_SCOPES)

    if not creds or not creds.valid:
        if creds and creds.expired and creds.refresh_token:
            creds.refresh(Request())
        else:
            flow = InstalledAppFlow.from_client_secrets_file(client_secrets, YT_SCOPES)
            creds = flow.run_local_server(port=0)
        with open(token_file, "w", encoding="utf-8") as f:
            f.write(creds.to_json())

    return build("youtube", "v3", credentials=creds)


def upload_to_youtube(
    channel_cfg: Dict[str, str],
    file_path: str,
    title: str,
    description: str,
    privacy: str = "public",
) -> str:
    youtube = get_youtube_client(channel_cfg["client_secrets"], channel_cfg["token_file"])
    body = {
        "snippet": {
            "title": title,
            "description": description,
            "categoryId": "22",
        },
        "status": {
            "privacyStatus": privacy,
            "selfDeclaredMadeForKids": False,
        },
    }
    media = MediaFileUpload(file_path, chunksize=1024 * 1024, resumable=True)
    request = youtube.videos().insert(part="snippet,status", body=body, media_body=media)

    response = None
    while response is None:
        _, response = request.next_chunk()

    video_id = response.get("id", "")
    if not video_id:
        raise RuntimeError(f"Unexpected YouTube response: {response}")
    return video_id


def upload_to_instagram_reel(
    account_cfg: Dict[str, str],
    video_url: str,
    caption: str,
) -> str:
    ig_user_id = account_cfg["ig_user_id"]
    access_token = account_cfg["access_token"]

    create_url = f"[https://graph.facebook.com/v21.0/](https://graph.facebook.com/v21.0/){ig_user_id}/media"
    create_res = requests.post(
        create_url,
        data={
            "media_type": "REELS",
            "video_url": video_url,
            "caption": caption,
            "access_token": access_token,
        },
        timeout=30,
    )
    create_res.raise_for_status()
    container_id = create_res.json().get("id")
    if not container_id:
        raise RuntimeError(f"IG container creation failed: {create_res.text}")

    status_url = f"[https://graph.facebook.com/v21.0/](https://graph.facebook.com/v21.0/){container_id}"
    for _ in range(36):
        status_res = requests.get(
            status_url,
            params={"fields": "status_code", "access_token": access_token},
            timeout=30,
        )
        status_res.raise_for_status()
        code = status_res.json().get("status_code")
        if code == "FINISHED":
            break
        if code == "ERROR":
            raise RuntimeError(f"IG container processing error: {status_res.text}")
        time.sleep(5)

    publish_url = f"[https://graph.facebook.com/v21.0/](https://graph.facebook.com/v21.0/){ig_user_id}/media_publish"
    pub_res = requests.post(
        publish_url,
        data={"creation_id": container_id, "access_token": access_token},
        timeout=30,
    )
    pub_res.raise_for_status()
    return pub_res.json().get("id", container_id)


def pick_next_queued_video() -> Optional[Path]:
    videos = sorted(QUEUE_DIR.glob("*.mp4"), key=lambda p: p.stat().st_mtime)
    return videos[0] if videos else None


class PublishPayload(BaseModel):
    video_path: str = ""
    video_url: str = ""
    topic_hint: str = ""
    use_ai_copy: bool = True
    manual_title: str = ""
    manual_caption: str = ""
    privacy: str = "public"
    archive_after: bool = True


def run_daily_publish_job(payload: Optional[PublishPayload] = None) -> Dict[str, Any]:
    data = payload or PublishPayload(
        video_path=os.getenv("DAILY_VIDEO_PATH", ""),
        video_url=os.getenv("DAILY_VIDEO_URL", ""),
        topic_hint=os.getenv("DAILY_TOPIC_HINT", ""),
        use_ai_copy=True,
        privacy=os.getenv("YT_PRIVACY", "public"),
        archive_after=True,
    )

    queued_file: Optional[Path] = None
    video_path = data.video_path
    video_url = data.video_url

    if not video_path:
        queued_file = pick_next_queued_video()
        if queued_file:
            video_path = str(queued_file)
            log_event("Reel (Queue)", f"Selected queued video: {queued_file.name}")
            base_url = os.getenv("PUBLIC_BASE_URL", "").rstrip("/")
            if base_url and not video_url:
                video_url = f"{base_url}/{queued_file.name}"

    topic = (
        data.topic_hint
        or (Path(video_path).stem.replace("_", " ").replace("-", " ") if video_path else "")
        or f"Daily Drop {datetime.now().strftime('%Y-%m-%d')}"
    )

    if data.use_ai_copy:
        meta = generate_ai_metadata(topic)
    else:
        meta = {
            "yt_title": data.manual_title or topic,
            "yt_description": data.manual_caption or topic,
            "ig_caption": data.manual_caption or topic,
        }

    channels = load_channels_config()
    results: Dict[str, Any] = {"metadata": meta, "youtube": [], "instagram": []}

    # 1. Publish to all configured YouTube channels
    if video_path and os.path.exists(video_path):
        if not channels["youtube"]:
            log_event("Spark (Publisher)", "No YouTube channels configured.")
        for ch in channels["youtube"]:
            ch_name = ch.get("name", "YouTube Channel")
            try:
                vid_id = upload_to_youtube(
                    ch, video_path, meta["yt_title"], meta["yt_description"], data.privacy
                )
                results["youtube"].append({"channel": ch_name, "status": "uploaded", "video_id": vid_id})
                log_event("Spark (Publisher)", f"[{ch_name}] YouTube uploaded (ID: {vid_id})")
            except Exception as exc:
                results["youtube"].append({"channel": ch_name, "status": "error", "error": str(exc)})
                log_event("Spark (Publisher)", f"[{ch_name}] YouTube failed: {exc}")
    else:
        log_event("Reel (Queue)", "No local video file found for YouTube upload.")

    # 2. Publish to all configured Instagram accounts
    if video_url:
        if not channels["instagram"]:
            log_event("Spark (Publisher)", "No Instagram accounts configured.")
        for acc in channels["instagram"]:
            acc_name = acc.get("name", "Instagram Account")
            try:
                media_id = upload_to_instagram_reel(acc, video_url, meta["ig_caption"])
                results["instagram"].append({"account": acc_name, "status": "published", "media_id": media_id})
                log_event("Spark (Publisher)", f"[{acc_name}] Instagram Reel published (ID: {media_id})")
            except Exception as exc:
                results["instagram"].append({"account": acc_name, "status": "error", "error": str(exc)})
                log_event("Spark (Publisher)", f"[{acc_name}] Instagram failed: {exc}")
    else:
        log_event("Reel (Queue)", "No public video_url available for Instagram Reels.")

    # Move processed queue file to published/ so tomorrow picks the next video
    if queued_file and queued_file.exists() and data.archive_after:
        dest = PUBLISHED_DIR / f"{datetime.now().strftime('%Y%m%d_%H%M%S')}_{queued_file.name}"
        shutil.move(str(queued_file), str(dest))
        log_event("Reel (Queue)", f"Archived {queued_file.name} -> published/")

    return results


scheduler = BackgroundScheduler()
scheduler.add_job(run_daily_publish_job, "cron", hour=18, minute=0)
scheduler.start()


@app.on_event("shutdown")
def shutdown_event():
    scheduler.shutdown(wait=False)


@app.post("/api/publish-now")
def api_publish_now(payload: PublishPayload):
    return run_daily_publish_job(payload)


@app.get("/api/state")
def api_state():
    channels = load_channels_config()
    queued = [p.name for p in sorted(QUEUE_DIR.glob("*.mp4"), key=lambda p: p.stat().st_mtime)]
    return {
        "agents": AGENTS,
        "logs": ACTIVITY_LOG,
        "queued_videos": queued,
        "youtube_channels": [c.get("name", "YT") for c in channels["youtube"]],
        "instagram_accounts": [a.get("name", "IG") for a in channels["instagram"]],
    }


@app.get("/", response_class=HTMLResponse)
def dashboard():
    channels = load_channels_config()
    yt_names = ", ".join(c.get("name", "YT") for c in channels["youtube"]) or "None configured"
    ig_names = ", ".join(a.get("name", "IG") for a in channels["instagram"]) or "None configured"
    queued = [p.name for p in sorted(QUEUE_DIR.glob("*.mp4"), key=lambda p: p.stat().st_mtime)]

    agent_cards = "".join(
        f"""
        <div style="border:1px solid #2b3142;background:#151924;padding:14px;border-radius:10px;min-width:180px;flex:1;">
          <div style="font-weight:700;color:#fff;">{a['name']}</div>
          <div style="font-size:12px;color:#9aa4bf;">{a['role']}</div>
          <div style="margin-top:8px;font-size:12px;color:#4ade80;">● {a['status']}</div>
        </div>
        """
        for a in AGENTS
    )
    log_rows = "".join(
        f"<div style='padding:8px 0;border-bottom:1px solid #222838;font-size:13px;'>"
        f"<span style='color:#60a5fa;'>[{item['time']}]</span> "
        f"<strong>{item['agent']}</strong>: {item['message']}</div>"
        for item in ACTIVITY_LOG
    )
    return f"""
    <!doctype html>
    <html>
      <head>
        <title>AI Mission Control — Multi-Channel</title>
        <meta name="viewport" content="width=device-width, initial-scale=1" />
      </head>
      <body style="font-family:system-ui,sans-serif;background:#0c0f17;color:#e5e7eb;margin:0;padding:24px;">
        <h1 style="margin:0 0 6px;">MISSION CONTROL — Multi-Channel AI Publisher</h1>
        <p style="color:#9aa4bf;margin:0 0 18px;">
          Auto-runs daily at 18:00 &bull; <strong>YouTube:</strong> {yt_names} &bull; <strong>Instagram:</strong> {ig_names}
        </p>

        <div style="display:flex;flex-wrap:wrap;gap:12px;margin-bottom:20px;">{agent_cards}</div>

        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:16px;margin-bottom:20px;">
          <div style="border:1px solid #2b3142;background:#151924;padding:16px;border-radius:10px;">
            <h3 style="margin-top:0;">Trigger Multi-Channel Run</h3>
            <div style="display:flex;flex-direction:column;gap:8px;">
              <input id="vpath" placeholder="Local MP4 path (blank = auto-pick from video_queue/)" style="padding:8px;border-radius:6px;border:1px solid #334155;background:#0f172a;color:#fff;" />
              <input id="vurl" placeholder="Public MP4 URL for Instagram Reels" style="padding:8px;border-radius:6px;border:1px solid #334155;background:#0f172a;color:#fff;" />
              <input id="topic" placeholder="Topic hint for Gemini AI (optional)" style="padding:8px;border-radius:6px;border:1px solid #334155;background:#0f172a;color:#fff;" />
              <label style="font-size:13px;color:#cbd5e1;">
                <input id="use_ai" type="checkbox" checked /> Let Nova (Gemini AI) generate title, description & hashtags
              </label>
              <button onclick="triggerRun()" style="padding:10px 16px;background:#2563eb;color:#fff;border:none;border-radius:6px;font-weight:600;cursor:pointer;">
                Publish to All Channels Now
              </button>
            </div>
          </div>

          <div style="border:1px solid #2b3142;background:#151924;padding:16px;border-radius:10px;">
            <h3 style="margin-top:0;">Video Queue (<code>./video_queue</code>)</h3>
            <p style="font-size:13px;color:#9aa4bf;margin-top:0;">Drop .mp4 files here; 1 video is posted & archived daily.</p>
            <div id="queueList" style="font-size:13px;color:#e2e8f0;">
              {"".join(f"<div>• {q}</div>" for q in queued) or "<span style='color:#64748b;'>No .mp4 files in queue.</span>"}
            </div>
          </div>
        </div>

        <div style="border:1px solid #2b3142;background:#151924;padding:16px;border-radius:10px;">
          <h3 style="margin-top:0;">Live Agent Activity Log</h3>
          <div id="logs">{log_rows}</div>
        </div>

        <script>
          async function refreshState() {{
            const res = await fetch('/api/state');
            const data = await res.json();
            document.getElementById('logs').innerHTML = data.logs.map(l =>
              `<div style='padding:8px 0;border-bottom:1px solid #222838;font-size:13px;'><span style='color:#60a5fa;'>[${{l.time}}]</span> <strong>${{l.agent}}</strong>: ${{l.message}}</div>`
            ).join('');
            document.getElementById('queueList').innerHTML = data.queued_videos.length
              ? data.queued_videos.map(q => `<div>• ${{q}}</div>`).join('')
              : "<span style='color:#64748b;'>No .mp4 files in queue.</span>";
          }}

          async function triggerRun() {{
            await fetch('/api/publish-now', {{
              method: 'POST',
              headers: {{'Content-Type': 'application/json'}},
              body: JSON.stringify({{
                video_path: document.getElementById('vpath').value,
                video_url: document.getElementById('vurl').value,
                topic_hint: document.getElementById('topic').value,
                use_ai_copy: document.getElementById('use_ai').checked
              }})
            }});
            await refreshState();
          }}
          setInterval(refreshState, 5000);
        </script>
      </body>
    </html>
    """
