# Film-Simulations

**Film Shelf** (`film-shelf.html`) is a [Shelf](https://github.com/rohan123089/shelf) tool for Fujifilm X-T3 recipes. It is one HTML file, works offline and makes no network calls.

## Install

On the phone: Shelf → **My files** → add `film-shelf.html` (the file, or **Add from link** with its raw GitHub URL). It also opens directly in a desktop browser.

## What it does

- A photo feed: each recipe is a label on its pictures. Tap the label to see the settings, tap a value to change it.
- Reads the recipe out of X-T3 JPEGs, several at once, and groups photos with matching settings.
- Text shared from another app into Shelf opens as a new recipe.
- Quick add: type shorthand (`cc dr400 5200k r+2 b-4 h-1 s+2`), speak it, paste it or read it from a screenshot.
- A built-in 18% grey card (`grey-card.png` for printing).
- Touch editor with film tiles, plus and minus steps and a white balance shift pad.
- Reads pasted recipe text and says what the X-T3 cannot do (Classic Negative, clarity, grain size, FX Blue, half steps).
- C1–C7 board with trip lists, ticks for what you have typed in, and a warning when slots need different white balance shifts.
- Shutter and ISO card for manual lenses.
- Light meter: reads the exposure of a phone picture, at the spot you tap.
- Grey card check: reads an X-T3 photo of a grey card and suggests a white balance shift.
- Export and import as one JSON file.

## Choosing your camera

Pick your body from the menu at the top (X-T3, X-E4, X-T5, X100VI, GFX and others). The recipe form then shows only the settings that camera has, imports are adjusted to it, and each camera keeps its own C slots. The per-model lists come from general knowledge plus spot checks of public sources, not from each camera's manual, so check anything that does not match your camera's menu.
