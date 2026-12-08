<div align="center">

# Lyrics.ts

**Turn any song into a "lyrics typed as code" video.**

Vertical 1080x1920, 60fps. Tilted 3D camera, glowing text, terminal ending. Built for Reels, TikTok and Shorts.

![license](https://img.shields.io/badge/license-MIT-blue)
![format](https://img.shields.io/badge/output-1080x1920%20%7C%2060fps-orange)
![stack](https://img.shields.io/badge/stack-Remotion%20%7C%20ffmpeg%20%7C%20whisper-lightgrey)

<!-- Add a demo GIF or video here: assets/demo.gif (use a song you own or a royalty-free track) -->
<img src="assets/demo.gif" alt="demo" width="320">

</div>

> **Notice:** this repo contains no songs or lyrics. Use music you own or have the rights to, or upload the no-music export and add a track from Instagram/TikTok's licensed library.

## What it does

Every lyric line becomes a line of TypeScript inside a fake dark code editor. A camera pushed very close to the text follows the cursor, with tilt, bloom glow, line numbers, autocomplete popups, warning badges and a terminal that runs a command at the end.

- Word-level sync with whisper, editable in a JSON file
- Lyric-to-code mapping you approve before rendering
- Two exports: with music and without music
- 24-frame contact sheet (`cek.jpg`) to check the result fast

## Quick start

Use it with any AI agent that can run commands (Claude, Codex, opencode...). Put your own `song.mp3` and `lyrics.txt` in the project, then say:

```
Read lyric-code-video/SKILL.md and follow it to build a video from song.mp3 and lyrics.txt.
```

**As a Claude skill:** download `lyric-code-video.skill` from [Releases](../../releases) and add it in Claude under Settings > Skills.

You need Node 18+, ffmpeg, and Python 3.10+ (for whisper).

## Outputs

| File | What it is |
|---|---|
| `<name>.mp4` | Final video with audio |
| `<name>-no-music.mp4` | Same video, no audio (add music in the app) |
| `<name>.json` | Timing and styling, edit then `npm run render` |
| `code-lines.json` | Lyric to code mapping |
| `cek.jpg` | Contact sheet for quick checking |

## How it works

See [docs/how-it-works.md](docs/how-it-works.md) and the full look spec in [lyric-code-video/references/visual-spec.md](lyric-code-video/references/visual-spec.md). A sample mapping is in [examples/](examples/).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and new look ideas are welcome as issues.

## License

MIT. See [LICENSE](LICENSE).
