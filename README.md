# Halo Indonesia — Beginner A1
A free, static, English-supported Indonesian learning module. Ten units, five learning sections per unit, contextual pictograms, vocabulary, answer feedback, downloadable synthetic audio, and local writing/progress storage.

## Publish on GitHub Pages (free)
1. Extract the ZIP. Create a public GitHub repository (e.g. `halo-indonesia-a1`).
2. Upload the **contents** of the extracted `bahasa-a1` folder, including the `assets` folder, to the repository root. Commit to `main`.
3. Open repository Settings → Pages. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. GitHub will show the public website URL when deployment succeeds.

## Local preview
Open `index.html` in a modern browser, or run `python -m http.server 8000` in the project folder and visit http://localhost:8000.

## Customize
Edit `units.js` for learning content, `style.css` for the design, and replace the files in `assets/` if desired. Each numbered SVG uses emoji pictograms; appearance depends on installed fonts. MP3s are generated using eSpeak Indonesian (synthetic voice), not native-speaker recordings. A teacher or fluent speaker should review materials and replace audio if needed before formal instruction. Exact-match exercises give model answers; writing/speaking are self- or peer-assessed. A1 is a target level, not formal CEFR certification. No server, login or external dependencies; progress is stored in the learner's browser, not synced.

## License
Original learning text and SVG layouts: CC BY 4.0. Code: MIT (see LICENSE). The pictograms use system emoji glyphs; font assets are not distributed. Audio is generated speech of the original learning text. Attribution suggestion: Halo Indonesia A1, adapted from original module materials.
