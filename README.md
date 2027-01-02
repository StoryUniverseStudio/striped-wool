# Striped wool

Cream wool with rust, tan and blue-grey stripes, for Blender and Cycles.

![A cream blanket with rust, tan and blue-grey stripes](images/preview.jpg)

- **Woven stripes** that cross the cloth at fixed distances
- **Any colours:** one colour ramp sets every stripe
- **Three texture sizes:** 8K, 4K and 1K
- **CC0:** free for anything, with no credit needed

## Quick start

It reads its pictures from [Wool](https://github.com/StoryUniverseStudio/wool), so that folder has to sit beside this one. This gets both:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/striped-wool
python3 asset-format/asset_tool.py fetch striped-wool
```

Then append or link the material **Striped wool**:

| File | For |
|---|---|
| `Striped wool.blend` | Close-ups |
| `Striped wool - 4K.blend` | Normal shots |
| `Striped wool - 1K.blend` | Backgrounds |

- **UVs in metres:** the cloth needs a UV map called `UVMap`, where 1 unit is 1 metre. The stripes follow U, measured from the middle of the blanket.
- **For other stripes,** change the ramp labelled **Stripes** in the material.
- Made and tested in Blender 5.3. Older versions haven't been tested.

## Textures

None are included. It uses the ones in [Wool](https://github.com/StoryUniverseStudio/wool), with the colour replaced.

The texture is from [Poly Haven](https://polyhaven.com/), released under CC0. The photography is by colormass, and the processing by Rico Cilliers. No credit is required, but they deserve it.

| Used for | Texture | Original | Downloads used |
|---|---|---|---|
| Wool | Caban | [Poly Haven](https://polyhaven.com/a/caban) | 8K JPG: [colour](https://dl.polyhaven.org/file/ph-assets/Textures/jpg/8k/caban/caban_diff_8k.jpg), [normal](https://dl.polyhaven.org/file/ph-assets/Textures/jpg/8k/caban/caban_nor_gl_8k.jpg), [roughness](https://dl.polyhaven.org/file/ph-assets/Textures/jpg/8k/caban/caban_rough_8k.jpg) |

See [Poly Haven's licence page](https://polyhaven.com/license) for their terms.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and settings are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** made the material with Blender's Python tools, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** now lists Wool 1.0.1. The Blender files are the same
- **1.0.0:** first version. It was part of [Wool blanket](https://github.com/StoryUniverseStudio/wool-blanket) before
