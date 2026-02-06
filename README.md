# yt-dlp Skill for Claude Code

A Claude Code skill for downloading videos and audio from YouTube and 1000+ websites using [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/yt-dlp
cp SKILL.md ~/.claude/skills/yt-dlp/
```

## Prerequisites

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) must be installed on your system
- [ffmpeg](https://ffmpeg.org/) (recommended for audio extraction and format conversion)

### Install on macOS

```bash
brew install yt-dlp ffmpeg
```

### Install via pip

```bash
pip install yt-dlp
```

## Usage

Once installed, Claude Code will automatically use this skill when you:

- Provide a video URL and ask to download it
- Ask to extract audio from a video
- Request downloads from supported sites (YouTube, Bilibili, TikTok, Twitter/X, Vimeo, etc.)

### Example prompts

- "Download this video: https://youtube.com/watch?v=..."
- "Extract the audio from this video as mp3"
- "Download this playlist in 720p"

## Features

- Download videos in various quality levels
- Extract audio in mp3/m4a formats
- Download entire playlists
- Download and embed subtitles
- Custom output paths and filenames

## License

MIT License
