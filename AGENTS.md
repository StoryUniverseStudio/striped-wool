# Striped wool: notes for AI agents

One material for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Striped wool.blend`, `- 4K`, `- 1K` | The material, with 8K, 4K or 1K pictures. **These are the masters** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **It's a copy of [Wool](https://github.com/StoryUniverseStudio/wool)** with its colour replaced by a ramp labelled `Stripes`. It has no pictures of its own.
- **U is the distance in metres** from the middle of the blanket, to either side.
- **It darkens with `grime`, `tone` and `cavity`,** if the mesh has those point attributes.

## Change it

Edit the materials in the Blender files, and keep all three the same. Keep the material name the same. Then follow the shared guide.
