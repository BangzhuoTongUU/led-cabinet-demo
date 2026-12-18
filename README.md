# WPO 1M LED cabinet: scroll demo

A scroll-driven 3D web page. It starts with every part of one outdoor LED display cabinet (BESD WPO 1M) laid out, assembles it as you scroll, then joins six cabinets into a 3 × 2 m video wall that shows the BESD logo.

Live page: served by GitHub Pages from the `main` branch root.

## Files
- `index.html`: the page (three.js 0.186.1 from jsDelivr, no build step).
- `model.gltf.json`: the cabinet model with its `Assemble` animation, built in Blender. It is a glTF file with the binary data embedded; the page rebuilds a GLB from it in memory.

## Credits
- 3D model: built from BESD's published WPO 1M dimensions. Internal layout, pixel pitch (P3.91) and parts are an illustrative reconstruction, not a factory drawing.
- BESD name and logo belong to their owner.
- Typeface: Geist and Geist Mono by Vercel, SIL Open Font License 1.1 (loaded from Google Fonts).
- Rendering: three.js, MIT License.
