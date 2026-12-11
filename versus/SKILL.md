---
name: versus
description: Make a split-screen "A vs B" animation in 9:16 where two stick figures live two choices side by side and counters race to show the difference. Use when the user types /versus or asks to compare two habits, routines or options visually.
---

# /versus

Two ways to live the same month, stacked top and bottom. The counters do the arguing.

## Output
- One self-contained HTML file, `versus-<topic>.html`, 1080x1920 stage scaled to fit, plays on load and loops.
- `window.seek(t)` draws the exact frame at `t` seconds, everything driven by time (no CSS animations or timers). `?t=5` freezes on that frame.
- Safe zone: 140px top, 380px bottom, 60px sides.

## Layout
- Top half: option A (the slow one). Heading top left in heavy caps ("ONCE A WEEK"), a big counter under it, a small mono label ("POSTS"). A stick figure on the right doing option A (lounging in a deck chair with a phone and a coffee).
- A divider line across the middle with a pill in the centre: `VS | DAY 12`, the day counting up.
- Bottom half: option B (the busy one). Heading ("DAILY"), a much bigger counter in the accent colour with a soft glow, the same label. A stick figure doing option B (filming at a ring light), with small cards, icons or coins flying out of what they're doing.
- Every time a counter goes up, a "+1" floats up next to it and fades.

## Timing (8 s)
- 0-6.5 s: the day counter runs from 1 to the end (30 for a month). Start slow and speed up (ease-in), so the gap grows in front of you.
- 6.5-7 s: the big counter lands on its final number, glows brighter, and a hand-drawn scribble circle draws round it with little spark lines.
- 7-8 s: hold.

## Look
- Default: black background, white stick figures, orange numbers. If the user asks for light: white background, black figures, orange numbers.
- Stick figures: round heads (filled background colour with a thick outline), thick round-capped lines, simple props drawn the same way. Keep them moving a little (breathing, scrolling thumb, steam off the mug).
- Fonts: a heavy grotesk for headings and numbers (Bricolage Grotesque 700), a mono for the labels.

## Rules
- The maths has to add up: once a week for 30 days is 5 posts if you post on day 1, not 4.3. Work out both counters from the day number, never animate them separately.
- Keep the two figures doing the same kind of thing, so the only difference is the choice.
