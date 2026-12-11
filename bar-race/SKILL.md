---
name: bar-race
description: Make a bar chart race in 9:16 that runs one year at a time, with bars overtaking each other, a big year counter and a callout for the key moment. Use when the user types /bar-race or asks how a ranking changed over time.
---

# /bar-race

The classic bar chart race, built for a phone screen: eight rows, a huge year, and one moment called out.

## Output
- One self-contained HTML file, `bar-race-<topic>.html`, 1080x1920 stage scaled to fit, plays on load and loops.
- `window.seek(t)` draws the exact frame at `t`, all from the data and the time. `?t=6` freezes on that frame.
- Safe zone: 140px top, 380px bottom, 60px sides.

## Data first
- Find real figures for each item at as many years as you can. Put them in the file as `{ name, colour, icon, values: { 2008: 100, 2010: 608, ... } }`.
- Between known years, draw straight lines and say so in the source line ("Years in between are estimated").
- List your sources in your reply, with the year of each figure. If a number is a company claim, say so.

## Layout
- Small grey subtitle with the measure and range ("Monthly active users, 2008 → 2025"), bold black two-line title under it.
- Axis labels across the top (0, 1B, 2B, 3B) that change as the leader grows, with faint gridlines.
- Eight rows: a round logo or flag, the name, a dark rounded bar, the value after it. The leader's row gets a soft orange background, an orange bar and a small "#1" chip.
- A callout pill appears when the key moment happens and stays: "↑ TikTok hits 1 billion users, 2021". Highlight that row too.
- The year huge at the bottom right. The source line in small grey at the bottom.

## Motion (8 s)
- The year runs from start to end over about 6.5 s at a steady pace, then holds.
- Values change smoothly every frame. Rows slide to their new rank (smooth the rank over about 0.1 s so swaps glide, never jump).
- A row that drops out of the top eight fades as it slides down.

## Look
- Warm cream background, near-black text and bars, one orange accent. Heavy grotesk for the title and year (Bricolage Grotesque 700), a clean sans for names and values.
