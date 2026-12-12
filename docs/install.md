# Install Midjourney Realism

[Home](../README.md) · [Make your first image](midjourney.md)

A skill is a folder of instructions your assistant can load when you ask for help. Install it in the **app that runs your assistant**. You do not need to train a model, install a Midjourney extension or give the assistant a password.

## 1. Get the right folder

**[Download midjourney-realism.zip](https://github.com/jessemetcalfe/midjourney-realism/releases/latest/download/midjourney-realism.zip)** · [Release notes and checksum](https://github.com/jessemetcalfe/midjourney-realism/releases/latest)

**For an app that accepts uploads**, keep the skill ZIP intact. You can also find it under **Releases → Assets** on the repository page. The automatically generated source archives contain the entire repository.

**For an app that reads folders**, extract that ZIP. Alternatively, select **Code → Download ZIP**, extract the repository, open `skills` and copy the whole `midjourney-realism` folder. [How GitHub source downloads work](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives).

Check that your folder looks like this. Keep the reference files with the instructions.

```text
midjourney-realism/
├── SKILL.md
├── LICENSE
├── agents/
│   └── openai.yaml
└── references/
    ├── controls.md
    ├── examples.md
    ├── photographic-direction.md
    └── references-and-edits.md
```

Read [SKILL.md](../skills/midjourney-realism/SKILL.md) before enabling it. If you only have the source download and need an upload ZIP, compress the **midjourney-realism folder inside skills** once. The archive should open to a single folder with `SKILL.md` immediately inside it.

## 2. Choose your app

### Claude on the web or desktop

1. Open **Plugins → Add → Upload plugin**. If your sidebar still shows **Customize**, use **Customize → Skills → + → Create skill → Upload a skill**.
2. Upload `midjourney-realism.zip`. Check that the skill appears and is enabled. Start a new chat and try the test below.
3. If uploads are missing, check whether your plan and workspace allow custom skills. Claude’s hosting feature requires code execution and file creation even for text skills. If those tools are unavailable, use the manual option below.

[Claude setup](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude ZIP structure](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

### ChatGPT with Skills

Where your workspace supports custom skills, open **Plugins → Skills → Add → Upload from your computer**. Choose the skill archive if the uploader accepts ZIPs. Review the scan result. In a chat, type `@` and select the skill if listed. If the upload option or format is unavailable, use the manual option below. Check your organisation’s sharing policy before uploading.

[ChatGPT Skills and availability](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Skill invocation](https://developers.openai.com/codex/skills/)

### Codex, Claude Code, Gemini CLI and Antigravity

Pick one row. Copy the extracted `midjourney-realism` folder **into** the listed parent directory. Create missing parent folders if needed. A leading dot is part of the directory name.

| App | Parent directory inside your project | Parent directory in your home folder | How to use it |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `.agents/skills/` | Ask for `$midjourney-realism`. In the CLI or IDE use `/skills` or type `$` to find it. Restart if the new skill does not appear. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `.claude/skills/` | Start a fresh session in the project and type `/midjourney-realism` followed by your request. |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `.gemini/skills/` | Run `/skills reload`, then `/skills list`. Ask to use Midjourney Realism for your brief. Review any activation request. |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `.gemini/config/skills/` | Open the workspace and ask the agent to use the skill by name. |

**Which column?** Use the project column to keep the skill with one project. Use the home column to make it available to your own local sessions across projects. The same relative path under a different starting folder has a different scope. Your home folder is the folder belonging to your operating-system account. In a project, start at the top-level project folder.

For example, a project install for Codex ends at `.agents/skills/midjourney-realism/SKILL.md`. Gemini CLI can also read `.agents/skills/`, so a project using both can share that single copy. Avoid installing duplicate copies at the same scope. Local installs may not carry over to remote workspaces.

### Manual option for other assistants

Attach [SKILL.md](../skills/midjourney-realism/SKILL.md), [photographic direction](../skills/midjourney-realism/references/photographic-direction.md) and [controls](../skills/midjourney-realism/references/controls.md) in the same conversation. Add [reference guidance](../skills/midjourney-realism/references/references-and-edits.md) for an edit. If the chat accepts text only, paste their contents. Ask the assistant to follow those instructions for this conversation. Repeat this step in a new conversation if needed.

## 3. Check that it works

> Use midjourney-realism. Write a 3 by 4 vertical V9 prompt for a ceramicist in a quiet workshop. Natural light from one side, hands shaping a bowl, shelves still visible. Give one paste-ready prompt followed by a short visual check.

Look for a single scene description with `--ar 3:4` and `--v 9` at the end with the other controls, followed by a separate check about fingers, clay or light. Check the app’s skill list or activation indicator to verify loading. A plausible answer alone cannot prove activation.

**Missing skill?** Check for a second nested folder, a file called `SKILL.md.txt`, a missing `references` folder or a project opened from the wrong location. In a managed workspace, ask the administrator about skill availability. The manual option works with plain text.

**Updating or removing it** — Save any edits you made first. Replace the installed folder with a reviewed new version or remove just that folder. For uploaded skills, use the app’s disable or remove control. Refresh the skill list or start a fresh session.

[Continue to the Midjourney walkthrough](midjourney.md)

Installation guidance checked against the linked documentation on 12 December 2026. App menus and availability can change. This release has not been installed and tested in every host.
