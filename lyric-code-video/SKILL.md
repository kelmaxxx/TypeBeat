---
name: lyric-code-video
description: Build a vertical (1080x1920, 60fps) kinetic-typography "lyrics typed as TypeScript code" video for Reels/TikTok, with a tilted 3D camera, bloom glow, and a terminal ending, using Remotion. Use when the user wants a lyric video styled like code typing in a VS Code-style editor, from their own song.mp3 and lyrics.txt.
---

# Lyrics-as-code video generator

Generates a cinematic video where song lyrics are typed out as code inside a fake dark code editor, filmed by a camera pushed very close to the text.

## Inputs (ask the user if missing)
- `song.mp3` and `lyrics.txt` (one lyric per line, blank line between sections). The user supplies both. Never paste or reproduce copyrighted lyrics yourself; only read them from the user's file.
- Song title, artist name, and clip range (start/end seconds). If the song is over ~60s, ask for a 30-60s clip.
- Reference frames in `ref/` if the user has any. If so, compare each render against them.

## Outputs
- `<name>.mp4` (1080x1920, 60fps, H.264, with audio)
- `<name>-no-music.mp4` (same visuals, no audio; the user adds the track from Instagram/TikTok's library because the song is copyrighted)
- `<name>.json` (timing + styling, editable), `code-lines.json` (lyric -> code mapping), `cek.jpg` (24-frame contact sheet)

## Workflow
1. Check tools: node, ffmpeg, ffprobe (`sudo apt install -y ffmpeg` if missing). Use Node + Remotion; fall back to Python + Pillow/MoviePy + ffmpeg only if Remotion fails.
2. Generate `code-lines.json`: map each lyric line to a plausible TypeScript line, keeping every lyric word, in order and readable. Wrap in `async function <songName>() { ... }`. Use `.` between words, parentheses/commas for args, quoted pink strings for quoted or emotional lines, `;` line ends, indentation for nesting. Repeated chorus lines reuse the same code (like calling a function again) with small variations. **Show the user the first 10 pairs and wait for approval/edits before rendering.**
3. Timing: whisperx (or whisper word timestamps), force-aligned to lyrics.txt section by section so repeated lines don't match the wrong repeat. If it fails, write placeholder times the user can edit. Print a table of line / start / end and flag uncertain lines.
4. Build the scene exactly per `references/visual-spec.md`. This spec is the result of many correction rounds; follow it literally.
5. Add `npm run render` (rebuild from JSON) and `npm run preview` (Remotion Studio).
6. Debug-render two 3-second clips first: (a) camera at far left on a new empty line, (b) camera on the terminal prompt. Check the gutter and terminal share the code's tilt.
7. Full render, then ffprobe (resolution, fps, duration), make `cek.jpg`, and run the checklist below. Report honestly what could not be verified (e.g. audio sync).

## Hard rules (past bugs; check each one)
- **Everything is on ONE tilted 3D plane**: code, line numbers, git bar, indent guides, active-line bar, popups, terminal panel, status bar. Only background, grain, vignette and bokeh are outside it. Nothing is `position: fixed` to the screen.
- Gutter is per-row and never pinned or clamped. It is visible only when the camera swings left after a new line starts, then slides off-screen as the cursor moves right.
- Terminal is not an overlay and does not slide in. The camera pans down the plane to reach it.
- No clipping: no overflow hidden, hard masks or fixed-size crop containers. The plane is at least 3x the frame so its edges never show. No dark side strips, no window chrome (no traffic-light dots or title bars), no watermark text.
- Text is large (84px) and tight (line-height 1.5), never wraps (`white-space: pre`). The text should fill the frame width and run off the edges.
- Glow/bloom on all text, strongest on the active line, plus a warm underglow below it fading to black.

## Final checklist (report each item)
- Text fills frame width; no wrapped lines; tight spacing
- Visible tilt and sway; line numbers tilted and moving with the text
- Gutter disappears when the camera pans right
- Terminal in final frames has the same tilt as the code
- No straight crop edge anywhere; orange haze under the active line; visible halo on active text
- No element fixed to the screen except grain and vignette
- Fade-out begins mid-command (cuts off in the middle of the typed command)

## Tuning tips
Text too small -> raise font-size. Tilt weak -> raise rotateY/rotateZ. Glow off -> change the alphas in the underglow and text-shadow. Sync wrong -> edit start/end in the JSON and re-run `npm run render`.
