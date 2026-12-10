# codemap/

## Responsibility

- Provide a command-style skill package that standardizes repository mapping
  workflows for unfamiliar codebases.
- Define the task contract used by the agent via `SKILL.md` and the human-facing
  operating notes via `README.md`.
- Generate and evolve change-aware codemap state artifacts (`.slim/codemap.json`)
  and the per-folder `codemap.md` placeholders.

## Design

- Contract layer: `SKILL.md` (prompt contract) + `README.md` (operator notes).
- Execution layer: `scripts/codemap.mjs` exports the deterministic helpers:
  - `parseArgs(argv)`
  - `cmdInit`, `cmdChanges`, `cmdUpdate`
  - `selectFiles`, `computeFileHash`, `computeFolderHash`, `createEmptyCodemap`
  - `loadState`, `saveState`, `migrateLegacyState`
- Persistence model: JSON state at `.slim/codemap.json` with `metadata`,
  `file_hashes`, and `folder_hashes`.
- Testing layer: `scripts/codemap.test.ts` covers pattern matching, hash
  determinism, and migration behaviour.
- The script opens no network connections and mutates only filesystem-local
  state plus the codemap templates it scaffolds.

## Flow

- Entry point `main(argv)` parses the command and arguments
  (`init|changes|update`, `--root`, `--include`, `--exclude`, `--exception`) and
  dispatches through explicit branches.
- `cmdInit()` computes the include/exclude candidate sets with `selectFiles()`
  and writes:
  1) `.slim/codemap.json` via `saveState()`
  2) one `codemap.md` per discovered folder via `createEmptyCodemap()`.
- `cmdChanges()` reloads state (`loadState()` plus `migrateLegacyState()`),
  recomputes the current hashes, emits added/removed/modified diffs and the
  affected folder list, and exits non-zero when state is absent.
- `cmdUpdate()` recomputes the full state from the existing metadata and
  persists it, which is what a run does after the per-folder maps are written.
- `SKILL.md` drives the sequence explicitly: step 1 checks `.slim/codemap.json`
  or the legacy `.slim/cartography.json`, then steps 2 and 3 choose between the
  init and incremental paths.

## Integration

- Installed as a symlink: `~/.agents/skills/codemap` points at this directory,
  which is how freebuff discovers it.
- The agent runs `node ~/.agents/skills/codemap/scripts/codemap.mjs`; the script
  requires only Node.js and works from any checkout passed to `--root`.
- No plugin, hook, or permission layer is involved — the skill is prompt text
  plus one standalone script.
- Writes stay inside the target checkout (`.slim/` and `codemap.md` files), so
  the skill is safe to run read-mostly on a repository the user owns.
