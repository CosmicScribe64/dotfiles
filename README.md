# dotfiles

My Bash, Vim, and agent skill configuration.

## Install

Copy [.bashrc](.bashrc), [.vimrc](.vimrc), and [.cows/](.cows/) into `$HOME`.

For skills, point an agent at this repo and ask it to install or update them. The [setup-personal-skills](skills/productivity/setup-personal-skills/) skill installs globally for the running agent. It copies these skills into the agent's user-level skills directory, and installs [mattpocock/skills](https://github.com/mattpocock/skills) and [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) with their own install steps. Run `/setup-matt-pocock-skills` once in each repo where you use his engineering skills.

## Personal wiki

Use one private `~/wiki` outside all checkouts. The [llm-wiki skill](skills/productivity/llm-wiki/) sets it up. Only the [instruction template](instructions/wiki.instructions.md) belongs in dotfiles, not the vault, project inventory or backups.

For each client in use, copy the template to the user location below. If a file exists, merge just the "Personal wiki" section, preserving existing instructions and front matter. Keep `applyTo: "**"` for VS Code. Restart the chat after installation.

- Copilot CLI: `~/.copilot/copilot-instructions.md`
- VS Code on Linux: `~/.config/Code/User/prompts/wiki.instructions.md` (use `Code - Insiders` for Insiders)
- Claude Code: `~/.claude/CLAUDE.md`
- Codex: `~/.codex/AGENTS.md` (check for a higher-priority `AGENTS.override.md`)

## Skills

Skills are grouped in bucket folders, following [mattpocock/skills](https://github.com/mattpocock/skills). `skills/personal/` is gitignored for skills that stay on my machines.

### Engineering

| Skill | Purpose |
| --- | --- |
| [adversarial-review](skills/engineering/adversarial-review/) | Fresh reviewers trace outcomes backward and values forward, test interacting conditions, and compare blind findings with independent feedback at the reviewed commit. |
| [change-walkthrough](skills/engineering/change-walkthrough/) | Explain a PR, branch, or diff as a plain story with the changed code quoted beside each idea. `scripts/check_quotes.py` checks every quote against the head commit and the diff. |
| [check-overengineering](skills/engineering/check-overengineering/) | Keep a change to the smallest complete diff, or flag overbuilt parts of a plan or diff. |
| [codemap](skills/engineering/codemap/) | Map how some code works for one question: numbered traces of file:line nodes with verbatim code lines, a Mermaid map, and trace guides. `scripts/check_codemap.py` checks every snippet against the source. |
| [cpp-style](skills/engineering/cpp-style/) | My C++ naming, constant, and header-doc conventions. |
| [deepwiki](skills/engineering/deepwiki/) | DeepWiki-style code pages in an LLM wiki: plan, generate, and update cited architecture pages per repo. `scripts/deepwiki.py` finds stale pages and checks citations. |
| [docker-tooling](skills/engineering/docker-tooling/) | Prefer Docker over host installs where possible, to keep the host clean. |
| [pr-workflow](skills/engineering/pr-workflow/) | Pre-commit checks, PR description format, and stacked PRs. |
| [requirement-map](skills/engineering/requirement-map/) | Map every added and removed line of a diff to a requirement and reconcile totals against `git diff --numstat`. |
| [test-suite-auditor](skills/engineering/test-suite-auditor/) | Find weak assertions, missing coverage, and flaky tests. |
| [user-run-commands](skills/engineering/user-run-commands/) | Give the user one paste-and-run command block that writes a report to `/tmp`, then read it back. |
| [verification-status](skills/engineering/verification-status/) | Table each claim made, whether it is verified, and the evidence. |

### Productivity

| Skill | Purpose |
| --- | --- |
| [humanizer](skills/productivity/humanizer/) | Write or rewrite prose without the signs of AI writing from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). |
| [llm-wiki](skills/productivity/llm-wiki/) | Set up a project wiki with a Kanban ticket board. |
| [setup-personal-skills](skills/productivity/setup-personal-skills/) | Install or update all of the above plus the external skill sets. |

### Deprecated

Benched skills. Setup doesn't install them.

| Skill | Purpose |
| --- | --- |
| [deslop](skills/deprecated/deslop/) | Draft, rewrite, or audit prose in a plain, human style. `scripts/find_tells.py` lists likely AI-writing tells for review. |
