# How it works

1. **Inputs.** `song.mp3`, `lyrics.txt` (blank line between sections), optional clip range and reference frames in `ref/`.
2. **Mapping.** Each lyric line becomes a TypeScript line that keeps every lyric word in order. Repeated choruses reuse the same code like a function call. You approve the first 10 pairs.
3. **Timing.** whisperx or whisper gives word timestamps, force-aligned to your lyrics section by section so repeated lines do not match the wrong repeat. Everything is saved to an editable JSON.
4. **Scene.** One large 3D plane holds the code, line numbers, git bar, popups, terminal and status bar. The camera follows the cursor with an eased delay, so the gutter only appears when the cursor jumps back to the left.
5. **Glow.** Layered text-shadow, a warm underglow under the active line, and an optional ffmpeg bloom pass.
6. **Ending.** The camera pans down the same plane to a terminal, a command is typed, and the video fades to black mid-command.
7. **Check.** ffprobe confirms resolution, fps and duration, and `cek.jpg` shows 24 frames.

## Tuning
- Text too small: raise font-size
- Tilt weak: raise rotateY / rotateZ
- Glow off: change the alphas in the underglow and text-shadow
- Sync wrong: edit start/end in the JSON and re-run `npm run render`
