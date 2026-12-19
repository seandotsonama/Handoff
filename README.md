# Handoff

Handoff is a Codex skill that lets you pick up a project in a fresh chat. Before you leave the current chat, ask Codex to save a handoff. It writes `HANDOFF.md` in your project’s top-level folder with the decisions you made, what you tested, and what to try next.

## Install

With Git installed, run this once in Terminal on macOS or Linux, or in PowerShell on Windows. It makes Handoff available across your local Codex projects.

```sh
git clone https://github.com/seandotsonama/Handoff.git "$HOME/.agents/skills/handoff"
```

**Without Git**, create the folder `.agents/skills/handoff` inside your home folder. Save [the raw SKILL.md file](https://raw.githubusercontent.com/seandotsonama/Handoff/main/SKILL.md) there as `SKILL.md`. That single file contains the entire skill. No scripts or extra packages are required.

Open your project in Codex. Look for `handoff` in the desktop app’s **Skills** list or type `$handoff` in the CLI or IDE extension. If it’s missing, check that the file is named `SKILL.md` and restart Codex. See [OpenAI’s skills guide](https://learn.chatgpt.com/docs/build-skills) for details.

## Save and resume

**In the current chat**, ask Codex to save the work so far.

> Use the handoff skill to save a handoff for this project. Include the last test result and the first thing to try next.

Codex reads any existing `HANDOFF.md`, keeps the context that still applies, and updates it using the conversation and project files. It returns the full path to the saved file.

**In a fresh chat**, open the same project and give Codex this prompt.

> Read HANDOFF.md in the project root. Check what’s changed since it was written, then continue with the first unfinished step.

If the new chat opens in a different folder, paste the full path Codex returned. The new chat needs access to the project files.

## What gets saved

| Section | What the next chat learns |
| --- | --- |
| Goal | What you’re trying to accomplish and which decisions still apply |
| Current Progress | What’s done, what’s blocked, which files changed, and what was verified |
| What Worked | Which approaches succeeded and how to repeat them |
| What Didn't Work | What failed and any known cause |
| Next Steps | What to do first and which decisions or approvals are pending |

See [an example handoff](HANDOFF.md). Your project gets its own file. Review it for sensitive details before sharing it or committing it to a public repository.
