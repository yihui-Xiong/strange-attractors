# Strange Attractors

An interactive Three.js / WebGL particle study of 21 chaotic systems, updated from the Attractor Marks prototype.

## Explore

- Choose an attractor and inspect its differential equations.
- Adjust equation parameters; unstable values keep the last stable shape visible and show a warning.
- Change density (10,000–200,000 particles), exposure, particle size, flow rate and tint.
- Drag to rotate, scroll to zoom, and use **Reset view** to recenter.
- Toggle dark/light backgrounds with **T**, and hide/show the panel with **H**.
- **Pause / Resume** (or **Space** outside a control) freezes particle motion and auto-rotation. Drag, zoom and hand controls remain available to frame a still.
- **Screenshot** (or **S** outside a control) downloads the current artwork as a PNG. **PNG background** lets you keep the current background or choose **Transparent**, without changing the live view. The choice is remembered for the next visit. Controls and webcam video are excluded; the filename includes the attractor, timestamp and a transparent suffix when applicable.
- Auto-rotation starts disabled when the system requests reduced motion.
- Touch devices support dragging, with the configuration panel positioned below the visualization.
- Enable optional MediaPipe hand gestures to rotate with one hand. A mirrored camera preview shows tracking; drag and scroll remain available.

The 21 systems are Lorenz, Aizawa, Dadras, Halvorsen, Thomas, Chen, Lü Chen, Rössler, Sprott, Four-Wing, Rabinovich–Fabrikant, Dequan Li, Arneodo, Nosé–Hoover, Bouali, Burke–Shaw, Genesio–Tesi, Newton–Leipnik, Rucklidge, Shimizu–Morioka and Lorenz 84.

## Keyboard shortcuts

Click the artwork to focus it, then use **Space** to pause or resume, **S** to save a PNG, **H** to hide or show the panel, and **T** to switch the background.

Shortcuts do not run while a form control, button, link or editable text has focus. Held keys and browser shortcuts such as Ctrl+S or Command+S are left alone.

## Hand controls

Click **Enable hand gestures** and allow camera access. Move one hand in front of the camera to rotate the attractor. **Stop hand gestures** releases the camera without resetting the visualization. The camera also stops when the page is hidden or left. If access is denied or tracking cannot load, the visualization remains usable with drag/scroll controls.

The camera is never requested on page load. Video is processed locally in the browser; the application does not upload or save frames. MediaPipe JavaScript and model files are downloaded only after enabling gestures, from the pinned `@mediapipe/hands@0.4.1675469240` package on jsDelivr. Camera access requires HTTPS or localhost.

## Implementation

A fourth-order Runge–Kutta integrator generates 150,000 path samples per system. Particle positions spring toward that path, allowing transitions between systems. A responsive glass panel contains the controls. The page loads Three.js r128 from cdnjs; no build step is required.

## Run locally

Serve this directory with a static web server, for example:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## GitHub Pages

The entry point is `index.html`. Keep `.nojekyll` and the repository's existing Pages publication settings.

Live site: https://yihui-xiong.github.io/strange-attractors/
