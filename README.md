# Cordillera Website — How to build / preview

This workspace is a simple static website consisting of `index.html`, `style.css`, and an `img/` folder. There's no build step required to serve the site — you can preview it directly or run a tiny local HTTP server.

## Quick answers

- Do you need to "build" it? No — it's a static site (HTML/CSS). No bundler or preprocessor detected.
- How to preview locally: open `index.html` in a browser, or run a local HTTP server (recommended).

## Recommended local preview options

1) Open directly
- Double-click `index.html` in Explorer or right-click -> Open with -> your browser.
- Works for simple pages, but some browser features (fetch, service workers) may require an HTTP server.

2) VS Code: Live Server extension
- Install the "Live Server" extension in VS Code and click "Go Live" in the status bar.
- Provides auto-reload when you edit files.

3) Python (works if Python is installed)
PowerShell:

```powershell
# Start a local server on port 8000
python -m http.server 8000
# or (for Python 3 on some installs)
py -3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

4) Node (npx serve or http-server)
PowerShell:

```powershell
# If you have Node.js installed, run without installing globally:
npx serve . --port 8000
# or
npx http-server . -p 8000
```

5) npm script (optional)
If you'd like an npm script to run a dev server, you can initialize the project and install a dev server package:

```powershell
npm init -y
npm install --save-dev serve
# then add a script in package.json: "start": "serve . --port 8000"
npm run start
```

## Deploying the site
- GitHub Pages: push the repo to GitHub and enable Pages from the repository settings (branch `main` or `gh-pages`).
- Netlify / Vercel: connect the repo to the service; it will detect a static site and deploy.
- Drag-and-drop: both Netlify and Vercel allow drag-and-drop of the folder for a quick deploy.

## If you want a real build pipeline (optional)
If you later add SASS, JS bundling, or asset optimizations, you can add a simple Node-based toolchain (e.g., npm + webpack, rollup, or Vite). I can scaffold a minimal setup if you want.

---

If you'd like, I can:
- Create `package.json` with scripts to run a dev server (no install needed for `npx`).
- Install dev dependencies and wire up a basic build (Sass -> CSS, minify, etc.).
- Add a GitHub Actions workflow to automatically deploy to GitHub Pages.

Tell me which of the above you want me to add and I'll implement it.
