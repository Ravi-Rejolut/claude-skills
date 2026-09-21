# Behavior Preservation: Methodology

A framework port has no fixed list of "things that must not change" — that
list is different for every service, and it's usually not written down in
one place. This file is the *method* for finding it, not the list itself.
Never hardcode a project's specific invariants into this skill; rediscover
them per review, because they drift and because this skill is meant to work
on any service being ported to NestJS, not just the one it was last used on.

Sibling of [SKILL.md](SKILL.md) — read from there when running the Step 3
Correctness / Regression Check. Resolve this path against the skill's own
directory, not the repo being reviewed.

## 1. Find where this repo already documents its invariants

Before reading the diff, spend a few minutes looking for the project's own
record of behavior that must not silently change. Check, in rough order of
likelihood:

- A root or package-level `CLAUDE.md`, `AGENTS.md`, or `README.md` —
  architecture summaries and "non-obvious operational rules" sections often
  exist precisely because something broke before.
- Files literally named for the concept: `INVARIANTS.md`, `CONTRACTS.md`,
  `ADR-*.md`, `docs/decisions/`, `RUNBOOK.md`.
- Comments in the pre-refactor code itself that reference an incident, a
  postmortem, a date, or a "don't change this without reading X" warning —
  these are usually the highest-signal invariants in the whole codebase,
  because someone was burned by exactly this kind of change before.
- Existing tests for the code being ported — a test asserting a specific
  ordering, error code, or edge case is a de facto invariant even if it's
  never written down in prose. A refactor that still passes the diff's own
  new tests but would fail the *old* tests (if run against the new code) is
  a regression the diff's author may not have noticed.
- Config/env files and their loaders — a fallback value or "if missing, do
  X" branch is an invariant about failure behavior, not just a default.

If none of this exists for the service in scope, say so explicitly rather
than inventing invariants — and treat that absence itself as worth a note in
Migration Gaps (a port is a good time to *write down* the invariants a
service has been relying on informally).

## 2. Generic categories of silent drift in a framework port

Regardless of what a specific service does, these are the shapes of
behavior most likely to shift when hand-rolled code is rehomed into a
framework's structure — check each one against what you found in step 1,
and against the diff, even when no doc calls it out by name:

- **Auth/authz boundary.** Does the new guard/middleware enforce exactly the
  same permission checks as the old inline logic — same allow set, same
  deny set, no accidental widening? A permission check re-expressed as a
  declarative guard is the single most common place a subtle broadening
  slips in, because it's easy to write a guard that's *simpler* than the
  logic it replaced by dropping a case.
- **Ordering and atomicity.** If the old code guaranteed "write X before
  acknowledging the caller" or "step A completes before step B starts," does
  the new code (especially if it now goes through an interceptor, an
  event emitter, or `async`/`await` restructuring) still guarantee that, or
  did it become effectively concurrent/reordered?
- **Idempotency and retries.** If a framework's retry/interceptor/queue
  machinery was added where there was none before, can the same operation
  now be double-applied where it previously couldn't be?
- **Fallback vs. fail-fast.** Did a silent default (missing config → assume
  X) get preserved, removed, or newly introduced? A new fail-fast validation
  is usually an improvement; a new silent default where there wasn't one
  before is usually a regression — check which direction the change went,
  don't assume "config got cleaner" always means safer.
- **Scheduled/recurring work.** If a `setInterval`/cron/worker became a
  framework-managed scheduled task, does the cadence, jitter, and
  overlap-prevention (can two runs of the same job overlap now when they
  couldn't before?) match the original?
- **Response/contract shape for existing consumers.** Anything else in the
  repo (another service, a frontend, a script, a dashboard) that parses this
  service's output — does it still get the same shape? A cleaner DTO-driven
  response is only safe if every consumer was updated in the same change, or
  the shape genuinely didn't change.
- **Error handling parity.** Does an error that used to surface (get logged,
  alert, return a specific status code) still surface the same way once it's
  flowing through a global exception filter, or does the filter's generic
  handling swallow detail the caller relied on?

## 3. Weigh confirmed drift correctly

A behavior change found this way is a **Finding**, not a Migration Gap —
gaps are about incomplete adoption of Nest's patterns; drift is about the
service doing something different now. Severity follows the shared scale in
[SKILL.md](SKILL.md): default to Critical/High for anything touching auth
boundaries, money/state correctness, or data loss, even if the new code is
otherwise a clean, idiomatic Nest port — architectural quality never offsets
a correctness regression.
