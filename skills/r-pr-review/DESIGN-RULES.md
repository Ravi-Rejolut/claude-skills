# Design rules

These rules come from the structure reviews of a senior reviewer who reads the shape of the code, not its bugs. Each started as a comment on one real PR and now applies to all code in the repo, not only to the file where it was found. The examples come from a TypeScript and React frontend; the rules hold in any stack.

Apply every rule to the **whole diff against the base**, in every round. A rule hit is a `[C#]` at 67% or more and must be fixed before approval. If the only fix would break the ticket, raise a `[Q#]` for the user. Fix by replacing the code, never by stacking on it, and add no comment to defend the old shape (SKILL.md, "Every finding gets fixed"). Don't justify a hit for the author ("fine for a session", "justified", "not asking for a reducer"). Earlier review rounds did exactly that for D4, D5 and D12, and the structure reviewer raised all three afterwards.

## How a structure-first reviewer works

- **Reads the whole PR from scratch.** Not the delta since the last round. Bots have already done the bug hunting, so the time goes on structure.
- **Counts.** "Encoded four times", "a 10-branch chain", "~20 parallel tables", "copy-pasted at 9 call sites", "grew from 513 to 663 lines". Names every type or table and gives `file:line` for each consumer, so the spread is visible.
- **Writes the target shape as code.** A union sketch, a registry record type, or a function signature. Then lists what it deletes.
- **Offers two options.** A minimum fix and a code-judo fix one level up.
- **Asks where the truth lives.** Flags two owners for one fact: config read raw and parsed, one id doubling as another, a schema imported twice.
- **Checks layers.** Flags feature code in shared modules, one page importing from another page, and service contracts that know about the UI cache.
- **Finds code that never runs in production.** "Every caller passes `undefined`, so that parameter is dead."
- **Reaches for the library first.** Built-in mutation scoping, batched queries, and types the package already exports.
- **Looks for hidden coupling.** Module state that one call fills as a side effect of another, and what two concurrent first calls do.
- **Cites the repo's convention docs by name** (`AGENTS.md`, `docs/LAYERS.md`, "parse, don't validate"). Read them in step 2; they apply here.

## Rules

Each rule gives the case that produced it, how to find it in a diff, and the fix shape.

### State models

**D1. One concept, one union, derived once.** Derive a concept's state once from the raw inputs, as one discriminated union that carries its data. Cards, views and hooks each `switch` on it. Don't stack layers that re-encode it.
- Case: one piece of account state was encoded four times: a 4-kind status, then a 3-kind selection, then a 6-string read state, then an 8-kind view. One layer merged two causes, and the next split them apart again by check order. The target was a single union such as `unconfigured | misconfigured{cause} | reading | readFailed{what, stale?} | unavailable | invalid | notOnboarded | ready{data}`.
- Check: for each concept the diff touches, list every type, string union and boolean that describes it. Two or more is a finding. A fix that adds a new view function on top of the old layers makes the count worse.

**D2. Name every combination consumers repeat.** When two files write `read === 'a' || read === 'b'`, the union is missing a member or a named predicate. Put the predicate next to the type, or fold the case into D1's union.
- Check: `rg "=== '\w+' \|\| \w+ === '" <diff files>`, then group the hits by variable.

**D3. An order-dependent if-chain is not a model.** A chain of five or more early returns, where moving one line changes the result, hides a union or a table.

**D4. Pure decision, thin runner.** An async flow that reads, sends, writes progress and recovers gets a pure function, `(prior, status, outcome) → next step | error`, plus a short runner that does the I/O. The tests go on the pure function.
- Smells: a `let` that callbacks reassign, `let x = null as T | null`, a `finally` that writes to a cache, and repeated `.catch(() => { throw … })` rewrites.

**D5. No new in-flight machinery when state already shows "busy".** Before adding a module `WeakMap`, `Map` or `Set` guard, check whether the cache entry or mutation already records the run. Prefer the data library's mutation state or scoping, or a check against the existing entry. Don't use a disabled query whose fetcher returns a constant as a store.

### Sources of truth and layers

**D6. Parse config once, pass the parsed value.** Read env keys in one module and pass the typed result inward. A comment that lists the remaining raw reads is a finding, not a fix. ("Parse, don't validate.")

**D7. One owner module for each external artifact.** Import a schema, IDL, generated client or SDK instance in one module, and have everything else import from that module.

**D8. Shared modules stay feature-free.** Feature-specific units, scales and package imports stay out of shared code. Convert to plain values in the feature layer.

**D9. Pages don't import from other pages.** Copy and constants shared across pages go to a shared feature module, and shared components go to the components folder. Use one component whose text depends on a `reason`, not two copies of the markup.

**D10. Service contracts carry domain data, not framework plumbing.** A service interface takes values or promises of domain data, not a callback whose purpose is to read through the UI cache. If the mock ignores a parameter, that is the smell.

**D11. No module state filled as a side effect of another call.** Memoising a value as its own promise is fine (`let p: Promise<T> | null`). Filling a module variable inside an unrelated fetch is not: it couples two calls invisibly, and two concurrent first calls both do the work.

**D12. Use the package's types and decoders.** Don't use a generic `decode<T>` that casts to hand-written wire shapes. Use the types the package exports, or ask its owners to export them.

### Types and fields

**D13. Use required fields with `| null`, not optional fields plus flags.** Don't use `x?: T` with conditional spreads (`...(c ? { x } : {})`). Don't add a boolean that repeats a null (`valueUnknown` next to `value: null`), or a `?: boolean` read as three states with `=== false`. Make the field required, or use an explicit union (`'listed' | 'unlisted' | 'unknown'`).

**D14. Define a fact directly, not through a proxy.** `buckets.length > 0` standing for "something is held" stays true only while another function keeps creating buckets under that same condition. Write the condition itself.

**D15. No string sentinel in a nullable type, and no paths that can't run.** `object | null | 'notComputed'` forces checks like `x && x !== 'notComputed'`. Use `{ kind: 'read' | 'failed' | 'notComputed' }`. When every caller passes the same value, the other branches are dead. Stop before them, or tie them to the ticket that turns them on.

**D16. Sibling functions share one signature shape.** Builders in one family either all take the config and derive what they need, or all take the derived values.

**D17. Small helpers over repeated ceremony.** Use one `assertNever(x)` instead of `const never: never = x` in four files. Use a wrapper that tags its error instead of a mutable `step` variable.

### Tables, registries, fan-out

**D18. One registry per entity, with derived maps.** Adding a token, product or strategy must not mean editing N parallel tables. Use one record per id and derive the rest with `Object.fromEntries` (or the language's equivalent).
- Case: adding one new asset touched about 20 tables in three casings, and two drift bugs came straight from that.
- Check: if a new id shows up in three or more tables or switches in the diff, that is a finding.

**D19. Derive instead of switching or copy-pasting.** A switch with identical cases, a map built by hand in several files, or a lookup pasted at many call sites calls for one helper, or for re-keying the map by the id callers already hold.

**D20. Pass the variant as an argument, not at hook time.** A hook that binds a variant when it mounts forces every consumer to mount one copy per variant. Make the variant an argument of the action. Don't add a default variant (`kind ?? 'A'`) that runs another variant's queries.

**D21. Don't cast and then guard to get the type back.** Instead of `Object.keys(X) as T[]` followed by guards, iterate the typed registry. Instead of a growing `||` chain for membership, use an `as const` array and `.includes`, or a type guard over an existing map.

### Size

**D22. Split a cohesive unit out when a file grows.** When a PR grows a component file by about 100 lines or more, or past about 500, move the cohesive sub-unit into its own file. "Same file is fine" is not enough. Two retry paths for one state point back to D1. The 1,000-line limit in STRUCTURE.md is a hard ceiling, not the target.

## Why review loops miss these

One PR passed five automated review rounds before a structure-first reviewer left 18 comments. The causes:

1. **Rounds reviewed deltas, not the PR.** Each round judged its own fixes ("fewer concepts this round"). Nobody counted the encodings of one concept across the whole diff, and two fixes each added a layer.
2. **Reviewers saw six of the points and let them pass.** A mutable `sent` variable ("not a blocker"), a `WeakMap` guard ("justified"), module state filled on the side ("fine"), raw config reads ("or soften the claim"), unreachable sentinel paths ("not reachable today"), and a same-file sub-component ("same file is fine").
3. **Two review-proposed fixes were the anti-patterns themselves** (D14 and D5).
4. **The structure pass had no teeth.** Its only hard blocker was 1,000 lines, its YAGNI default made findings "optional", and the verdict blocked only on likely bugs.
5. **The brief's settled list was too long.** "Do not re-raise" covered decisions about behaviour, and reviewers stretched it to cover type shapes.
6. **Rounds were measured by state sweeps.** Behaviour got harnesses and counts, and structure got one paragraph.

## Grep recipes

Run these over the files changed against the base:

```bash
FILES=$(git diff --name-only origin/<base>...HEAD)
rg -n "const \w+: never = " $FILES                          # D17
rg -n "=== '\w+' \|\| \w+ === '" $FILES                      # D2
rg -n "^(let|const) \w+ = new (Weak)?(Map|Set)|^let " $FILES # D5, D11
rg -n "process\.env\.|import\.meta\.env\." $FILES            # D6
rg -n "\| null \| '|\?: boolean" $FILES                       # D13, D15
rg -n "as \w+\[\]|decode<" $FILES                            # D12, D21
git diff --stat origin/<base>...HEAD | sort -k3 -n           # D22
```

For D9, grep for imports that cross from one page or route folder into another, using the repo's own folder layout.
