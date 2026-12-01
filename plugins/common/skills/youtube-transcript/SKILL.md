---
name: youtube-transcript
description: Fetches timestamped transcripts from YouTube videos. Use when a user shares a YouTube URL or video ID and needs captions for summarization, note-taking, quote extraction, or analysis.
metadata:
  tags: youtube, transcript, captions, summarization, research, video
---

# YouTube Transcript

## When to use

Use this skill when the task involves:
- a YouTube video URL or 11-character video ID
- getting the transcript before summarizing or analyzing a video
- extracting timestamped quotes or notes from a video

## Setup

Use the Node.js and pnpm versions declared in this skill's `package.json`.
If dependencies are missing, install them from the skill directory or, if
the skill is a workspace package, from the workspace root:

```bash
pnpm install
```

Optional validation from the skill directory:

```bash
pnpm run typecheck
```

## Usage

From the skill directory, run:

```bash
pnpm run transcript -- <video-id-or-url>
```

To select a caption language, pass its language code with `--lang`. For Russian, use:

```bash
pnpm run transcript -- <video-id-or-url> --lang ru
```

Accepted inputs:
- `EBw7gsDPAYQ`
- `https://www.youtube.com/watch?v=EBw7gsDPAYQ`
- `https://youtu.be/EBw7gsDPAYQ`

## Output

The script prints timestamped transcript lines:

```text
[0:00] All right. So, I got this UniFi Theta
[0:15] I took the camera out, painted it
[1:23] And here's the final result
```

## Notes

- Requires captions/transcripts to be available for the video
- Without `--lang`, prefers the video's manually provided default language and falls back to the
  first available caption track when only auto-generated captions exist
- Retries transient YouTube failures up to three times
- Prints an error and exits non-zero when the transcript cannot be fetched
