---
name: scale
description: Make a true-to-scale comparison animation in 9:16, two things side by side at real proportions, then the camera pulls back to reveal the difference. Use when the user types /scale or asks how big or tall something really is next to something else.
---

# /scale

Starts close on the familiar thing, then the camera pulls back until the second one fits, so the size difference lands as a reveal.

## Output
- One self-contained HTML file, `scale-<topic>.html`, 1080x1920 stage scaled to fit, plays on load and loops.
- `window.seek(t)` draws the exact frame at `t` seconds, everything a function of time. `?t=6` freezes on that frame.
- Safe zone: 140px top, 380px bottom, 60px sides.

## Beats (8 s)
| Time | Beat |
|---|---|
| 0-3 s | Close on the smaller, familiar thing (the Great Pyramid), filling about two thirds of the width, label above it: name in bold, height underneath ("139 m"). Slow push-in. |
| 3-3.6 s | The camera pans right and the bigger thing slides in from the edge, too tall to fit. |
| 3.6-4.6 s | The camera pulls back (ease in-out) until the bigger thing's top is about 15% from the top of the frame. |
| 4.6-5.4 s | Height ticks draw up a thin line beside it, one per multiple of the smaller thing (1×, 2×, 3×...), with faint dashed lines across. Its label appears by its top. |
| 5.4-6.2 s | Headline on the left, one line at a time: "~4×" huge, "taller" big, "than the Great Pyramid" small. |
| 6.2-8 s | Hold. |

## The scale
- One camera for both: a single pixels-per-metre value and one ground line. Never scale the two things separately.
- Draw the real silhouettes, not generic boxes: the pyramid as two lit faces seen corner on, a tower with its real setbacks, spire and facets. Use published heights (and say if it's roof height or tip height).
- Round the headline honestly: 541 m vs 139 m is 3.9×, so "~4×", and the top tick says 3.9×.

## Look
- A setting that fits the subject (dusk sky over desert for the pyramids): gradient sky, soft cloud streaks, a haze band on the horizon, ground with a few soft shadows.
- Small mono eyebrow top left: "● TRUE SCALE" and "HEIGHTS TO SCALE".
- White labels with a soft shadow so they read on any sky.

## Rules
- Look up both measurements and put the source in your reply. If sources disagree, use the official one and say which.
