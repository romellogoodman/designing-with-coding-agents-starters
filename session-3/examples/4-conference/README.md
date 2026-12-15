# Loose Ends, plain

The six pieces from `brief.md`, already working, with no design yet: white, black Inter, the words in place. A starting point that renders, so the night goes into the look and feel, not into getting a first image out.

![All six](set.png)

## What's here

- `layouts/`: one file per piece, named as in `brief.md`: `badge.html`, `slide.html`, `speaker-card.html`, `schedule.html`, `room-sign.html`, `email-header.html`.
- `event.json`: the conference's words, from `brief.md`. Every layout reads from it.
- The six images, as these layouts render them, and `set.png`, all six side by side.

## Using it

Ask your agent to copy the six layouts into `layouts/` and `event.json` into `data/`, then render all six and open them. From there it's yours: your ground, your colours, your type, written down in the Ground and type section of `AGENTS.md`, then the same loop on every piece. Badge first: look at it, mark it up, send it back.

To see one as it is, from the top of this folder:

```
node render.mjs examples/4-conference/layouts/badge.html examples/4-conference/event.json
```
