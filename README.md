# Nazar Amulet 3D

A 3D model of the nazar (evil eye) amulet built with Three.js, designed as a gemstone composed of nested glass-like go stones (biconvex lens shapes).

**[Live Preview](https://ghosthack.github.io/nazar-amulet-3d/)**

## Design

The amulet is constructed from concentric go-piece shaped bodies — each a biconvex lens generated via `LatheGeometry` — stacked from outside in:

| Layer | Shape | Material |
|-------|-------|----------|
| Main body | Go stone, R=1.50 | Deep lapis lazuli glass |
| Sclera | Go stone, R=1.28 | White opalescent glass |
| Cornea | Go stone, R=1.30 (toggleable) | Clear glass dome |
| Iris | Go stone, R=0.88, 1.5× thicker | Sky-blue glass |
| Pupil | Go stone, R=0.30 | Near-black glass, IOR 2.35 (lens effect) |

All materials use `MeshPhysicalMaterial` with transmission, clearcoat, and attenuation to simulate polished glass. A canvas-painted nazar eye pattern disc is sandwiched inside the glass layers for the traditional concentric-circle motif.

## Lighting

Two directional lights placed by clock-face convention:
- **1:30 PM** — warm afternoon light, upper-right
- **9:00 PM** — cool evening light, left

## Controls

- Drag to orbit, scroll to zoom
- **Cornea: OFF/ON** — toggle the clear glass dome layer
- **Save PNG** — export the current view with transparent background

## Run

Open `index.html` in a browser. No build step required — Three.js loads from CDN via import map.
