# Midjourney Realism

Created by [Jesse Metcalfe](https://github.com/jessemetcalfe) · [@jmetcalfe_ on X](https://x.com/jmetcalfe_)

A portable skill that helps your AI assistant write, revise and critique photographic prompts for **Midjourney V9**. Describe the moment you want. Get a complete prompt you can paste into Midjourney.

**[Download skill ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/latest/download/midjourney-realism.zip)** · [Install](docs/install.md) · [Make your first image](docs/midjourney.md) · [Browse 17 frames and prompts](gallery/README.md) · [Read the skill](skills/midjourney-realism/SKILL.md)

[![A woman with wet dark curls smiles over a navy-clad shoulder outside a theatre.](gallery/images/stage-door.jpg)](gallery/closing-night.md#stage-door)

*Stage Door* · AI-generated with Midjourney V9 · [See the prompt](gallery/closing-night.md#stage-door)

## Start here

1. **Download** the small `midjourney-realism.zip` from the latest GitHub release under **Assets**. You can also choose **Code → Download ZIP** on the repository and extract the folder at `skills/midjourney-realism/`.
2. **Install** it in [your assistant](docs/install.md). Claude, Codex, Gemini CLI and other compatible apps use the same skill files. The setup steps differ.
3. **Give your assistant a brief.** Try the request below.
4. **Make the picture.** Paste just the returned prompt into the Imagine bar on [Midjourney Create](https://www.midjourney.com/imagine) and press Enter. The [walkthrough](docs/midjourney.md) shows how to check settings, choose a result and revise it.

> Use the Midjourney Realism skill. I want a candid vertical phone portrait of a woman laughing just after a swim. A friend took it from close by. Keep the daylight ordinary and show the beach behind her. Give me one complete V9 prompt and one thing to check in the result.

**Prefer to try it first?** The [worked example](docs/midjourney.md) includes the exact prompt used for a V9 generation. You can paste it directly into Midjourney without installing a skill.

## Explore the gallery

| Study | Frames | What to look for |
| --- | ---: | --- |
| [Available Light](gallery/README.md#available-light) | 8 | Phone portraits, window light, loose hair, teeth and smile lines. |
| [Breakwater](gallery/README.md#breakwater) | 4 | Physical movement, contact and restrained reactions. |
| [Closing Night](gallery/README.md#closing-night) | 5 | Two takes of the same prompt and a difficult hand position at a piano. |

[Try four prompts](docs/examples.md) · [Browse the complete gallery](gallery/README.md)

## What changes in the prompt?

| Your intention | Direction the assistant can give |
| --- | --- |
| A spontaneous phone photo | A friend stands close, the forehead touches the top edge and a strip of beach stays visible. |
| An emotional close-up | The subject presses their lips together while the lower eyelid catches the light. |
| A portrait with natural skin | A side window lights the near cheek. Fine texture near the nose gives way to smoother skin toward the jaw. |
| A convincing product photo | A broad white reflection follows the flask’s curve and a small contact shadow anchors it to the table. |

The skill can also critique an image you supply, revise an existing prompt or help you tell Midjourney how a reference should be used.

## What you need

An assistant that can read the instructions is enough to write prompts. To generate images you need your own Midjourney access. Midjourney handles generation and usage charges separately. The small skill ZIP contains text instructions and reference notes. The full repository also includes the example images. It has no executable installer, API connection or account login. It cannot submit a job or spend generation time on its own.

## How we checked it

We used the skill to write 20 new prompts across three portrait and action studies, generated 80 candidates and inspected selected results at full size. Those creative trials were curated. They did not compare the skill against a control group. The [validation record](research/VALIDATION.md) separates those trials from the initial research, the unrendered practice examples and the proposed [benchmark](evaluation/benchmark.md).

- [Photographic direction](skills/midjourney-realism/references/photographic-direction.md) · [V9 settings](skills/midjourney-realism/references/controls.md) · [References and edits](skills/midjourney-realism/references/references-and-edits.md)
- [Research findings](research/RESEARCH.md) · [Sources](research/SOURCES.md) · [Search coverage](research/SEARCH-LOG.md) · [Package review](research/SECURITY-REVIEW.md)

## License and credit

Independent community project. Midjourney and the assistant providers have no affiliation with this project. The [MIT license](LICENSE) covers the original skill and written material. The gallery images, third-party material and trademarks are excluded from that license. See [attribution and reuse](NOTICE.md).
