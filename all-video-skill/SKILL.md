---
name: all-video-skill
description: Creates full 9:16 short-form video content as self-contained, frame-accurate HTML animations across six signature styles (bar-race, globe, isometric, scale, versus, zack-d-films). Use when the user asks to create a video, short-form animation, reel, TikTok/Shorts visual, or invokes /all-video-skill.
---

# All-Video Content Creation Skill

Produces complete, 8-second, 9:16 (`1080x1920`) short-form video animations as single self-contained HTML files with deterministic frame rendering (`window.seek(t)` and `?t=` freeze support).

## When to use this skill

- User asks to create a short-form video, Reel, TikTok, or YouTube Shorts animation
- User wants a data visualization, explainer, comparison, or 3D diorama video
- User invokes `/all-video-skill`

## Workflow

- [ ] **1. Select format** – Match the user's topic to one of the 6 formats below (or ask if ambiguous)
- [ ] **2. Research & verify facts** – Gather real figures, coordinates, measurements, or science; record sources
- [ ] **3. Scaffold stage** – Use the shared `1080x1920` deterministic stage (`resources/stage-template.html`)
- [ ] **4. Implement beats & look** – Build the 8s timeline driven purely by `t` (no CSS animations or `setTimeout`)
- [ ] **5. Verify frames** – Check key timestamps with `?t=<seconds>` and confirm text stays inside the safe zone

## Format Router

| Format | Best For | Output Filename | Key Tech |
| :--- | :--- | :--- | :--- |
| **bar-race** | Rankings changing over time | `bar-race-<topic>.html` | HTML/CSS/Canvas + Bricolage Grotesque |
| **globe** | Routes, flights, trade, shipping | `globe-<topic>.html` | 2D Canvas orthographic + `land-50m` dots |
| **isometric** | 3D rooms, dioramas, setups | `iso-<topic>.html` | Three.js (cdnjs) orthographic + day/night |
| **scale** | True-to-scale height/size reveals | `scale-<topic>.html` | 2D Canvas/SVG single pixels-per-metre camera |
| **versus** | A vs B habits, routines, choices | `versus-<topic>.html` | 2D Canvas/SVG split-screen stick figures |
| **zack-d-films** | "What happens when..." science | `zack-<topic>.html` | 3D-cartoon SVG/images + dive-in transition |

## Shared Technical Contract (All Formats)

1. **Self-contained HTML**: Single `.html` file, plays on load, loops every 8 seconds.
2. **Stage & Safe Zone**: `1080x1920` stage scaled to fit the viewport. Keep all text and key visuals inside the safe zone: `140px` top, `380px` bottom, `60px` sides.
3. **Deterministic `window.seek(t)`**: Every visual property is a pure function of `t` (seconds). Never use CSS `@keyframes`, `transition`, or `setInterval`/`setTimeout` for motion.
4. **Frame Freeze (`?t=`)**: Reading `?t=3.2` from `window.location.search` must pause playback and render the exact frame at `3.2` seconds.

## Format Specifications

### 1. Bar Race (`bar-race`)
- **Structure**: Subtitle (measure + range), bold 2-line title, dynamic top axis (`0, 1B, 2B...`), 8 rows with icon/flag, name, bar, value. Leader gets soft orange row, orange bar, `#1` chip.
- **Beats (8s)**: `0–6.5s` steady year progression with smooth rank gliding (`~0.1s` smoothing) and fading dropouts; `6.5–8s` hold. Callout pill appears at key moment (`↑ TikTok hits 1B, 2021`).
- **Look**: Warm cream background, near-black text/bars, orange accent, huge year bottom-right, source line bottom.

### 2. Globe (`globe`)
- **Structure**: Night globe of land dots (`~1°` grid, longitude spaced by `1/cos(lat)`), mono header top-left (`● CITY / DEPARTURES`, coords, live route count).
- **Beats (8s)**: `0–3s` close on origin, nearby arcs draw; `3–6.5s` camera turns/zooms out to far destinations as long arcs draw (`0.3–0.8s` each, 3-stroke glow); `6.5–8s` hold with pulsing destinations.
- **Rules**: Real places/coordinates; 6–8 arcs; hide back-facing geometry.

### 3. Isometric (`isometric`)
- **Structure**: Three.js orthographic camera (`x = z`, `~30°` elevation), `30–40` pieces on a thick terracotta/cream base slab, piece counter (`PIECES 17 / 34`) + dot row.
- **Beats (8s)**: `0–5.5s` pieces drop in (`~0.2s` each, overlapping, scale `0→1` with overshoot); `5.5–6.6s` day→night transition (cream→pink→purple→navy, stars, moon, lamps/screens/neon glow with point lights); `6.6–8s` hold.
- **Look**: Lambert materials, soft shadows, hemisphere + directional light, no outlines.

### 4. Scale (`scale`)
- **Structure**: Single `pixels-per-metre` camera and one ground line. Real silhouettes (not boxes). Mono eyebrow top-left (`● TRUE SCALE`).
- **Beats (8s)**: `0–3s` close on familiar object; `3–3.6s` pan right to reveal larger object; `3.6–4.6s` pull back (ease in-out) until taller object top is `15%` from frame top; `4.6–5.4s` height ticks (`1×, 2×...`); `5.4–6.2s` headline (`~4× / taller / than...`); `6.2–8s` hold.

### 5. Versus (`versus`)
- **Structure**: Top half Option A (slow), middle divider with `VS | DAY 12` pill, bottom half Option B (busy, accent counter + glow). Floating `+1` on increments.
- **Beats (8s)**: `0–6.5s` day counter eases in (`1→30`); `6.5–7s` final number lands, scribble circle + sparks draw around it; `7–8s` hold.
- **Look**: Default black bg, white stick figures, orange numbers (or white bg if requested). Math must be exact from day number.

### 6. Zack D. Films (`zack-d-films`)
- **Structure**: Soft 3D cartoon explainer. Lavender-blue exterior, purple-magenta interior. Heavy rounded sans (`48–56px` captions, `100–130px` payoff).
- **Beats (8s)**: `0–2.2s` setup; `2.2–2.9s` pink-rimmed circle dive-in; `2.9–6.2s` inside science with labeled molecules (`ADENOSINE`) and 2-line captions; `6.2–6.6s` pull out; `6.6–8s` reaction + huge yellow payoff word.

## Resources

- [Shared 9:16 Stage Template](resources/stage-template.html) – Boilerplate with `1080x1920` scaling, `window.seek(t)`, `?t=` freeze, and loop driver.
- Individual format skills: [bar-race](../bar-race/SKILL.md), [globe](../globe/SKILL.md), [isometric](../isometric/SKILL.md), [scale](../scale/SKILL.md), [versus](../versus/SKILL.md), [zack-d-films](../zack-d-films/SKILL.md).
