# Strike Arena — Browser FPS

A small, original browser-based first-person shooter prototype built with Three.js.

## Play
Open `index.html` through a local static server or publish the repository with GitHub Pages.
The game imports Three.js from jsDelivr, so an internet connection is required.

## Controls
- `W A S D` — move
- Mouse — look around
- Left mouse button — fire
- `R` — reload
- `Shift` — sprint
- `Esc` — pause / release mouse

## Features
- First-person camera and pointer-lock mouse look
- Simple arena map with cover
- Original primitive 3D weapon and bot models
- Shooting, hit detection, ammo, reload, health and rounds
- Responsive canvas rendering

## Assets and scope
All models in this prototype are original primitive meshes generated in code. It does not include Counter-Strike, CS 1.6, Valve, or other third-party game assets, maps, sounds, logos, or models.

## Run locally
Because the project uses JavaScript modules, serve the folder over HTTP, for example:
`python3 -m http.server 8000`
Then open `http://localhost:8000`.

## License
MIT
