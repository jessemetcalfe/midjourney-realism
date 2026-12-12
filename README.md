# Midjourney Realism

Created by Jesse Metcalfe

I built this skill to turn a photographic idea into a prompt you can paste into **Midjourney V9**. Tell your assistant what's happening, how close the camera is and what you want people to notice. You can also give it an existing prompt or a result to critique.

**[Download for your app](#choose-your-app)** · [Make your first image](docs/midjourney.md) · [Browse 17 frames and prompts](gallery/README.md) · [Read the skill](skills/midjourney-realism/SKILL.md)

[![Stage light catches a tear beneath a performer's eye and loose strands of copper hair.](gallery/images/in-the-wings-take-2.jpg)](gallery/closing-night.md#in-the-wings)

*In the Wings, Take 2* · AI-generated with Midjourney V9 · [See the prompt](gallery/closing-night.md#in-the-wings)

## New in v0.3.0

**Fine detail that fits the shot.** Tell your assistant what the viewer should notice. The skill puts those details inside the prompt and gives you something specific to inspect.

| If you ask for | The prompt can describe |
| --- | --- |
| A tight portrait in soft daylight | Pores beside the nose fading across the cheek, a glint along the lower lid and stray hairs catching the window light. |
| A real smile | The cheek lifting into fine folds, with the edges of visible teeth falling into shade toward the corners. |
| A working hand | A thumb pad flattening against clay and a ridge of slip gathering at the nail. |
| A wide action shot | A planted foot, the trailing hem of a coat and a background streaked by a pan. |
| A pristine product | A reflection narrowing at the polished lip and softening across the brushed body. |

[See the guide](skills/midjourney-realism/references/fine-detail.md) · [Try a close portrait](skills/midjourney-realism/references/examples.md#9-a-restrained-smile) · [See what was tested](docs/checks.md#fine-detail-checks)

## Choose your app

Choose the app where you type your brief. For example, if you use Gemini Neon inside Antigravity, get the Antigravity download. Each version includes the same photographic guidance and five built-in guides.

| Where you work | Download and setup | First step |
| --- | --- | --- |
| **Claude web, desktop & Cowork** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-claude.zip) · [Setup](docs/install.md#claude) | Upload the ZIP intact. |
| **ChatGPT with Skills** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-chatgpt.zip) · [Setup](docs/install.md#chatgpt) | Use the Skills uploader or editor. |
| **Gemini app · including Neon** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-gemini.zip) · [Setup](docs/install.md#gemini-app) | Upload the ZIP intact in Skills. |
| **Codex** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-codex.zip) · [Setup](docs/install.md#codex) | Extract into your project. Includes Codex display settings. |
| **Claude Code** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-claude-code.zip) · [Setup](docs/install.md#claude-code) | Extract into your project for `/midjourney-realism`. |
| **Google Antigravity** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-antigravity.zip) · [Setup](docs/install.md#antigravity) | Extract into your workspace. |
| **Gemini CLI** | [ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-gemini-cli.zip) · [Setup](docs/install.md#gemini-cli) | For existing CLI users. Extract into your project, then reload skills. |
| **Any chat without Skills** | [Text](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/midjourney-realism-chat.txt) · [Setup](docs/install.md#any-chat) | Attach the text file to a chat or paste its contents. |

**Upgrading from v0.1.0 or v0.2.0?** Replace your existing copy with the download for your app. The new [fine detail guide](skills/midjourney-realism/references/fine-detail.md) is part of the update. A [portable ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/latest/download/midjourney-realism.zip) is also available. If two agents read the same folder, install just one copy. [Check your installation](docs/install.md#check-the-installation) · [Test coverage](docs/checks.md#app-packages) · [Checksums](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.3.0/SHA256SUMS.txt)

## Try your first brief

After setup, send your assistant this request.

> Use the Midjourney Realism skill. I want a candid vertical phone portrait of a woman laughing just after a swim. A friend took it from close by. Keep the daylight ordinary and show the beach behind her. Give me one complete V9 prompt and one thing to check in the result.

Paste the returned prompt into the Imagine bar on Midjourney Create. Leave any settings notes or review advice outside the bar. The [walkthrough](docs/midjourney.md) shows a real prompt, how to choose a result and how to revise it. You can try that prompt before installing anything.

## Explore the gallery

| Study | Frames | What to look for |
| --- | ---: | --- |
| [Available Light](gallery/README.md#available-light) | 8 | Phone portraits, window light, loose hair, teeth and smile lines. |
| [Breakwater](gallery/README.md#breakwater) | 4 | Physical movement, contact and restrained reactions. |
| [Closing Night](gallery/README.md#closing-night) | 5 | Two takes of the same prompt and a difficult hand position at a piano. |

[Try four prompts](docs/examples.md) · [Browse the complete gallery](gallery/README.md)

## More ways to use the skill

| Your intention | Direction the assistant can give |
| --- | --- |
| A spontaneous phone photo | A friend stands close, the forehead touches the top edge and a strip of beach stays visible. |
| An emotional close-up | The subject presses their lips together while the lower eyelid catches the light. |
| A portrait with natural skin | A side window lights the near cheek. Fine texture near the nose gives way to smoother skin toward the jaw. |
| A convincing product photo | A broad white reflection follows the flask’s curve and a small contact shadow anchors it to the table. |

The skill can also critique an image you supply, revise an existing prompt or help you tell Midjourney how a reference should be used.

## What you need

An assistant that can read the instructions is enough to write prompts. To generate images you need your own Midjourney access. Midjourney handles generation and usage charges separately. The app downloads contain text only. The full repository also includes the example images. The skill has no executable installer, API connection or account login. It cannot submit a job or spend generation time on its own.

## What I look for

At normal size, I want to believe the moment. Then I zoom in where the picture asks me to look. In [Sea Air](gallery/images/sea-air.jpg), I’d check the fingertips against the wet hair and the change in light across the teeth. On a wider frame, I’d start with where the weight lands.

[What changed and how it was checked](docs/checks.md) · [Photographic direction](skills/midjourney-realism/references/photographic-direction.md) · [V9 settings](skills/midjourney-realism/references/controls.md) · [Working with an image](skills/midjourney-realism/references/references-and-edits.md)

## License and credit

This is an independent project. The [MIT license](LICENSE) covers the skill and original writing. The gallery images have separate [terms of use](NOTICE.md).
