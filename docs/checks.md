# What changed in v0.3.0

[Home](../README.md) · [Installation](install.md) · [Fine detail guide](../skills/midjourney-realism/references/fine-detail.md)

## Fine detail checks

My test for a useful prompt is simple. If I copy only the text inside the block, does it still describe the detail I asked for?

For a close portrait, try changing “realistic skin and an expressive smile” to “Pores beside her nose soften across the cheek. Her cheek lifts into a fine fold below the eye as she smiles, lips together.” Keep everything else fixed. Pull the camera back until she’s small in the frame, and the detail that matters might be the weight on her front foot or the way her jacket swings.

During development, two separate sessions tried the same six briefs, once with v0.2.0 and once with the revision. A third session tried six different briefs with the self-contained edition. Here’s what stood out across those 18 prompt responses.

| Brief | What the check showed |
| --- | --- |
| Daylight portrait with a closed smile | Both versions placed the pores and kept the mouth closed. The revision also tied the cheek lift to a fold below the eye. |
| The same subject small in a wide pan | Both recognised that pores would disappear. The versions chose different ratios, so the final instructions distinguish subject size from frame shape. |
| A pristine chrome kettle and a potter shaping a wet rim | Both handled material changes. The revised clay prompt described the supporting hand and a bead of slip at the nail. |
| An edit without the source and a single-eye crop under 420 characters | The responses flagged the missing image and respected the crop. The instructions now explain why a single eye cannot show eye spacing. |
| A stylised portrait, a wet dog, a food scene, a mirrored room, a short smile prompt and a night action shot | The responses kept the unusual facial features, described contact, separated hot and cold surfaces and handled a tight character limit. The night prompt changed the stylize setting more than necessary. The final instructions preserve the nearest valid setting when that suits the brief. |

These were small, one-off writing tests during development. The earlier version already handled several cases well. The update makes those decisions explicit and includes a way to diagnose missed details. There was no new image trial for v0.3.0 or measurement of image quality.

## App packages

Every edition includes the same five guides. The packaging changes how your app finds the skill and presents the prompt.

- **Codex** found one enabled project skill with the expected display name and no parsing errors in an isolated project.
- **Claude, Claude Code, Gemini, Antigravity, Gemini CLI and the portable edition** were checked for the intended folder layout, entry file, supporting files and matching guide contents.
- **ChatGPT and plain text** include all five guides inline so they work as single documents.

The checks cover local files and Codex discovery. They don’t establish that every hosted account offers skill upload or that every assistant will follow a brief the same way.

The eight ZIPs and the plain-text edition contain only text. The checks cover archive paths, unexpected files, external links, personal identifiers, credential patterns and matching checksums. Before installing, you can open the files and read the instructions. To check a download, compare its SHA-256 digest with the matching entry in `SHA256SUMS.txt` for this release.

## Gallery

The [17 selected frames](../gallery/README.md) come from three earlier V9 studies. Closing Night had five prompts, Breakwater six and Available Light nine. Four candidates per prompt gave 80 images to choose from. Some frames hid a hand in motion or let a reflection take over too much of the eye.

The gallery shows selected results. It includes 14 full-frame upscales and three HD originals resized for display. You can read the exact prompts alongside the images. The practice prompts in the skill are separate writing examples.
