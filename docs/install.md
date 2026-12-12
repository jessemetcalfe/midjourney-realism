# Install Midjourney Realism

[Home](../README.md) · [First image in Midjourney](midjourney.md) · [Test the installation](#check-the-installation)

Choose **where you type your request**. The same model can run inside different apps. For example, use the Gemini app package at gemini.google.com and the Antigravity package inside Antigravity, even if both show Gemini Neon.

| I use | Go to |
| --- | --- |
| A chat app with an upload menu | [Claude](#claude) · [ChatGPT](#chatgpt) · [Gemini app](#gemini-app) |
| An agent in a local project | [Codex](#codex) · [Claude Code](#claude-code) · [Antigravity](#antigravity) · [Gemini CLI](#gemini-cli) |
| A chat with no Skills menu | [Any chat](#any-chat) |

Each link below downloads one version of the same prompting method. Pick one per project. **Code → Download ZIP** on GitHub includes the whole repository and gallery. Use the smaller links here when installing a skill.

## Claude

**[Download for Claude](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-claude.zip)** · [Anthropic setup](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [ZIP structure](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

1. Keep `midjourney-realism-claude.zip` zipped. It contains one `midjourney-realism` folder with `SKILL.md` inside.
2. In Claude on the web or desktop, open **Plugins → Add → Upload plugin**. On the older interface use **Customize → Skills → + → Create skill → Upload a skill**.
3. Upload the ZIP, check that the skill is enabled and open a fresh conversation. Cowork uses the skills enabled on your Claude account.
4. Ask **Use midjourney-realism to write a natural window-light portrait prompt for Midjourney V9.**

If the menu is missing, check workspace permissions and whether Claude allows code execution and file creation for Skills. This package contains only text. You can also use [the chat copy](#any-chat) without changing account settings.

## ChatGPT

**[Download for ChatGPT](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-chatgpt.zip)** · [OpenAI availability and setup](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Using skills](https://learn.chatgpt.com/docs/build-skills)

1. If your workspace offers **Plugins → Skills → Add → Upload from your computer**, open that picker. Where it accepts ZIP archives, choose `midjourney-realism-chatgpt.zip`.
2. If it asks for a Markdown file, extract the ZIP and choose `midjourney-realism/SKILL.md`. The four guides are included inside that file. If you have **Create with editor**, you can also copy the name, description and body from the file into the matching fields.
3. Review the upload scan and follow your workspace rules. Start a new chat, type `@` and choose the skill when listed. Try [the test](#check-the-installation).

OpenAI limits custom Skills to eligible accounts and workspaces. The available file picker can vary. If you have no Skills menu, use [Any chat](#any-chat). If your project is open in Codex, use [Codex](#codex).

## Gemini app

**[Download for the Gemini app](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-gemini.zip)** · [Google upload requirements](https://support.google.com/gemini/answer/17094296?hl=en) · [Transition from Gems](https://support.google.com/gemini/answer/18560919?hl=en)

1. On a computer, open Gemini. Choose **Customize → Skills → Create → Upload**. Look under **More** if Customize is hidden.
2. Select `midjourney-realism-gemini.zip` intact and confirm the upload. This archive opens directly to `SKILL.md`, `LICENSE.md` and `references/`. If your browser automatically extracts it, select the folder containing those three items.
3. In a new chat, type `/` or `@` depending on your interface, select `midjourney-realism` and add [your brief](#check-the-installation).

If your account still shows Gems only, use [Any chat](#any-chat). This package works through Gemini's Skills interface. Choose [Antigravity](#antigravity) when using Neon in Google's coding agent.

## Project installs

**How to extract a project ZIP**

1. Open the ZIP and inspect its contents. The first folder starts with a dot. To reveal hidden folders on macOS press **Command + Shift + .** and on Windows use **View → Show → Hidden items**.
2. Extract into the **top folder of your project**. On Windows, change the destination in **Extract All** to the project itself. If your app creates an outer download folder, move the dot folder from inside it to your project.
3. If the dot folder already exists, **keep it**. Copy just the inner `midjourney-realism` folder into the existing `skills` directory, creating that directory if needed. Back up any earlier copy you edited. Verify the final path below before starting a new session.

To install for your own account instead, copy the inner `midjourney-realism` folder into the home location given for your app. The `~` symbol means your home directory. Choose either home or project scope. A project folder in a shared repository can be seen by others if you commit it.

### Codex

**[Download for Codex](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-codex.zip)** · [OpenAI skill discovery](https://learn.chatgpt.com/docs/build-skills)

- [Extract into the project](#project-installs). Check for `.agents/skills/midjourney-realism/SKILL.md` and `agents/openai.yaml` inside the skill folder. The YAML supplies the display name and a starter prompt.
- Home alternative · `~/.agents/skills/midjourney-realism/`
- Open the project in Codex. Type `$midjourney-realism` followed by your brief. In the CLI or IDE, use `/skills` or `$` to find it. Restart if the entry has not appeared.

### Claude Code

**[Download for Claude Code](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-claude-code.zip)** · [Anthropic command and account sync guide](https://code.claude.com/docs/en/skills)

- [Extract into the project](#project-installs). Check for `.claude/skills/midjourney-realism/SKILL.md`.
- Home alternative · `~/.claude/skills/midjourney-realism/`
- Start Claude Code in that project. Type `/midjourney-realism` followed by your scene. The package includes an autocomplete hint for a scene, revision or critique.
- If you already uploaded the Claude package, check `/skills` for a synced copy first. Keep a single active copy when possible. A local home folder alone is unavailable to remote sessions.

### Antigravity

**[Download for Antigravity](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-antigravity.zip)** · [Google skill locations](https://antigravity.google/docs/skills/)

- [Extract into your workspace](#project-installs). Check for `.agents/skills/midjourney-realism/SKILL.md`.
- Home alternative · `~/.gemini/config/skills/midjourney-realism/`
- Reopen the workspace and ask **Use midjourney-realism to write one Midjourney prompt for a runner at dusk.** Choose your preferred model inside Antigravity.
- A remote agent needs access to the skill in its own environment. If Codex already has this skill under `.agents/skills/` in your project, use that copy for both. Installing both project ZIPs there would overwrite files.

### Gemini CLI

**[Download for existing Gemini CLI projects](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-gemini-cli.zip)** · [CLI skills guide](https://geminicli.com/docs/cli/skills/) · [Google transition notice](https://geminicli.com/)

Google is moving Gemini CLI to Antigravity. For a new Antigravity installation, use [its package](#antigravity).

- [Extract into the project](#project-installs). Check for `.gemini/skills/midjourney-realism/SKILL.md`.
- Home alternative · `~/.gemini/skills/midjourney-realism/`
- Run `/skills reload` and then `/skills list`. Ask to use `midjourney-realism` with your brief. Review the activation request if shown.
- At a given scope the CLI prefers an existing `.agents/skills/` copy. Check there before adding another.

## Any chat

**[Download one plain-text file](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/midjourney-realism-chat.txt)**

Open the text file to review it. Attach it to a chat that supports text files or paste its contents into the conversation. Follow it with the request below. It contains the full instructions, all four guides and the license. This applies to the current conversation. If the chat has a small context limit, start with [the worked example](midjourney.md) instead.

## Check the installation

Look for the name in the app's skill list or invocation picker. Activate it with the method above, then use this request.

> Use midjourney-realism. Write a vertical 3:4 Midjourney V9 prompt for a ceramicist shaping a bowl beside a workshop window. The shelves behind them should stay visible. Give me one copyable prompt and one thing to check in the result.

Expect a scene description followed by parameters including `--ar 3:4` and `--v 9`. A useful check might be whether the fingertips actually touch the clay. A good answer alone cannot confirm skill activation. For a manual conversation, the attached or pasted instructions provide the context.

[Continue to Midjourney](midjourney.md) · [See examples](examples.md)

## Troubleshooting and updates

| Symptom | What to check |
| --- | --- |
| Upload rejected | Check your app and archive name. Gemini wants `SKILL.md` at the top. Claude wants one enclosing folder. Keep the project ZIPs for local extraction. |
| Missing from the agent | Check the exact path, spelling and case. Watch for a second wrapper folder or `SKILL.md.txt`. Open the right project and start a fresh session. |
| Two versions appear | Check project, home and synced copies. Back up local edits before removing an extra copy. |
| Agent asks for missing guides | Keep the complete folder together. The ChatGPT and plain-text versions include the guides inline. |
| Existing v0.1.0 works | Keep it. The photographic instructions are unchanged. Switch if a new installation format helps. |

To update, keep a backup of personal edits and replace just this skill with the current copy. Use the app’s replace or remove option for uploads. To uninstall a project copy, remove only its `midjourney-realism` directory. Leave the parent directories and other skills intact.

[Portable folder ZIP](https://github.com/jessemetcalfe/midjourney-realism/releases/latest/download/midjourney-realism.zip) · [Checksums](https://github.com/jessemetcalfe/midjourney-realism/releases/download/v0.2.0/SHA256SUMS.txt) · [Package review](../research/SECURITY-REVIEW.md) · [Test coverage](../research/VALIDATION.md#app-packages)

Setup guidance checked on 12 December 2026. Account availability and menus can change.
