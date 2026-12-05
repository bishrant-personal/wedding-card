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

To update the faces, re-export the three artboards from `wedding-card.ai` (guides and moodboard hidden) and replace the JPGs.
