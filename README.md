# Forever Yours — A Digital Love Universe

Static, responsive love-letter site in Arabic, English, French, and Moroccan Darija. The Darija collection contains 100 original messages in ten themes, ten prayers, and five longer notes. No account or API keys required; designed for GitHub Pages.

## Preview
Open `index.html` in a browser or use a static server. Google Fonts are optional; system-font fallbacks remain available.

## Personalize
- Edit `config.js`: set `startDate` to `"YYYY-MM-DD"` when ready to start the relationship counter. It is intentionally `null` until supplied.
- Adjust `wishes` for the starting symbolic wish count.
- Arabic, English, and French copy is in `index.html`; Moroccan Darija collections are in `moroccan.js` under `categories`, `prayers`, and `long`.

The sound button creates a quiet ambient chord locally only after a user tap; it does not autoplay or fetch a music file. Wish-count changes are saved on that device.

## Publish on GitHub Pages
Upload `index.html`, `config.js`, `moroccan.js`, and `README.md` into the root of the existing repository. In **Settings → Pages**, keep the existing publishing source/configuration unchanged; GitHub Pages should publish the updated static files from the same source. This site uses relative paths.
