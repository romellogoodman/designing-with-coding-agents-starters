# Session 3 starter

For Designing with Coding Agents, Session 3. Before dinner you build three tools of your own: small web pages that make pictures, first from a gradient, then from a photo on a grid, then from a shader. The `examples` folder has three finished ones of each kind to start from. After dinner you pick one tool, design a look and feel for one conference, Loose Ends, write it down as rules for your agent, and make its whole set: six pieces, then more formats and versions that test whether your rules hold. Everyone makes the same set, the same way.

## Start here

1. Unzip this folder somewhere easy to find, and open it in your coding agent (Claude Code, Codex or Grok Build). Keep it outside your Session 1 and Session 2 folders: `AGENTS.md` files stack, so one in a folder above this would mix the old rules with tonight's.
2. Ask your agent to run `npm install` in this folder and tell you if it worked. It ends with a line about "vulnerabilities". That is normal here and nothing to fix.
3. Open `canvas.html` in a browser by double-clicking it. It is empty for now. Every piece your agent makes shows up there; reload the page after each one.

## What's here

- `examples/`: nine finished tools, three of each kind, with the prompts that asked for them. Double-click one to try it. `examples/4-conference/` has every conference format, plain and already rendering, to start from after dinner.
- `tools/`: your tools. Each is one web page; open it by double-clicking. After every change your agent makes, reload the page and look.
- `grounds/`: the pictures you export from a tool to use in the conference set.
- `brief.md`: the conference, its words, and everything to make, with sizes.
- `AGENTS.md`: what your agent reads first. It explains this folder to the agent. After dinner, your rules for ground and type go at the end of it. It is a plain text file: open it in any text editor to read what your agent is following.
- `layouts/`: one file per piece. `data/`: the words that go into them. Your agent writes both. A layout opened on its own looks broken: look at the images in `out/` instead.
- `out/`: the pieces, as images.
- `canvas.html`: the wall where you see everything you've made, side by side. Drag an image onto another to start a group, and click a group's name to change it.
- `render.mjs`, `wall.mjs`: the small scripts your agent runs to make an image and to put several images in one picture. You never need to open them.

## Good to know

- The shaders come from [glsl-studies](https://github.com/gokayfem/glsl-studies) by Gökay Aydoğan (MIT licence). Most of them draw whole scenes, a pear or a toy train. Ask your agent to pull out the pattern underneath, not the scene, as the three in `examples/3-shaders` do.
- If Chrome asks whether a tool may download several files, click Allow.
- For pictures going into the conference set, export with grain off and big enough to crop (3000 × 3000 for a pattern), and put them in `grounds/`.
- The only typeface in the pieces is Inter.
- Your agent cannot see your browser or your screen. To show it something, take a screenshot, draw on it, and drop it into the chat. If a tool goes blank, copy any red message on the page to your agent.
- If an image looks broken (words off the edge, things on top of each other), say so. The script that makes the images cannot tell, so your agent has to look, and so do you.
- To take an image off the canvas, delete its file from `out/` (or ask your agent to).
