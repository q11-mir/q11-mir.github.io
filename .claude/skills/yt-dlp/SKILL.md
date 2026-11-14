---
name: yt-dlp
description: Download or inspect video/audio from YouTube, Instagram, TikTok, X, Vimeo and 1000+ sites with yt-dlp. Use when the user shares a media URL and wants it downloaded, converted to MP3/MP4, trimmed, subtitled, or wants its metadata/thumbnail.
---

# yt-dlp — media download skill

Source: https://github.com/yt-dlp/yt-dlp (Unlicense).

## 1. Ensure installed (cloud containers are ephemeral)

```bash
command -v yt-dlp >/dev/null || pip install -U "yt-dlp[default]"
command -v ffmpeg >/dev/null || (apt-get update && apt-get install -y ffmpeg)
yt-dlp --version
```

## 2. Recipes

| Goal | Command |
|---|---|
| Best quality MP4 | `yt-dlp -f "bv*+ba/b" --merge-output-format mp4 -o "%(title)s.%(ext)s" URL` |
| Max 1080p | `yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 URL` |
| Audio only (MP3) | `yt-dlp -x --audio-format mp3 --audio-quality 0 URL` |
| Metadata only (no download) | `yt-dlp -J --skip-download URL` |
| List formats | `yt-dlp -F URL` |
| Thumbnail only | `yt-dlp --write-thumbnail --skip-download --convert-thumbnails jpg URL` |
| Subtitles (Arabic + English) | `yt-dlp --write-subs --write-auto-subs --sub-langs "ar,en" --convert-subs srt --skip-download URL` |
| Clip a section | `yt-dlp --download-sections "*00:01:00-00:02:30" URL` |
| Whole playlist | `yt-dlp -o "%(playlist_index)03d - %(title)s.%(ext)s" PLAYLIST_URL` |
| Batch from file | `yt-dlp -a urls.txt` |
| Embed metadata + chapters | add `--embed-metadata --embed-chapters --embed-thumbnail` |

## 3. Rules

- Save outputs to the scratchpad or a user-named folder — never commit media files to the repo.
- Strip tracking params (`?fbclid=`, `?si=`, `&utm_*`) from URLs before running.
- If the network proxy returns `403 Forbidden` for the site's host, the environment's network policy blocks it: tell the user the host must be allowed in the environment's network settings; do not try to bypass it.
- Download only content the user has rights to use (own content, licensed, or permitted personal use). For commercial/brand use in Saudi Arabia, respect copyright under the Saudi Copyright Law and platform terms.
- If extraction fails with a site error, run `pip install -U yt-dlp` first (sites change often), then retry.
