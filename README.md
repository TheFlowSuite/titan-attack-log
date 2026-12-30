# Titan Attack Log

A single-page lookup for **Hero Wars: Alliance** guild wars: enter the 5 titans in an opponent's defense and see which 5-titan attack comps have beaten it, with win counts and power numbers.

- Matches come from guild battle logs and screenshots, and are stored inside the page itself.
- Exact matches come first. Near-misses (4 of 5 titans the same) are shown only when labeled "not exact".
- When there are several results, you can sort by strongest defense or most recently logged.
- Works as a home-screen app on iPhone and Android: open the page, then use Share, then Add to Home Screen. It has its own icon (crossed swords in a gold hexagon).
- All the data and logic live in one file (`index.html`). There is no backend or account, and it works offline once loaded.

## Hosting on GitHub Pages
1. Settings, then Pages.
2. Source: **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
3. The page will be live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

## Updating
New results are added to the page's data and the file is replaced: swap `index.html` for the new version and commit it. Leave `manifest.webmanifest` and the `icons` folder in place; they only change if the icon changes.

Hero Wars and all titan names and art belong to their owners (Nexters). This is an unofficial fan tool.
