# my-skills

> **These are Fabio Akita's personal skills** — custom-tailored to his
> machines, subscriptions, and workflow. They are published for reference and
> inspiration. Treat them as examples of what a skill can look like, then ask
> your own LLM to write skills for your exact needs. Avoid reusing other
> people's skills verbatim: they carry someone else's assumptions, paths, and
> credentials layout.

Single master repository for my agent skills. The only harness on this machine
is **freebuff**, and it loads skills from `~/.agents/skills` — a real directory
whose entries are symlinks into this repo, so one edit here reaches every skill
freebuff sees.

## Layout

Flat: one directory per skill, each with a `SKILL.md`.

## Where freebuff reads things

| What | Path | Notes |
| --- | --- | --- |
| Skills | `~/.agents/skills` | real dir; one symlink per skill pointing into the repo |
| Global agent rules | `~/.agents.md` | regular file, not managed here |
| MCP servers | `~/.agents/mcp.json` | currently `ai-memory` |
| freebuff config and history | `~/.config/manicode/` | `settings.json`, credentials, `projects/NAME/chats` |
| Repo checkout | `~/Documentos/my-skills` | this repo |

freebuff reloads skills at session start: open a new session after adding,
renaming, or removing one.

Per-skill symlinks rather than one whole-directory symlink: `~/.agents/skills`
also holds skills that must **not** live here (see below), and per-skill links
let those sit alongside untouched.

## Skills not linked

- **`agent-browser`** — deliberately **not** linked, so it does not clutter the
  skill list freebuff offers. Its `SKILL.md` sets `hidden: true` and carries a
  Claude-style `allowed-tools` key that freebuff ignores. Link it manually when
  the browser workflow is needed:
  `ln -s ~/Documentos/my-skills/agent-browser ~/.agents/skills/agent-browser`

## Other harnesses

Earlier revisions of this repo linked into Claude Code, Codex, opencode, Kimi
and a `~/skills` alias. None of those directories exist on this machine, so
everything here targets `~/.agents/skills` only. Add a row back only when that
harness is actually installed again.

## Deliberately NOT in this repo

- **`omarchy`, `diagnose-crash`** — package-owned, symlinked from
  `/usr/share/omarchy/default/agents/skills/`. Replaced on package update.
- **`assess-team`, `assess-partners`** — their own git repos, hosted on a
  private remote. **This repo is public**; assessment methodology, templates
  and reports must not be published here. The seven `assess-*` skills are
  nested inside `assess-team/skills/`.
- **`.system`** — Codex-internal.

## External components (inventory + update procedure)

Third-party skills installed around this repo. None of them auto-update;
re-check occasionally.

| Component | Source | Where it lives | Update procedure |
| --- | --- | --- | --- |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | vendored in this repo (`humanizer/`), symlinked into `~/.agents/skills` | re-pull upstream, strip `.git`, run `python3 humanizer/scripts/validate-package.py` |
| simplify | adapted from Addy Osmani's [agent-skills](https://github.com/addyosmani/agent-skills) | this repo (`simplify/`) | one-time adaptation; diff upstream manually when it drifts |
| codemap | oh-my-opencode-slim heritage | this repo (`codemap/`) | local fork — no upstream sync |
| agent-browser | npm `agent-browser` (mise node global) | CLI global + `SKILL.md` vendored here (`agent-browser/`); not linked into `~/.agents/skills` | `npm i -g agent-browser@latest`, then copy the package's `skills/agent-browser/SKILL.md` over `agent-browser/SKILL.md` |

Last checked 2026-12-10 — humanizer 3.0.0, freebuff 0.2.38, ai-memory 3.7.1
(`ai-memory` MCP server already registered in `~/.agents/mcp.json`).

## Notes & Assessments

- [Assessment of `obra/superpowers` (`v7.0.2`)](docs/superpowers-assessment.md) — what was adopted into `my-skills`, what was skipped, and why.

## Rules

`.gitignore` blocks `.venv/`, `__pycache__/`, binaries (`*.pdf`, images,
archives), and credential-shaped files (`.env`, `*.key`, `*token*`,
`*secret*`). Assessment PDFs and anything resembling a key or token must never
be committed here — the repo is public.

`humanizer` is vendored from <https://github.com/blader/humanizer> with its
`.git` stripped. Re-pull upstream manually if it needs updating.

## Adding a skill

```sh
mkdir -p ~/Documentos/my-skills/NOME        # add SKILL.md inside
ln -s ~/Documentos/my-skills/NOME ~/.agents/skills/NOME
```

Then open a new freebuff session so the skill is discovered. Do not link into
`~/.claude/skills`, `~/.codex/skills`, or `~/.config/opencode/skills` on this
machine: those directories do not exist.

## Health check

```sh
# every entry in the skills root must resolve
for p in ~/.agents/skills/*; do [ -e "$p" ] || printf 'broken: %s\n' "$p"; done

# which repo skills are visible to freebuff
for d in ~/Documentos/my-skills/*/SKILL.md; do
  n=$(basename "$(dirname "$d")")
  [ -e "$HOME/.agents/skills/$n" ] || printf 'not linked: %s\n' "$n"
done
```
