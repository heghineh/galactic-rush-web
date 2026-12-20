# Galactic Rush — browser edition

This is a browser-native 3D game built with Three.js. It is designed to deploy as a **Render Static Site** from a GitHub repository. The Unity project remains separate; a Unity Editor is not needed to edit or deploy this edition.

## Run locally

The game imports Three.js as an ES module from jsDelivr, so open it through a local web server (not by double-clicking `index.html`). One option is Python:

```powershell
cd GalacticRushWeb
py -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on Render

1. Create a GitHub repository and upload the contents of this folder.
2. In Render, choose **New → Static Site** and connect that repository.
3. Leave **Build Command** empty and set **Publish Directory** to `.`.
4. Deploy. Render serves the static site at its `onrender.com` URL and can redeploy after pushes.

No server process or backend is required. Player credits and upgrades are saved in the browser's local storage.

## Controls

- `W` / `↑`: accelerate
- `S` / `↓`: brake
- `A` / `←`, `D` / `→`: steer
- `Shift`: boost
- `Space` / `Control`: move vertically
- `Esc`: pause

## Files

- `index.html`: game shell and UI
- `styles.css`: responsive HUD, garage and race overlays
- `src/main.js`: Three.js world, ship, track, race loop, controls and saved progress

The game loads Three.js and the display font from public CDNs, so a first visit requires internet access. Render hosts the game files; it does not run Unity or compile this project.
