---
name: isometric
description: Make a tiny isometric 3D room or world that builds itself piece by piece, with a piece counter, then switches from day to night. Use when the user types /isometric or asks for a cute 3D diorama, room or miniature scene that assembles itself.
---

# /isometric

A miniature room on a thick base slab. Every piece drops in with a little bounce while a counter ticks up, then the lights go down and the lamps come on.

## Output
- One self-contained HTML file, `iso-<topic>.html`, 1080x1920 stage scaled to fit, plays on load and loops.
- Build it with three.js (from cdnjs) and an orthographic camera at the classic isometric angle (camera at equal x and z, about 30° above the floor).
- `window.seek(t)` sets every piece and light from `t` and renders once, so any frame can be rendered exactly. `?t=6` freezes on that frame.
- Safe zone: 140px top, 380px bottom, 60px sides.

## Beats (8 s)
| Time | Beat |
|---|---|
| 0-5.5 s | 30-40 pieces appear in order: base slab, floor, two walls, trim, then big furniture, then small props and wall decor. Each one scales up from zero with a slight overshoot and drops about one unit into place (about 0.2 s each, overlapping). Counter under the room: "PIECES 17 / 34" with a row of small dots that fill in. |
| 5.5-6.6 s | Night: the background goes cream → pink → purple → navy and stars fade in. The window turns to a night sky with a moon. Ambient light drops, and the lamps, ring light, screens and any neon sign switch on with a soft glow. Text turns white. |
| 6.6-8 s | Hold. |

## Look
- Flat, warm illustration lighting: Lambert materials, soft shadows, a hemisphere light plus one directional light. No outlines.
- Palette: cream walls, mint wainscot, warm wood, terracotta base slab with a cream top edge, one or two accent colours.
- The room takes about 70% of the frame width, centred a little above the middle. Header in small mono caps top left ("CREATOR STUDIO / ISOMETRIC").
- Make it specific to the prompt: a creator studio gets a ring light, camera on a tripod, mic arm, softbox, monitor, bookcase, plants, a rug.

## Rules
- The counter must match the pieces you actually built.
- Put a point light (or a glow) next to every thing that lights up at night, or the night looks flat.
