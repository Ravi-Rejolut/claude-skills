# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills — reusable, packaged
instructions Claude Code loads for a particular kind of task.

## Skills

| Skill | Description |
|---|---|
| [`review-nest-refactor`](skills/review-nest-refactor/) | Reviews a PR/branch that ports a Node/Express-style service to NestJS, checking both behavior preservation and idiomatic Nest architecture. |

## Install

Skills are just folders — no build step. To install one, copy it into your personal skills
directory:

```bash
git clone https://github.com/Ravi-Rejolut/claude-skills.git
cp -r claude-skills/skills/review-nest-refactor ~/.claude/skills/
```

Or copy a single skill directly without cloning the whole repo:

```bash
curl -L https://github.com/Ravi-Rejolut/claude-skills/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=3 -C ~/.claude/skills/review-nest-refactor \
    claude-skills-main/skills/review-nest-refactor
```

Once installed, invoke it in Claude Code with `/review-nest-refactor` (or let it trigger
automatically when the task matches its description).

To share a skill with your whole team on a specific project instead of just yourself, copy
it into that project's `.claude/skills/` directory and commit it — then it's available to
anyone who clones the project, no separate install step needed.

## Adding a skill

Each skill lives under `skills/<name>/` with a `SKILL.md` (frontmatter + instructions) and
any supporting reference files it needs. See existing skills for the expected shape.
