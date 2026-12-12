# Midjourney Realism

Created by [Jesse Metcalfe](https://github.com/jessemetcalfe) · [@jmetcalfe_ on X](https://x.com/jmetcalfe_)

A portable skill that helps your AI assistant write, revise and critique photographic prompts for **Midjourney V9**. Describe the moment you want. Get a complete prompt you can paste into Midjourney.

**[Download for your app](#choose-your-app)** · [Make your first image](docs/midjourney.md) · [Browse 17 frames and prompts](gallery/README.md) · [Read the skill](skills/midjourney-realism/SKILL.md)

[![A woman with wet dark curls smiles over a navy-clad shoulder outside a theatre.](gallery/images/stage-door.jpg)](gallery/closing-night.md#stage-door)

*Stage Door* · AI-generated with Midjourney V9 · [See the prompt](gallery/closing-night.md#stage-door)

## Choose your app

Choose the app where you type your brief. For example, if you use Gemini Neon inside Antigravity, get the Antigravity download. Each version carries the same photographic guidance and four reference guides.

| Where you work | Download and setup | First step |
| --- | --- | --- |
| **Claude web, desktop & Cowork** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-claude.zip) · [Setup](docs/install.md#claude) | Upload the ZIP intact. |
| **ChatGPT with Skills** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-chatgpt.zip) · [Setup](docs/install.md#chatgpt) | Use the Skills uploader or editor. |
| **Gemini app · including Neon** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-gemini.zip) · [Setup](docs/install.md#gemini-app) | Upload the ZIP intact in Skills. |
| **Codex** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-codex.zip) · [Setup](docs/install.md#codex) | Extract into your project. Includes Codex display settings. |
| **Claude Code** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-claude-code.zip) · [Setup](docs/install.md#claude-code) | Extract into your project for `/midjourney-realism`. |
| **Google Antigravity** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-antigravity.zip) · [Setup](docs/install.md#antigravity) | Extract into your workspace. |
| **Gemini CLI** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-gemini-cli.zip) · [Setup](docs/install.md#gemini-cli) | For existing CLI users. Extract into your project, then reload skills. |
| **Any chat without Skills** | [Text](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-chat.txt) · [Setup](docs/install.md#any-chat) | Attach the text file to a chat or paste its contents. |

**Already using v0.1.0?** You can keep it. The [portable ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/latest/download/midjourney-realism.zip) is unchanged. If two agents read the same folder, install just one copy. [Check your installation](docs/install.md#check-the-installation) · [Test coverage](research/VALIDATION.md#app-packages) · [Checksums](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/SHA256SUMS.txt)

## Try your first brief

After setup, send your assistant this request.

> Use the Midjourney Realism skill. I want a candid vertical phone portrait of a woman laughing just after a swim. A friend took it from close by. Keep the daylight ordinary and show the beach behind her. Give me one complete V9 prompt and one thing to check in the result.

Paste the returned prompt into the Imagine bar on [Midjourney Create](https://www.midjourney.com/imagine). Leave any settings notes or review advice outside the bar. The [walkthrough](docs/midjourney.md) shows a real prompt, how to choose a result and how to revise it. You can try that prompt before installing anything.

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

An assistant that can read the instructions is enough to write prompts. To generate images you need your own Midjourney access. Midjourney handles generation and usage charges separately. The app downloads contain text only. The full repository also includes the example images. The skill has no executable installer, API connection or account login. It cannot submit a job or spend generation time on its own.

## How we checked it

We used the skill to write 20 new prompts across three portrait and action studies, generated 80 candidates and inspected selected results at full size. Those creative trials were curated. They did not compare the skill against a control group. The [validation record](research/VALIDATION.md) separates those trials from the initial research, the unrendered practice examples and the proposed [benchmark](evaluation/benchmark.md).

- [Photographic direction](skills/midjourney-realism/references/photographic-direction.md) · [V9 settings](skills/midjourney-realism/references/controls.md) · [References and edits](skills/midjourney-realism/references/references-and-edits.md)
- [Research findings](research/RESEARCH.md) · [Sources](research/SOURCES.md) · [Search coverage](research/SEARCH-LOG.md) · [Package review](research/SECURITY-REVIEW.md)

## License and credit

Independent community project. Midjourney and the assistant providers have no affiliation with this project. The [MIT license](LICENSE) covers the original skill and written material. The gallery images, third-party material and trademarks are excluded from that license. See [attribution and reuse](NOTICE.md).
