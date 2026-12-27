# check-me-skill

An AI skill that splits an answer into what is sure and what is guessed, with a way to check each guess.

## Example

An illustration, not a recorded session.

```text
You: /check-me what time does Harbourlight Toy Museum open on a public holiday?

AI: Sure
- Many places change their hours on public holidays. That is general knowledge, not a fact about this museum.
Guessing
- The opening time: I don't know. Check the museum's website or call them.
sure is only my own opinion. check anything that matters.
```

## What it does

- Answers in two lists: Sure, with the ground for each, and Guessing.
- Gives a way to check each guess without asking the AI again.
- Says "I don't know" instead of filling a gap.
- Stays just as unsure if you push it to be certain.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the check-me skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/check-me-skill/main/skills/check-me/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called check-me, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as check-me/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/check-me-skill.git
mkdir -p "$skills"
if [ -e "$skills/check-me" ]; then echo "check-me already exists - nothing copied"; else cp -R check-me-skill/skills/check-me "$skills/check-me"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/check-me-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\check-me") { "check-me already exists - nothing copied" } else { Copy-Item -Recurse check-me-skill\skills\check-me "$skills\check-me" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/check-me/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. Then type `/check-me` and your request in the same message. It only needs what you type, so it works in a chat window.

## Use

Run it with your question, or on its own after an answer.

| Tool | How to run it |
|---|---|
| Claude Code | `/check-me` |
| Codex | `$check-me`, or pick it from `/skills` |
| Cursor | type `/`, then pick `check-me` |
| Antigravity CLI | `/check-me` |
| Gemini CLI | ask for the check-me skill by name |

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/check-me-skill/main/skills/check-me/SKILL.md and show me how it differs from my installed check-me skill (Claude Code: ~/.claude/skills/check-me/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/check-me/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `check-me-skill` folder, move your old `check-me` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `check-me` from your skills folder (`~/.claude/skills/check-me` or `~/.agents/skills/check-me`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - first reply only, see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| ChatGPT, Gemini chat, Claude.ai and other chatbots (pasted text) | Should work - follows its published skills format, not tested yet |

## Limits

- The two lists are the AI's own opinion of itself. Something under Sure can still be wrong.
- Counting and sums are a known weak spot. In one earlier test run it put a wrong letter count under Sure.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Made by

Made by Ike Lim - ikelim.dev
