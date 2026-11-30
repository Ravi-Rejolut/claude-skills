# Structure lens

These are the thermo-nuclear code-quality standards (adapted from Cursor's `thermo-nuclear-code-quality-review` skill, MIT). Apply them after the correctness pass. Every proposal names the behaviour it preserves. Never propose a simplification that keeps a bug the correctness pass found.

## Baseline

Audit the change for structure. Look for a "code judo" move: a reorganisation that keeps behaviour and makes the change much simpler, smaller, and more direct. Prefer deleting complexity over moving it. Measure twice, cut once.

## Standards

0. **Be ambitious.** Look for a reframing that makes whole branches, helpers, modes, or layers disappear. Do not stop at "a bit cleaner".
1. **1,000-line limit.** A PR that pushes a file from under 1,000 lines to over 1,000 needs a strong reason. Ask for decomposition first.
2. **No spaghetti growth.** New ad-hoc conditionals, one-off branches, and special cases in unrelated flows are design problems. Move the logic into its own helper, table, state machine, or module.
3. **Clean the design, not just the code.** Do not rubber-stamp working code that leaves the codebase messier.
4. **Direct over magical.** Flag brittle, hidden, or generic mechanisms that conceal a simple data shape. Flag thin wrappers and pass-through helpers.
5. **Types and boundaries.** Question optionality, `unknown`, `any`, and casts where a clear type would do. Prefer typed models and shared contracts. A silent fallback that hides an unclear invariant should become an explicit boundary.
6. **Canonical layer.** Reuse existing helpers. Keep feature logic out of shared paths, and put logic in the module that owns the concept.
7. **Orchestration.** Flag independent work done in sequence for no reason, and updates that can leave state half-applied.

## Questions for each meaningful change

- Is there a code-judo move that removes concepts, not just lines?
- Did the change add branching where a model, table, or helper should exist?
- Did a cohesive module become more coupled, more stateful, or harder to scan?
- Is the logic in the right file and layer?
- Do repeated conditionals point at a missing model? A table keyed by the union (`satisfies Record<Union, …>` in TypeScript, an exhaustive `match` elsewhere) makes a new case fail to compile until it is handled. That turns correctness section 2 into a type error.
- Is each abstraction earning its keep?

## Blockers

These block approval until they are fixed. Every structure finding blocks approval, and so does every rule in [DESIGN-RULES.md](DESIGN-RULES.md). Neither the author nor the reviewer can justify one away (SKILL.md, "Every finding gets fixed").

- A plausible code-judo move would delete a lot of incidental complexity.
- A file crosses 1,000 lines, or a component file grows by about 100 lines with a cohesive sub-unit left inside it (DESIGN-RULES D22).
- Ad-hoc branching tangles an existing flow.
- Feature checks are scattered across shared code.
- An unnecessary wrapper, abstraction, or cast-heavy contract.
- A duplicated helper, or logic in the wrong layer when a clear home exists.

## Tone

Direct and serious, never rude. Fewer high-conviction comments beat many cosmetic ones. Example phrasing:

- `this pushes the file past 1k lines. can we decompose this first?`
- `this adds another special case to a busy flow. can it live behind its own helper?`
- `i think there's a code-judo move here: <move>. it keeps <behaviour>, including <edge case>.`
- `this moves complexity around without deleting it. can the model itself get simpler?`

YAGNI shapes the fix: make the smallest change that removes the problem, and never stack a new abstraction on top of the old code. YAGNI never makes a finding optional.
