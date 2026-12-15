# Shaders, pulled out of glsl-studies

Three example tools. Each is one page: double-click it to open it in your browser. No internet needed.

The shaders come from [glsl-studies](https://github.com/gokayfem/glsl-studies) by Gökay Aydoğan (MIT). Each study draws a whole scene; these three already pull out just the pattern, the way you will tonight. Each one takes one study, keeps only the part that makes the pattern, and draws it flat, edge to edge, in colours you pick, ready to go under type.

All three work the same way:

- **Sizes are in pixels.** The preview shows the whole 3000 × 3000 picture; switch to "actual size" to see it at full size.
- **Randomize** picks a new picture. Every picture has a short **code**, and the same code always gives the same picture. Paste a code into the box to bring it back.
- **Moving a setting pins it**, so Randomize keeps it and changes everything else. Click "pinned" to let it go again.
- **Export PNG** saves the picture at 3000 × 3000, named with the tool and the code, like `truchet-tiles-175aigf.png`.

## Halftone screen

![Halftone screen](halftone-screen.jpg)

`halftone-screen.html`. Turns a word, or a photo you drop on the page, into printed dots in two inks on paper, from the study print/lib/05_offset_halftone_rosette.

**Knobs:** The word (or a photo), dot spacing, screen angle, contrast, lightness, rows of the word, soft edges, how much of the second ink, how far off register it prints, and the paper and two ink colours.

**How it was asked for:**

> Make me a tool that turns a word into a halftone print, like a two-colour poster from a print shop. Repeat the word in rows across the whole page. Let me type the word, or drop in a photo instead. I want to set the dot size in pixels, turn the dots to an angle, and add a second ink that prints a little off, the way cheap printing slips. Let me pick the paper and the two ink colours. Randomize, a code so I can get back to one I liked, and Export PNG at 3000 by 3000.

## Contour bands

![Contour bands](contour-bands.jpg)

`contour-bands.html`. A swirling field cut into flat bands of three colours, or drawn as contour lines like a map of hills, from the study showcases/noise/fn-054-warpedFbm.

**Knobs:** Hill size, swirl, number of bands, wobble, line weight (0 fills the bands, more draws only the lines), and the three colours.

**How it was asked for:**

> I like the warped, marbled look in this study, but I want it flat, like a printed map. Cut it into bands of three colours I pick, and give me a switch to show only the contour lines instead. Let me set how big the hills are, how much they swirl, and how many bands there are. Randomize with a code, and Export PNG at 3000 by 3000.

## Truchet tiles

![Truchet tiles](truchet-tiles.jpg)

`truchet-tiles.html`. Square tiles, each with two quarter circles, turned at random so they join into one winding pattern, in two fills and a line, from the study showcases/pattern/fn-071-truchetArcs.

**Knobs:** Tile size, line weight, how many tiles are flipped, turn, and the ground, second fill and line colours.

**How it was asked for:**

> Take just the tile pattern from the truchetArcs study, not the train set. I want the curvy maze filling the whole page in two flat colours, with a thin line where they meet. Let me set the tile size and the line weight in pixels, how many tiles flip, and turn the whole pattern. Pick all three colours. Randomize with a code I can come back to, and Export PNG at 3000 by 3000.
