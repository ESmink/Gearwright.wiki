# Graphics Pipeline

Gearwright model authoring uses Python 3.11 or newer with NumPy 2.x and Pillow 10–12. Use the `python` command. The repository does not install Python or its dependencies.

Edit one family in `graphics/models/`, then validate and build:

```powershell
python -m unittest discover tests/graphics
.\tools\graphics\Build-Graphics.ps1 -PythonPath python
```

The definitions use Vintage Story model units, where 16 units equal one block. They emit ordinary shape JSON under `assets/gearwright/shapes/`; package builds do not execute Python. Texture recipes remain under `graphics/recipes/` and use logical asset references. Generated shape JSON and review images are build output and should not be hand-edited.

The deterministic CPU photoshoot accepts direct shapes, block/item assets with `--state`, and named review scenes. It supports named views, `--orbit`, explicit camera vectors, orthographic framing, non-square output, animation frames and progress, contact sheets, named assemblies with `--explode`, `--hide`, `--only`, `--ghost`, labels, neighbors, comparison-oriented roles, strict textures, and diagnostic lighting.

```powershell
python tools/vs_photoshoot.py --vintage-story <game-directory> --mod . --scene passive_fluid_pump:side-tank-active --animation pressure --frames 0,14.5,29 --contact-sheet --strict-textures --output graphics/generated/photoshoot/passive-pressure
```

The photoshoot uses flat cuboid normals, nearest-neighbor sampling, an opaque depth pass, and a separate transparent pass. It is for geometry, UV, framing, and legibility review. Vintage Story remains authoritative for atlas behavior, particles, dynamic lighting, block-entity composition, and animation startup/blending. Final verification must load every generated shape in the game and scrub the passive pump's `pressure` animation at frames 0, 14.5, and 29.
