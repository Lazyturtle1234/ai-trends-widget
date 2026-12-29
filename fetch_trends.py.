import json
import os
import re
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone

GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY", "")
APIFY_TOKEN = os.environ.get("APIFY_TOKEN", "")

# 1. Darmowe źródła RSS (bez blokad API)
RSS_FEEDS = [
    ("Reddit LocalLLaMA", "https://www.reddit.com/r/LocalLLaMA/top/.rss?t=day"),
    ("Reddit selfhosted", "https://www.reddit.com/r/selfhosted/top/.rss?t=day"),
    ("Hacker News AI", "https://hnrss.org/newest?q=AI+OR+LLM+OR+workflow&points=50"),
]

# 2. Opcjonalne konta Instagram / TikTok przez Apify (działa, jeśli podasz APIFY_TOKEN)
TIKTOK_ACCOUNTS = ["ai.tools.daily"]  # podmień na swoich twórców
INSTAGRAM_ACCOUNTS = ["ai.advantage"] # podmień na swoich twórców


def fetch_url(url, headers=None, data=None):
    req = urllib.request.Request(
        url,
        data=data,
        headers=headers or {"User-Agent": "Mozilla/5.0 TrendsBot/1.0"},
    )
    with urllib.request.urlopen(req, timeout=20) as resp:
        return resp.read().decode("utf-8", errors="ignore")


def get_rss_items(limit_per_feed=8):
    items = []
    for source, url in RSS_FEEDS:
        try:
            xml_text = fetch_url(url)
            root = ET.fromstring(xml_text)
            # Obsługa RSS 2.0 i Atom (Reddit)
            entries = root.findall(".//item")[:limit_per_feed]
            if entries:
                for e in entries:
                    title = (e.findtext("title") or "").strip()
                    link = (e.findtext("link") or "").strip()
                    desc = re.sub(r"<[^>]+>", "", (e.findtext("description") or "")).strip()[:400]
                    if title and link:
                        items.append({"platform": source, "text": f"{title}\n{desc}", "url": link})
            else:
                ns = {"atom": "http://www.w3.org/2005/Atom"}
                for e in root.findall("atom:entry", ns)[:limit_per_feed]:
                    title = (e.findtext("atom:title", default="", namespaces=ns)).strip()
                    link_el = e.find("atom:link", ns)
                    link = link_el.attrib.get("href", "") if link_el is not None else ""
                    if title and link:
                        items.append({"platform": source, "text": title, "url": link})
        except Exception as err:
            print(f"[WARN] Błąd RSS {source}: {err}")
    return items


def get_apify_tiktok():
    if not APIFY_TOKEN:
        return []
    items = []
    endpoint = f"https://api.apify.com/v2/acts/clockworks~tiktok-scraper/run-sync-get-dataset-items?token={APIFY_TOKEN}"
    payload = json.dumps({
        "profiles": TIKTOK_ACCOUNTS,
        "resultsPerPage": 5,
    }).encode("utf-8")
    try:
        raw = fetch_url(endpoint, headers={"Content-Type": "application/json"}, data=payload)
        for post in json.loads(raw):
            text = (post.get("text") or "").strip()
            url = post.get("webVideoUrl") or ""
            if text and url:
                items.append({"platform": "TikTok", "text": text[:500], "url": url})
    except Exception as err:
        print(f"[WARN] Błąd Apify TikTok: {err}")
    return items


def get_apify_instagram():
    if not APIFY_TOKEN:
        return []
    items = []
    endpoint = f"https://api.apify.com/v2/acts/apify~instagram-post-scraper/run-sync-get-dataset-items?token={APIFY_TOKEN}"
    payload = json.dumps({
        "username": INSTAGRAM_ACCOUNTS,
        "resultsLimit": 5,
    }).encode("utf-8")
    try:
        raw = fetch_url(endpoint, headers={"Content-Type": "application/json"}, data=payload)
        for post in json.loads(raw):
            text = (post.get("caption") or "").strip()
            url = post.get("url") or ""
            if text and url:
                items.append({"platform": "Instagram", "text": text[:500], "url": url})
    except Exception as err:
        print(f"[WARN] Błąd Apify Instagram: {err}")
    return items


def filter_with_gemini(raw_items):
    if not GEMINI_API_KEY or not raw_items:
        return []

    prompt = f"""
Jesteś bezlitosnym filtrem szumu. Poniżej masz listę postów z internetu.
Wybierz TYLKO maksymalnie 5 najbardziej praktycznych, konkretnych wdrożeń AI / narzędzi / automatyzacji,
które można zainstalować lub użyć OD RAZU (bez newsów korporacyjnych, bez teorii, bez clickbaitu).

Zwróć WYŁĄCZNIE poprawny JSON w formacie tablicy obiektów:
[
  {{
    "title": "Krótki tytuł po polsku (max 42 znaki)",
    "platform": "Nazwa źródła",
    "tool": "Nazwa narzędzia / modelu",
    "action": "Jak to wdrożyć w 1 krótkim zdaniu po polsku",
    "url": "Dokładny URL z listy wejściowej",
    "score": 8
  }}
]
Odrzuć wszystko, co ma praktyczność < 7/10.

Dane wejściowe:
{json.dumps(raw_items, ensure_ascii=False)}
"""
    url = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={GEMINI_API_KEY}"
    body = json.dumps({
        "contents": [{"parts": [{"text": prompt}]}],
        "generationConfig": {"responseMimeType": "application/json"},
    }).encode("utf-8")

    try:
        res = json.loads(fetch_url(url, headers={"Content-Type": "application/json"}, data=body))
        text = res["candidates"][0]["content"]["parts"][0]["text"]
        parsed = json.loads(text)
        return sorted(parsed, key=lambda x: x.get("score", 0), reverse=True)[:5]
    except Exception as err:
        print(f"[ERROR] Gemini API: {err}")
        return []


def main():
    raw_items = get_rss_items() + get_apify_tiktok() + get_apify_instagram()
    print(f"Pobrano {len(raw_items)} surowych wpisów.")
    curated = filter_with_gemini(raw_items)

    output = {
        "updated_at": datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC"),
        "items": curated,
    }
    with open("trends.json", "w", encoding="utf-8") as f:
        json.dump(output, f, ensure_ascii=False, indent=2)
    print(f"Zapisano {len(curated)} trendów do trends.json.")


if __name__ == "__main__":
    main()
