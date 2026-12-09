# Lens Grid Demo

A two-page WebGL studio-site study built with three.js.

**Home (`index.html`):** a real-time pastel room flooded with reflective water, an iridescent pearl, a lilac meadow beyond the arches, sunlight with soft shadows, a headline composited inside the WebGL frame, and a custom cursor that stretches with speed and stirs the water.

**Work (`work.html`):** a filmic project grid:

- Image cards ripple and fold back into the distance as they scroll toward the top
- A lens pass adds barrel distortion, chromatic aberration, vignette and film grain
- A GPU fluid simulation lets the mouse stir and push the cards
- Hovering a card brings it into focus: the lens effect clears on that tile and the others dim
- Every layer is adjustable in the **Effect layers** panel

**Controls:** scroll or drag to move, move the mouse to stir, press **L** to toggle the lens.

Each page is a single HTML file. It loads three.js, lil-gui and fonts from public CDNs, so it needs an internet connection.

Covers and project names are generated samples.
