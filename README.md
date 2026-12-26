# Ultimate Car Racing 3D

A browser-based single-player arcade racing game.

## Play locally
Serve this folder over HTTP (not by opening the HTML as a file):
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Controls
- A / Left Arrow: steer left
- D / Right Arrow: steer right
- W / Up Arrow: accelerate
- S / Down Arrow: brake
- Space / Escape: pause
- Mobile: on-screen buttons

## Hosting
This repository includes a GitHub Actions workflow that deploys the root folder to GitHub Pages when pushed to `main`. In GitHub, open Settings → Pages and set the source to **GitHub Actions** if Pages is not already enabled.

Three.js r160 is bundled locally in `three.module.js` under its MIT license, so the game does not need a third-party CDN at runtime.
