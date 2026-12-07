# Lyrics.ts

Turn any song into a vertical "lyrics typed as code" video (1080x1920, 60fps) for Reels, TikTok and Shorts.
Lyrics are typed out as TypeScript inside a glowing, tilted, VS Code-style editor, filmed by a close-up camera, and the video ends in a terminal.

This is a skill for Claude. It tells Claude how to build the video with Remotion + ffmpeg + whisper.

## How to use
1. Install the skill: download `lyric-code-video.skill` from Releases (or zip the `lyric-code-video/` folder) and add it in Claude under Settings > Skills.
2. Put your own `song.mp3` and `lyrics.txt` (one lyric per line, blank line between sections) in your project.
3. Ask Claude: "Make a lyric code video from song.mp3 and lyrics.txt."
4. Approve the lyric-to-code mapping, then wait for the render.
5. Upload the `-no-music` version and add the track from Instagram/TikTok's own music library.

## Output
`<name>.mp4`, `<name>-no-music.mp4`, `<name>.json` (editable timing), `code-lines.json`, `cek.jpg` (contact sheet).

## Copyright
This repo contains no songs or lyrics. You must have the rights to anything you put in, or use the platform's licensed music library.

## License
MIT
