# 🎮 MP Busters — WebGL Build

Playable WebGL export of the "MP Busters" game, built in Unity for the iGEM Athens 2025 team.

This repo is the compiled build only — no C# source lives here. The Unity project source is in a separate private repo ([`Igem_Final`](https://github.com/kaltsisgeorge/Igem_Final)).

## Contents

| Path | Description |
|---|---|
| `Build/` | Compressed Unity WebGL build files |
| `TemplateData/` | Page assets (loading bar, styling) |
| `index.html` | Entry point that loads the build |

## Running it locally

Unity WebGL builds need to be served over HTTP — opening `index.html` directly from disk (`file://`) won't work due to browser CORS restrictions on the compressed build files.

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Any static file server works (`npx serve`, VS Code's Live Server, etc.).

## Hosting

Static files only, no backend required — deployable as-is to GitHub Pages, Netlify, Vercel, or similar.
