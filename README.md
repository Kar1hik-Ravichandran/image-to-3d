# Image to 3D — Spatial & PBR Mesh Studio

A zero-build, single-page browser studio that turns any image into an interactive **Pop-Out 3D** spatial scene or watertight **2.5D 3D mesh** with real studio PBR lighting, Crevice AO shading, an interactive depth-map brush, and built-in exporters.

> **Live / Offline Ready**: Uses a bundled local copy of Three.js (`r128`) so the core studio works 100% offline with no build tools or installs. Only the optional **AI Depth** model downloads weights on first use.

## Features

- **4 3D Modes**
  - **Pop-Out**: Frameless spatial 3D effect with cursor parallax, floating sway/bob motion, curved panoramic wrap for full photos, and smooth volumetric rounding for cutouts.
  - **Solid**: Organic inflated object using an exact 2D Euclidean Distance Transform and tangential silhouette smoothing (mirror, dome, or flat back).
  - **Extrude**: Crisp 3D cutout badge/silhouette with configurable thickness, edge bevel, and watertight side walls.
  - **Relief**: Full-image heightmap with high-pass fine detail on a solid backing block.
- **Image Input**: File upload, direct **Image URL** (with CORS check), drag-and-drop, clipboard paste (`Ctrl+V`), plus 3 built-in procedural samples (**Bear**, **Badge**, **Mountain**).
- **Optional In-Browser AI Depth**: One-click **Depth Anything V2 Small** neural depth estimation via Transformers.js (WebGPU with WASM fallback) for realistic depth on uploaded photos.
- **Interactive Depth-Map Brush (`Paint`)**: Paint **Pull +** / **Push −** touch-ups directly onto the depth map with adjustable brush size and strength.
- **Cutout Masking**: Dominant border-color detection with redmean perceptual color distance, eyedropper background picker (click preview thumbnail), interior hole removal, and speck cleanup.
- **Studio PBR Rendering**: Procedural `PMREMGenerator` softbox HDR environment map, `MeshPhysicalMaterial` presets (**Vinyl**, **Ceramic**, **Clay**, **Metal**), **Matte / Satin / Gloss** finishes, baked **Crevice AO** vertex shading, 4 lighting rigs (**Studio**, **Warm**, **Neon**, **Drama**), exposure, FOV, spin speed, custom backdrop color, and **Anaglyph red/cyan 3D** stereo mode.
- **Exporters (Zero Extra Libraries)**
  - **GLB** (glTF 2.0 binary with embedded texture, normals, UVs, PBR material, and baked `COLOR_0` AO)
  - **STL** (binary, scaled ~80 mm for 3D printing)
  - **OBJ** (vertices, UVs, normals)
  - **PNG** (transparent viewport snapshot)
  - **Depth Map PNG** (grayscale heightmap)
  - **4s WebM Video Clip** (`captureStream` + `MediaRecorder`)
- **Performance & UX**: Inline Blob **Web Worker** for masking/EDT/high-pass analysis, `localStorage` settings persistence, 4-tab studio sidebar (**Create · Sculpt · Look · Export**), **Full Screen (`F`)**, and **Hide HUD (`H`)**.

## Quick Start

Open `image-to-3d.html` directly in a modern browser, or serve locally:

```bash
python -m http.server 8765
```

Then visit `http://127.0.0.1:8765/image-to-3d.html`.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `R` | Reset view |
| `F` | Toggle full screen |
| `W` | Toggle wireframe overlay |
| `Space` | Toggle auto-spin |
| `H` | Hide / show HUD |
| `Arrows` | Orbit camera |
| `Esc` | Close popover / exit HUD-hidden / exit full screen |

## License

Built with [Three.js](https://threejs.org/) (`r128`, bundled locally as `three.min.js`).
