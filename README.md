# Lens Grid Demo

An interactive WebGL study of a filmic project grid, built with three.js.

- Image cards ripple and fold back into the distance as they scroll toward the top
- A lens pass adds barrel distortion, chromatic aberration, vignette and film grain
- A GPU fluid simulation lets the mouse stir and push the cards
- Hovering a card brings it into focus: the lens effect clears on that tile and the others dim
- Every layer is adjustable in the **Effect layers** panel

**Controls:** scroll or drag to move, move the mouse to stir, press **L** to toggle the lens.

Everything is in a single `index.html`. It loads three.js, lil-gui and fonts from public CDNs, so it needs an internet connection.

Covers and project names are generated samples.
