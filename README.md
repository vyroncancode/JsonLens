<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="JSONLENS" width="340">
  </picture>
</p>

<p align="center"><b>See your data differently.</b></p>

JSONLENS is a JSON workspace that lives in one browser tab. Paste something, and you can format it, check it, shrink it, fold it into a tree, search it and take it with you. Your JSON is processed on your own machine and never sent anywhere.

**Live demo:** https://mrvyron.github.io/jsonlens/ (update this if your Pages address differs)

## What it does

- **Format** with 2 spaces, 4 spaces or tabs
- **Validate** with the line and column of the problem, plus a plain-language hint for common mistakes (trailing commas, single quotes, unquoted keys, comments, unclosed brackets)
- **Minify** and see how much smaller it got
- **Tree view** that folds and unfolds, loads big arrays in chunks, and copies a path like `$.features[1].name` when you click a key
- **Search** keys and values; click a result to jump to it in the tree
- **Copy** and **download** the formatted output
- **Open** a `.json` file or drop one on the editor
- **Line numbers** in the editor and in the formatted view
- Works on phones: the input and output become two tabs

### Shortcuts

| Action | Keys |
| --- | --- |
| Format | Ctrl/Cmd + Enter |
| Minify | Alt + M |
| Copy formatted output | Alt + C |
| Download | Alt + D |
| Search | Ctrl/Cmd + K |
| Close search results | Esc |

## Screenshots

Put your own captures in `assets/screenshots/` and link them here, for example:

```md
![Tree view](assets/screenshots/tree.png)
```

## Run it

No build step.

```bash
git clone https://github.com/mrvyron/jsonlens.git
cd jsonlens
# open index.html in a browser, or serve it:
python3 -m http.server 8080
```

### Deploy on GitHub Pages

Push the repo, open **Settings → Pages**, choose the `main` branch and the root folder, and save.

## Built with

Plain HTML, CSS and JavaScript. Fonts are Space Grotesk and JetBrains Mono from Google Fonts; the page falls back to system fonts if they can't load.

## Good to know

- The formatted view previews the first 5,000 lines. Copy and download always use the full text.
- `JSON.parse` stores numbers as 64-bit floats, so integers beyond 2^53 lose precision. That is how browsers read JSON.
- Very large files are limited by your browser's memory.

## Files

```
index.html          the whole app
assets/             logos, icon, favicon, screenshots
LICENSE             MIT
```

## License

MIT. See [LICENSE](LICENSE).

Built with curiosity by [Mr Vyron](https://x.com/mrvyron).
