# Inside the human cell

An illustrated guide to the parts of a human cell, with a short case to solve. Learners open the cell, explore eight parts in any order, then follow a protein to find where it stops on its way out.

Try it: https://petersheimhq.github.io/inside-the-human-cell/

Plain HTML, CSS, JavaScript and SVG. No build step, no backend, no tracking, and nothing loads from another site.

## What it does

- **Explore:** click a part on the drawing or in the list. The view zooms in on that part, with a plain description and a memory trick.
- **Solve a case:** four short questions and one animation. Every wrong answer explains itself, and learners can try again as often as they like.
- **Look closer:** zoom in and out, and turn the color or the labels off.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page: wording, styles and behavior |
| `shapes.json`, `closeups.json` | Outlines of the parts, for clicking, coloring and close-ups |
| `*.webp` | The drawings |
| `fonts/` | Lora, shipped locally |

## Preview it on your computer

Run `python3 -m http.server` in this folder, then open http://localhost:8000. Opening `index.html` directly won't work, because browsers block the outline files.

## Embed it

Use the address above in an "embed a site" box. At 980 x 640 on a computer, everything fits without scrolling. On phones, make the box tall (about 880 px).

## Accessibility

- Every part and button works with a keyboard, and Escape goes back.
- Right and wrong answers use symbols and words, not color alone.
- Animations turn off when a device asks for reduced motion.
- It passed automated accessibility checks. It hasn't been tested with a screen reader yet.

## Credits

- Concept, learning design and direction: JD Petersheim. This is a rebuild of a piece JD made in 2021.
- Drawings: made with ChatGPT under JD's direction, then colored, sharpened and combined in code. The ribosome close-ups are drawn in code.
- Code: written by Claude, Anthropic's AI model, under JD's direction.
- Font: Lora, SIL Open Font License (`fonts/Lora-OFL.txt`).

## Sources

- [Eukaryotic Cells](https://openstax.org/books/biology-2e/pages/4-3-eukaryotic-cells) and [The Endomembrane System and Proteins](https://openstax.org/books/biology-2e/pages/4-4-the-endomembrane-system-and-proteins), OpenStax Biology 2e
- [How Cells Obtain Energy from Food](https://www.ncbi.nlm.nih.gov/books/NBK26882/), Molecular Biology of the Cell
- [Lysosomes](https://www.ncbi.nlm.nih.gov/sites/books/NBK9953/), The Cell

This is a teaching model, not to scale. The stuck protein is an invented case.
