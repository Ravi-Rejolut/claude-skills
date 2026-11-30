# claude-skills

A collection of agent skills: reusable, packaged instructions that an AI coding agent loads for a particular kind of task. Each skill is a folder with a `SKILL.md` (frontmatter plus instructions) and the reference files it needs. They work in [Claude Code](https://claude.com/claude-code) and in [Cursor](https://cursor.com/docs/skills), and in any other agent that reads the `SKILL.md` format.

## Skills

| Skill | Description |
|---|---|
| [`r-pr-review`](skills/r-pr-review/) | Full PR review: behaviour bugs first (blast radius past the diff, every case of every branch, a failing repro for each suspected bug), then a strict structure pass and a set of design rules. Works on a GitHub PR or on local uncommitted changes. |
| [`review-nest-refactor`](skills/review-nest-refactor/) | Reviews a PR or branch that ports a Node/Express-style service to NestJS, checking both behaviour preservation and idiomatic Nest architecture. |

## Install

Skills are plain folders, with no build step. Pick one of the options below. Replace `r-pr-review` with any skill name from the table.

### Option 1: `npx skills` (Claude Code, Cursor and other agents)

The [`skills` CLI](https://github.com/vercel-labs/skills) copies a skill into the right folder for each agent you choose:

```bash
# for you, in every project (-g = global, user-level)
npx skills add Ravi-Rejolut/claude-skills --skill r-pr-review -g -a claude-code -a cursor

# for one project only: run inside the project, then commit the folder it creates
npx skills add Ravi-Rejolut/claude-skills --skill r-pr-review -a claude-code -a cursor
```

Leave out `--skill` to pick from a list, or `-a` to choose agents interactively.

### Option 2: copy the folder by hand

```bash
git clone https://github.com/Ravi-Rejolut/claude-skills.git
```

Then copy the skill folder to where your agent looks:

| Agent | For you (all projects) | For one project (commit it, teammates get it on clone) |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `<project>/.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `<project>/.cursor/skills/` |

```bash
# Claude Code, user-level
mkdir -p ~/.claude/skills && cp -r claude-skills/skills/r-pr-review ~/.claude/skills/

# Cursor, project-level
mkdir -p .cursor/skills && cp -r claude-skills/skills/r-pr-review .cursor/skills/
```

Cursor also loads skills from `~/.claude/skills/` and `<project>/.claude/skills/`, so one copy in a Claude folder serves both tools.

To update later, `git pull` in your clone and copy the folder again, or rerun the `npx skills add` command.

### Use it

- **Claude Code**: type `/r-pr-review 123` (a PR number, URL or branch), `/r-pr-review` with no argument to review your local uncommitted changes, or just ask "do a full review of PR 123". Restart Claude Code if the skill doesn't show up in `/` completion.
- **Cursor**: in Agent chat, type `/r-pr-review` or ask for "an r review of PR 123". Cursor picks the skill from its description when the request matches.

`r-pr-review` expects `git` and the [GitHub CLI](https://cli.github.com/) (`gh auth login`) for PR mode, and `rg` (ripgrep) for its search recipes. It only posts to GitHub after you confirm.

## How `r-pr-review` was built

`r-pr-review` is a merge of two earlier review skills, plus the checks that both of them missed on real PRs.

### From `j-pr-review`

`j-pr-review` is an internal team skill for certainty-scored PR review. `r-pr-review` takes from it:

- The finding format: stable IDs (`[I#]` issue, `[C#]` code quality, `[N#]` nit, `[Q#]` question), `file:line`, and a 0-100% certainty with the 34% and 67% bands.
- The step skeleton: gather, context (goal in one sentence, mermaid diagram for async flows), analyse, tests, lint, rate, post.
- [`GATHER.md`](skills/r-pr-review/GATHER.md): the exact `git` and `gh` commands for the diff, commit history, inline threads and review bodies, and local mode.
- The rating block (scores from 1 to 10 with one-sentence reasons) and the approve or request-changes verdict.
- The posting rules: confirm before posting, flag unresolved third-party comments, and add the collapsed "🤖 Prompt for AI agents" block.

### From `thermo-nuclear-code-quality-review`

[`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/tree/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review) is Cursor's strict maintainability review, from the MIT-licensed [cursor-team-kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit) (© 2026 Cursor). It also ships in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan and its Claude Code port [pstack-claude](https://github.com/michael-denyer/pstack-claude) by Michael Denyer. `r-pr-review` takes from it:

- [`STRUCTURE.md`](skills/r-pr-review/STRUCTURE.md): the "code judo" baseline, the eight standards (be ambitious, the 1,000-line limit, no spaghetti growth, direct over magical, types and boundaries, canonical layer, orchestration), the review questions, the blockers and the tone.
- The layered report for large diffs: a `summary.md` of about 200 lines plus one detail file per subsystem.

### Added in `r-pr-review`

Both parents are good at structure and weak at proving behaviour. Each item below was added after a real review missed a bug or a structure problem:

- **Correctness before structure.** Structure findings never stand in for correctness work, and no simplification may keep a known bug.
- **The ticket is the spec**: drift from the ticket is an `[I#]`, and every claim in the PR description and commits gets tested.
- **Contract inventory and blast radius**: list every widened type, new runtime value and reused flow, then grep for readers across the whole repo, not only the diff.
- **[`CORRECTNESS.md`](skills/r-pr-review/CORRECTNESS.md)**: 15 checks (every case of every branch, state lifetime, races, one figure on every surface, upstream contracts, money and units, unknown values that turn into zero, errors that stop reaching the error reporter), each with the anonymised miss that produced it.
- **Proof for each suspected bug**: a failing test or script against the real code. A finding without one stays at 66% or below.
- **Re-review**: rerun every earlier repro on the new head, and check that a fix replaced code rather than stacking a layer on it.
- **[`DESIGN-RULES.md`](skills/r-pr-review/DESIGN-RULES.md)**: 22 rules taken from a senior reviewer's structure reviews (one union per concept, one source of truth, feature-free shared code, registries over parallel tables, and more), with grep recipes.
- **Every finding gets fixed**: no finding is "optional", fixes go at the root, no comments that justify a fix, and existing tests get extended before new ones are added.

## Adding a skill

Each skill lives under `skills/<name>/`, with a `SKILL.md` (frontmatter `name` and `description`, then instructions) and any reference files it links to. Keep skills free of project-specific names, paths and secrets: this repo is public. See the existing skills for the expected shape.
