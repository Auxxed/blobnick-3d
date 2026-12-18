# Blobnick 3D

Stylized original 3D character model created in Blender and exported as glTF Binary (`.glb`) for real-time engines and web viewers.

## Previews

| Front View | Three-Quarter View |
| --- | --- |
| ![Blobnick front render](blobnick-front.png) | ![Blobnick three-quarter render](blobnick-threequarter.png) |

## Included Files

- `blobnick.blend` — Blender source scene
- `blobnick.glb` — Web / game-engine ready glTF 2.0 binary export
- `blobnick-front.png` & `blobnick-threequarter.png` — Reference renders

## About the model

| | |
|---|---|
| Made in | Blender 5.2 (exported with the Khronos glTF Blender I/O add-on) |
| Meshes | 13 separate parts (head, eyes, hair, lips and so on) |
| Size | about 96,000 vertices and 189,000 triangles |
| Materials | 8 plain-color materials, no image textures |
| Rig and animation | none: it is a static pose |

At 189,000 triangles it suits close-up renders and web viewers. For a game, add a Decimate modifier in Blender before you export.

To look at it without installing anything, drag `blobnick.glb` onto [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/). In Blender, open `blobnick.blend`, or use **File → Import → glTF 2.0** on the `.glb`.

## License

The model and the renders are © 2026 Auxxed, under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): use, change and share them, also commercially, as long as you credit "Blobnick by Auxxed". The full text is in [LICENSE](LICENSE).
