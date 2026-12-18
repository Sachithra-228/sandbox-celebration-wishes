# sandbox-celebration-wishes

Reusable interactive wish site: 3D rotating cakes, background music, photos, a video wish and a branded end card.
Plain HTML, CSS and JavaScript with Three.js (bundled in `assets/`), no build step.

## Run
Serve the folder with any static server, for example:

    python -m http.server 8765

then open http://127.0.0.1:8765/index.html

## Customise
- Names, ages and cake colours: `CAKES` config at the top of the script in `index.html`
- Photos: `assets/`
- Song: `assets/happy-birthday.mp3`
- Wish video: `assets/wish.mp4`
