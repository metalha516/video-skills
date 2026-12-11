---
name: zack-d-films
description: Make a 3D-cartoon "what if" science explainer as a 9:16 animation, in the style of Zack D. Films. Use when the user types /zack-d-films, or asks for a cartoon explainer of what happens in the body or brain when something happens.
---

# /zack-d-films

Turns a "what happens when..." question into an 8-second cartoon explainer: a character does the thing, the camera dives inside the body to show the science, then pulls back out for the payoff.

## Output
- One self-contained HTML file, `zack-<topic>.html`. The stage is 1080x1920, scaled to fit the window, and plays on load and loops.
- `window.seek(t)` draws the exact frame at `t` seconds (everything is a function of time, no CSS animations or timers), so it can be rendered frame by frame. `?t=3.2` in the URL freezes on that frame.
- Keep text inside the safe zone: 140px from the top, 380px from the bottom, 60px from the sides.

## The four beats (8 s)
| Time | Beat | What's on screen |
|---|---|---|
| 0-2.2 s | Setup | The character doing the thing (sips coffee, phone buzzes). Slow push-in. Caption pops in word by word, lower left: "you take a sip..." |
| 2.2-2.9 s | Dive in | A circle opens on the forehead (or chest, stomach) with a glowing pink rim and grows until it fills the frame. Push the camera into it at the same time. |
| 2.9-6.2 s | The science | Inside view: cells, receptors or organs as friendly 3D shapes with faces. Show the mechanism moving (molecules float in and dock, signals bounce off). One label pill for the key molecule ("ADENOSINE"). Caption builds word by word over two lines, with the key word in orange and the second key word in blue ("caffeine blocks the 'tired' signal"). Rings pop round each thing that changes. |
| 6.2-6.6 s | Pull out | The circle shrinks back to the character. |
| 6.6-8 s | Payoff | Character reacts (eyes pop open, hair springs up), yellow burst lines round the head, "...so you feel" small, then one huge yellow word with a dark outline that pops in ("AWAKE"). Hold. |

## Look
- Soft 3D cartoon: big heads, round shapes, glossy lighting, lavender-blue background with bokeh for the outside, purple-magenta with pink membranes for the inside.
- If you can generate images, make three stills (character before, character after, the inside scene without the moving parts) and animate them in code: camera moves, crossfades, sprites for the moving parts. Otherwise draw it with SVG and gradients.
- Captions: heavy rounded sans (Bricolage Grotesque 700), white with a dark drop shadow, 48-56px. Payoff word 100-130px.

## Rules
- The science has to be right. Say it the simple way, but don't say anything false. If it's a simplification, keep the caption cautious ("blocks the 'tired' signal", not "cures tiredness").
- One idea per video. If the question needs two mechanisms, pick the one people find most surprising.
- No real people's faces unless the user gives you their photo and asks for it.
