# Visual spec (consolidated)

Replace `<song>` / `<artist>` / `<Song>` with the user's values.

## Scene
- Canvas 1080x1920, 60fps. One large DOM "plane" (>= 3x frame in width and height) holding all editor UI; the video is a camera looking at part of it via CSS 3D transforms.
- Background #050507 with smooth radial vignette, slight film grain, soft bokeh dots (orange #ff9a3c, pink #ff6fa0, 10-30px, blurred, 20-40% opacity) drifting up. Editor bg on the plane #08080c, fading to black below via a ~600px gradient.

## Type
- JetBrains Mono ExtraBold (fallback Fira Code Bold), 84px, line-height 1.5 (126px), `white-space: pre`, never wrap. About 18-24 characters visible across the frame.

## Colors
- Keywords (async, function, while, if, return) #e5543a
- Functions/methods and dots #e8c547
- Strings #e089a8
- Identifiers #f2f0ea
- Punctuation #9a97a0
- Active-line bar #2a2734 with 1px hairlines (#8b8378 @60%), spanning the whole plane width, extending under the gutter
- Teal key-word box #2f7c70, radius 10px, padding 2px 8px, text white, pop-in scale 0.8 -> 1.05 -> 1, outer glow rgba(80,220,200,.35) 0 0 24px
- Warning row: tint #321d09, yellow gutter segment, outlined pill "(!) ts(6133)" border 3px #e0a82e, radius 10px
- Error row: tint #310b0a, red squiggle #e5413a under one word

## Row layout (per line)
[line number][git bar segment][indent guides][code]
- Line number ~75% of code size, #6c7194, right-aligned in a fixed column; active row number white.
- Git bar: 8px wide green #5ee0a0 segment per new line with a small gap; yellow #e8c547 on the warning row; thin teal bar on the active row.
- Hairlines rgba(255,255,255,.18) for the gutter edge and each indent level, full plane height.
- Gutter background transparent.

## Camera
- Active line = last line of the file, at 48% of frame height. Nothing exists below it except a vertically flipped reflection (opacity .25, blur 6px, gradient fade ~80px).
- Camera x eases (about 0.35s spring) toward `cursor_x - 0.40 * frame_width`. On a new line the cursor snaps left, the camera swings left (gutter visible ~1s, partly cut by the left edge), then slides right. Never clamp camera_x.
- Scroll up one line (126px) with ease-out when a new line starts.
- One transform on the plane: `perspective(900px) rotateX(6deg) rotateY(-10deg) rotateZ(sway) scale() translate3d(-camX,-camY,0)`, origin at the active line. rotateZ sways between -6deg and +3deg over ~6s (ease-in-out). Lines above get progressively blurrier/darker, fading out past ~5 lines.
- Push-in to 1.25x on key emotional words, then ease back. Horizontal motion blur on fast pans.
- Opening 2.5s: show the top of the editor (window top edge ~33% height, tilted -6deg) with tab bar (`<song>.ts` active with 3px yellow top line, `<artist>.ts` dim with small blue TS badge), centered title `<song>.ts - <ARTIST>`, breadcrumb `<artist> > <song>.ts > ƒ <song>` (ƒ and name yellow). Then drop down to the first line.

## Typing and editor events
- Each character appears at its sung moment; fast bursts within words, small pauses on commas and line ends.
- Autocomplete popup under the cursor: #1b1b22, golden glowing border, 3 rows with small icons (yellow "f", teal, purple), yellow matched prefix, selected row highlighted, dim ghost text completing the word, "Tab" keycap below.
- Hover tooltip above the active line with small arrow, e.g. `(method) call(lonely?: boolean): this` (#1b1b22, border #4b4441, method name yellow).
- Red squiggles on 2-3 words, yellow ts(6133) badges on 2-3 lines, teal boxes on key words.

## Glow
- Active text-shadow: `0 0 4px rgba(255,245,225,1), 0 0 12px rgba(255,200,120,.85), 0 0 28px rgba(255,140,50,.6), 0 0 60px rgba(255,100,30,.35)`; glow color follows token color; newly typed char flashes brighter (0.2s decay). Other lines ~25% intensity, decreasing with distance.
- Cursor 8px white, glow `0 0 10px #fff, 0 0 26px rgba(255,200,120,.9), 0 0 60px rgba(255,120,40,.6)`, blinking.
- Underglow anchored to the active line: ellipse ~140% frame width x ~520px, rgba(255,140,40,.32) -> transparent, `mix-blend-mode: screen`; plus a tight band ~120px rgba(255,190,90,.25) blur 20px. Intensity +25% while typing fast, +-5% flicker at ~8Hz, pulse to 1.4x for 0.4s on key words.
- Bloom pass: duplicate plane, `blur(14px) brightness(1.5) saturate(1.3)`, screen blend, opacity .5; wider copy blur(40px) opacity .35. If too slow in Remotion, post-process with ffmpeg:
  `ffmpeg -i in.mp4 -filter_complex "[0:v]split=3[a][b][c];[b]gblur=sigma=14,eq=brightness=0.05:saturation=1.4[b1];[c]gblur=sigma=40[c1];[a][b1]blend=all_mode=screen:all_opacity=0.55[x];[x][c1]blend=all_mode=screen:all_opacity=0.4[v]" -map "[v]" -map 0:a -c:v libx264 -crf 16 -pix_fmt yuv420p out.mp4`
- Bloom must also cover terminal text, prompt cursor and status bar.

## Ending (terminal, inside the plane)
- File ends with `}`, a blank line, then an active blank line. Panel top hairline ~2 line heights below it.
- Tabs (small bold caps, cut off at edges): PROBLEMS OUTPUT TERMINAL CONSOLE; TERMINAL white with 4px yellow underline, others #5f6382.
- Rows (label padded to 6 chars, color #9ea3bd message), lyric-themed:
  `warn   ln 4: ts(6133): 'ghost' is never read` (label #f7c948)
  `error  ln 7: 'lonely' is not defined` (label #f06a3a)
  `warn   ln 12: memory leak: 'miss'`
- Prompt: `<artist-folder>` teal #5fd6c8, yellow arrow `->` #f2c94c, typed command `bun run <song>.ts` in off-white.
- Amber status bar (#a8691a gradient) "1 error  2 warnings" at the plane bottom.
- Perspective makes the bottom of the plane closer, so terminal text is slightly larger than the code.
- Camera pans down ~350px (1.2s ease) from the last line so the panel comes into view with some code still visible on top; camera x follows the prompt cursor.
- Start the ~1.5s fade to black (and dim the status bar) while the command is still being typed, so it cuts off mid-word. Push in and blur as it fades.
