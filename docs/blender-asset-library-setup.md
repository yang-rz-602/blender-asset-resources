# Blender Asset Library Setup

This guide explains how to turn downloaded models, materials, HDRIs, and animations into a reusable local Blender asset library.

## Suggested folders

```text
BlenderAssets/
  characters/
  materials/
  props/
  scenes/
  hdri/
  animations/
  references/
```

Keep third-party assets in their original folders when possible. Add a small `LICENSE.txt` or source note beside downloaded files so you can trace where each asset came from.

## Register the library in Blender

1. Open Blender.
2. Go to Preferences > File Paths > Asset Libraries.
3. Add your `BlenderAssets` directory.
4. Open the Asset Browser editor.
5. Drag assets into scenes as needed.

## Mark assets

In Blender:

1. Select an object, material, world, pose, or action.
2. Right click and choose Mark as Asset.
3. Add tags such as `character`, `cc0`, `pbr`, `rigged`, `hdri`, or `prototype`.
4. Save the `.blend` file inside your asset library.

## Recommended metadata

For each reusable asset, track:

- Source URL
- Author
- License
- Download date
- File format
- Polygon count
- Texture resolution
- Whether redistribution is allowed
- Whether commercial use is allowed

## Cleanup checklist

- Rename objects and collections clearly.
- Pack or relink textures.
- Remove unused materials and orphan data.
- Apply scale and rotation where appropriate.
- Verify normals and UVs.
- Keep a source `.blend` and export `.glb`/`.fbx` only when needed.
