# Huefold

Build a five-color palette and see it change the light over a mountain lake. Each swatch controls a different part of the illustration, from the forest in the foreground to the sun and its reflection.

<img width="1128" height="772" alt="image" src="https://github.com/user-attachments/assets/0cb9546e-6b6c-4b64-a441-269a1c877769" />

## Run locally

Download `index.html` and open it in a modern browser. The page runs offline with no dependencies or build step.

## Make a palette

1. Choose **Shuffle** to generate a new palette. You can also press **Space** when the page has focus.
2. Select the padlock on a swatch to keep that color while you shuffle the others.
3. Use the arrow buttons to undo or redo a shuffle. The page keeps the last 100 palettes until you reload it.
4. Click a swatch to copy its HEX code, or choose **Copy CSS** for all five colors as CSS custom properties.
5. Choose **Save SVG** to download the full landscape as a scalable vector image.

## How it works

The generator starts with a random hue and spreads five colors along an arc of the color wheel. Each layer has a different lightness, so the forest stays darker than the sky. JavaScript converts the colors to HEX and applies them to the inline SVG. The layout adapts to narrow screens using CSS media queries.

To change the starting palette, edit the first entry in `palettes` in `index.html`. Keep the five colors in order from darkest to lightest.
