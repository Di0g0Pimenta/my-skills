# simplify/

## Responsibility

- Provide a behaviour-preserving refactoring skill contract that constrains
  code cleanup to clarity-focused, low-risk changes.
- Define explicit quality gates — understand before editing, behaviour parity,
  incremental simplification, rollback-friendly diffs — for any simplification
  task.
- Ship metadata only: no runtime state machine, no scripts, no local state.

## Design

- Contract layer: `SKILL.md` is the prompt specification, organised in explicit
  phases:
  - pre-change understanding
  - simplification candidate selection
  - incremental transformation and verification
  - final review checklist.
- Documentation layer: `README.md` records intent, source provenance, and how
  the skill is installed on this machine.
- The policy model is declarative — `description`, allowed usage, checklist —
  and is consumed by whichever agent reads the skill. There are no helper
  scripts or code dependencies to install.

## Flow

- Discovery: `~/.agents/skills/simplify` is a symlink to this directory, so
  freebuff finds `SKILL.md` at session start and loads its description.
- Execution: the agent reads the full `SKILL.md` when the task matches, then
  follows the phases in order. Nothing is enforced by code, so the gates are
  only as strong as the agent following them.
- The workflow is read-only until understanding is established: it requires
  inspecting callers, edge cases, and tests before mutating anything, then
  applies local, scoped refactors with validation after each step.
- Consumers are ordinary coding sessions; there is no reviewer or orchestrator
  process wired in.

## Integration

- Installed as a per-skill symlink from `~/.agents/skills`, alongside the rest
  of this repository.
- Adapted from Addy Osmani's `code-simplification` skill; upstream differences
  are reviewed manually, since there is no automated sync.
- Operationally paired with `post-refactor` (checks the changed surface after
  the fact) and `verification-planning` (defines the evidence before the edit).
