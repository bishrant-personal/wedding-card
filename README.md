# Wedding card

Bishrant & Mingma's wedding invitation as an interactive 3D gatefold card (three.js). Tap to open, drag to turn.

## Run locally

```
python -m http.server 8142
```

Then open http://localhost:8142. It needs a local server because the card faces load as textures.

## Files

- `index.html`: the whole page (three.js r147 from jsDelivr)
- `front.jpg`, `inside.jpg`, `outside.jpg`: card faces exported from the Illustrator file at 400%
- `gold-mask.png`: the gold foil layer, used to make the foil read as metal
- `*-paper.jpg`: the faces with the paper tone baked in; `paper-normal.jpg` and `paper-rough.jpg` are ambientCG Paper001 (CC0)
- `anim/*.jpg`: micro-animation loops (ribbon, couple, window, stupa, four front corners). Each is 16 frames in a 4x4 grid, made by warping the card's own pixels (no generated art), and played inside that element's rectangle on the face, crossfaded. Rectangles and loop speeds are in `ANIMS` in `index.html`; the frame generators live in `../anim/<name>/`.

## Live

https://wedding-card.bishrant.workers.dev (Cloudflare Worker serving static assets)

To update the faces, re-export the three artboards from `wedding-card.ai` (guides and moodboard hidden) and replace the JPGs.
