# Decks

A virtual pair of beginner DJ decks, modelled on the Pioneer DDJ-FLX4 and drawn like Minesweeper. Hold a key to grab a control, move the mouse to turn it.

## Run it

```bash
python3 -m http.server 8741 --bind 127.0.0.1 --directory deck-looks
```

Then open http://localhost:8741/ in Chrome. Add `#mute` to the address to run it without sound.

## Files

- `deck-looks/index.html` is the whole app: audio engine, built-in songs, library, practice manual and drawing.
- `deck-looks/vim-mockup.html` is an earlier silent design, kept for reference.

Songs and samples you add are stored in the browser (IndexedDB), not in this repo.
