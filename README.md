# Taste Collection

A small collection of extracted design-taste canvases. Each entry in `taste/` is a static, self-contained reference for a site's palette, typography, components, motion, and visual rules.

## Use a taste in any project

1. Open the canvas for reference:

   ```sh
   python3 -m http.server 8080
   ```

   Then visit `http://localhost:8080/taste/ardia-dev/` from the repository root. You can also open `taste/<slug>/index.html` directly in a browser.

2. Use it as a design specification:
   - Read the header comment in `index.html` for the palette, type scale, layout, motion, and things to avoid.
   - Copy colour and font variables from the `:root` block.
   - Copy markup and CSS from the individual `<template>` pieces you want to recreate.
   - Copy interactive behaviour only when a piece needs it; most pieces are plain HTML and CSS.

3. Use the fonts:
   - Copy the taste folder's `fonts/` directory with your CSS.
   - Keep the `@font-face` rules and adjust the URLs if your bundler moves assets.
   - Keep the included font licence files with the font files.

4. Embed the whole canvas, if needed:
   - Copy the complete `taste/<slug>/` folder into your app's static assets.
   - Preserve `index.html`, `canvas.js`, `annotate.js`, and `fonts/` together.
   - Serve it statically or frame it; there is no build step or runtime dependency.

For example, copy `taste/ardia-dev/` into `public/taste/ardia-dev/`, then use `/taste/ardia-dev/` as an internal design-reference page.

## Add another taste

1. Add a new folder: `taste/<site-slug>/`.
2. Keep captured source screenshots out of git; they are reference material, not shared assets.
3. Add the taste to `collection.json` and link it from the root `index.html`.

## Licences

The canvas runtime and annotation runtime are MIT-licensed; their notices are in `licenses/`. Font licences are beside the fonts. Keep those notices when copying the corresponding files.
