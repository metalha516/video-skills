---
name: globe
description: Make a 3D dotted globe animation in 9:16 with glowing arcs that draw themselves out from one place to others, like flight routes, trade links or where something ships. Use when the user types /globe or asks for routes, connections or journeys on a globe.
---

# /globe

A night globe made of land dots. One city glows, and arcs fly out to each destination one after another while the camera turns to follow them.

## Output
- One self-contained HTML file, `globe-<topic>.html`, 1080x1920 stage scaled to fit, plays on load and loops.
- Draw it on a canvas with an orthographic projection (no library needed). Land dots: sample a world land outline (for example world-atlas `land-50m` from a CDN) on a grid of about 1° and keep the points on land, spacing longitude by 1/cos(latitude) so dots stay even.
- `window.seek(t)` draws the exact frame at `t`. `?t=6` freezes on that frame.
- Safe zone: 140px top, 380px bottom, 60px sides.

## Beats (8 s)
| Time | Beat |
|---|---|
| 0-3 s | Close on the origin city, globe bigger than the frame. Nearby arcs draw first. |
| 3-6.5 s | The camera turns (and zooms out a little) towards the far destinations while the long arcs draw. |
| 6.5-8 s | Hold with every arc drawn and every destination pulsing. |

## Each arc
- A great-circle path between the two points, lifted off the surface in the middle (higher for longer routes).
- Draw it over 0.3-0.8 s (longer for longer routes) with a bright white-orange head and a glowing orange trail (three strokes: wide faint, medium, thin bright).
- When it lands: a dot, two pulse rings that repeat, and the code or name in bold mono white ("JFK").
- Hide the parts behind the globe.

## Look
- Background almost black navy with faint stars. Sphere: dark navy radial gradient, a thin bright rim and a blue atmosphere glow outside it.
- Dots: small squares, brighter and bigger towards the centre of the disc.
- Origin: big orange glow, white core, repeating pulse ring.
- Header top left in mono: "● DUBLIN / DEPARTURES", and under it the coordinates plus a live count: "53.43°N 6.25°W · 04 ROUTES".

## Rules
- Use real places and real coordinates. For flight routes, only use routes that actually fly today and say where you checked.
- Six to eight arcs is the sweet spot: some short, some long.
