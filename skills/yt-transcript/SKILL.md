---
name: yt-transcript
description: >
  Pull YouTube video transcripts into the Obsidian vault inbox for research,
  content repurposing, and knowledge ingestion. Works on single videos, full
  channels, or full playlists. Optionally generates an AI summary. Dispatches
  the yt-transcript agent per video. Use when pulling any YouTube content into
  the vault — faster than /ingest since no audio download is needed.
argument-hint: "<url|video_id> [--summary] [--channel <channel_url>] [--playlist <playlist_url>] [--batch <file.txt>]"
allowed-tools:
  - Bash
  - Read
  - Write
---

# /yt-transcript

Pull YouTube transcripts into the vault in seconds.

## Usage

```
/yt-transcript <url>                              # single video
/yt-transcript <url> --summary                   # single video + AI summary
/yt-transcript --channel <channel_url>           # all videos in a channel
/yt-transcript --playlist <playlist_url>         # all videos in a playlist
/yt-transcript --batch urls.txt                  # list of URLs from a file
/yt-transcript --channel <channel_url> --summary # bulk + summaries
/yt-transcript --batch urls.txt --summary        # batch + summaries
```

## Examples

```
/yt-transcript https://youtube.com/watch?v=dQw4w9WgXcQ
/yt-transcript dQw4w9WgXcQ --summary
/yt-transcript --channel https://youtube.com/@AIFounders
/yt-transcript --playlist https://youtube.com/playlist?list=PLxxxxx
/yt-transcript --batch ~/research-videos.txt
```

---

## How It Works

### Single Video

Dispatch the `yt-transcript` agent with the URL and any flags. The agent:
1. Parses the video ID
2. Pulls the transcript (youtube-transcript-api → yt-dlp fallback)
3. Fetches metadata via YouTube Data API
4. Writes vault-ready markdown to `~/obsidian-vault/inbox/`
5. Returns a compact result

Report the result to the user: title, channel, word count, file path.

### Bulk: --channel

1. Load `~/.env` and get `$YOUTUBE_DATA_API_KEY`
2. Extract the channel handle or ID from the URL
3. Get the uploads playlist ID:
```bash
source ~/.env
# For handle (@username):
curl -s "https://www.googleapis.com/youtube/v3/channels?forHandle=HANDLE&part=contentDetails&key=$YOUTUBE_DATA_API_KEY"
# For channel ID (UCxxx):
curl -s "https://www.googleapis.com/youtube/v3/channels?id=CHANNEL_ID&part=contentDetails&key=$YOUTUBE_DATA_API_KEY"
```
4. Paginate through all videos in the uploads playlist (50 per page, follow `nextPageToken`):
```bash
curl -s "https://www.googleapis.com/youtube/v3/playlistItems?playlistId=UPLOADS_ID&part=contentDetails&maxResults=50&pageToken=TOKEN&key=$YOUTUBE_DATA_API_KEY"
```
5. For each `videoId`, dispatch the `yt-transcript` agent sequentially
6. After all complete, report batch summary: total videos, success count, failure count, list of paths written

### Bulk: --playlist

Same as --channel but skip steps 2-3. Use the playlist ID directly from the URL (`list=PLAYLIST_ID`) in step 4.

### Bulk: --batch <file.txt>

For a raw list of YouTube URLs from different channels or videos:

1. Read the file line by line — skip blank lines and lines starting with `#`
2. For each URL, dispatch the `yt-transcript` agent sequentially (with `--summary` flag if passed)
3. Track success/failure per URL
4. After all complete, report batch summary: total, success count, failure count, list of paths written

The file format is one URL per line:
```
# Optional comments ignored
https://youtube.com/watch?v=VIDEO_ID_1
https://youtube.com/watch?v=VIDEO_ID_2
https://youtu.be/VIDEO_ID_3
dQw4w9WgXcQ
```

No API key required for `--batch` — metadata is fetched per video using the key if available, but the transcripts themselves work without it.

---

## Output Location

All transcripts land in:
```
~/obsidian-vault/inbox/YYYY-MM-DD_[slug]-transcript.md
```

The librarian agent picks them up from inbox/ and classifies them into the correct knowledge/ shelf automatically.

---

## Requirements

- `youtube-transcript-api` Python package (agent auto-installs on first run)
- `yt-dlp` installed and available in PATH (fallback transcript extraction)
- `YOUTUBE_DATA_API_KEY` in `~/.env` (required for metadata and bulk modes)
- `ANTHROPIC_API_KEY` in `~/.env` (required for `--summary` flag only)

---

## Learnings

Read `LEARNINGS.md` before dispatching to avoid known issues.
