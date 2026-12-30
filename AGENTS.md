# Steel angle: notes for AI agents

One adjustable base model, made for Blender with geometry nodes. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Steel angle.blend` | The model. The node group and the object are both called `Steel angle`. **This is the master** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **Origin:** midway along X, at the bottom outside corner. The upright side is at Y = 0, and the flat side points towards +Y.
- **Mitre** shortens the inside, so Length stays the outside length. For a frame, turn each length by 90 degrees.
- **Attributes:** `UVMap`, where 1 unit is 1 metre, and `wear` for rubbed edges.
- **Material slot:** `Metal`.

## Change it

Edit the node group in the Blender file. Keep setting names, slots and the origin the same. Then follow the shared guide.
