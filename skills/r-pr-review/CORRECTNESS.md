# Correctness checklist

Apply each section to every changed file with logic and every reader found in step 4. Each section ends with real misses that earlier review rounds did not catch, lightly anonymised. Use them to calibrate what a real finding looks like.

## 1. Every case of every branch

For each new or changed check on a union, an optional, or a status, write out every case, including `unknown`, `loading`, `error`, `missing`, `null`, and "read but absent". Say what happens in each. A check against one literal (`=== 'flat'`, `!== 'live'`) silently decides every other case.

- A validation rule ran only for `holding.kind === 'flat'`. It skipped `unknown`, so a failed read let the order through.
- `states.get(id)` returning `undefined` meant both "source not read yet" and "source read, item not listed". Only the first should keep the old state.
- A same-session fix read `!failedAttempt` as "this user revoked the grant themselves". Only a failure at one specific stage had sent a revoke; failures at three other stages had not, so a later revoke from elsewhere showed no banner. The fix was tested only for the case its author had in mind.

## 2. Readers of a widened value

When a type gains a member, or code starts producing a value the type already allowed, every reader must handle it. The typecheck misses readers that compare against one literal.

- The PR started producing `state: 'close-only'`. A valuation module outside the diff checked `state !== 'live'`, so one close-only item made the whole account show "Price unavailable".

## 3. Same rule, every parser

When the diff adds a rule for reading a wire value (an unknown state becomes `halted`), find every other place that parses the same field and apply the same rule.

- The list endpoint mapped an unknown state to `halted`, but the 409 error body's copy of the same field dropped it to a plain rejection, so the list was never re-read.

## 4. State that something else clears, and how long it lives

For every value the diff stores in UI state, a query cache, a ref, or local storage, list every effect, callback, refetch, and cache write that can clear or overwrite it. Check the order across renders.

- A new `renewFailure` came from a failed attempt, but an existing effect cleared failed attempts whenever access was `ready`, and a renew always leaves it `ready`. The failure never showed. The fix was tested only as a pure function.

Then check its lifetime. Component state ends when the component unmounts, and navigating away unmounts it. When the async work that state guards or tracks can outlive the component, the state must live where the work lives: a module store, the query cache, or the mutation cache. Test this by unmounting mid-run and mounting again on the same client.

- An "in flight" guard and its running attempt lived in a component hook. Leaving the page mid-action and coming back showed `ready`, and a second click ran the action twice and prompted the wallet twice. The review checked concurrency only inside one mounted page.
- "Seen usable this session" was component state, so a revoke made while the user was on another page read as "never enabled".
- After the store fix, a confirm dialog's `open` state was still per mount. Coming back mid-action showed the dialog closed, so a later failure showed nowhere.

## 5. Reused flows under a new precondition

When the diff reuses an existing function for a new situation, re-read that function's success condition and waits under the new starting state.

- Renew reused the enable flow, which waited "until the grant is usable". During a renew the old grant is already usable, so the first lagging read ended the wait and the UI kept the old grant.

## 6. Async, lag, and races

For each await, poll, or refetch: what does the UI show between the request and the re-read? Can the user act on stale state in that window? What if the read lags, the request is retried, or the component unmounts?

- After a 409 refusal, the re-read was fire-and-forget, so the form briefly offered the refused action again.

When the diff adds an action, list the other flows that can already be in flight for the same account when it starts. Then check what the new action reads only once. A gate that blocks new requests says nothing about one already sent.

- Disable read the open orders once, then revoked access. The UI still offered Disable while an order was being placed, so an order landing after the read rested under the revoked key, and nothing could cancel it. The review raised it as a question, then dismissed it because "the gate blocks submit in this tab", which only stops new orders.

## 7. One figure, every surface

When the PR shows a value in two places, compute both for the same input. Different functions for the same figure drift.

- The form showed $0 margin for a reducing order. The open-orders table showed full margin for the same order because it was sent without the reduce-only flag.

## 8. Upstream contracts

For each value read from or sent to another service, check the producer's code at `origin/<branch>` (GATHER.md, Other repos): the exact enum values, error shapes and status codes, and what the server enforces that the client assumes. Name the commit you read. If you cannot read it, raise a `[Q#]`.

- The server's margin check charged full margin on every fill, reducing or not, while the UI showed $0 for reduce-only.

## 9. Money, units, and precision

- Signed or sent amounts use integer or big-number types (`bigint`, `BN`, `Decimal`), never float. Rounding direction matches the contract (margin rounds up).
- Fixed-point scales stay in their scale. Conversions happen once, at the boundary.
- An unknown value shows as `—` with a reason, never `0`.

## 10. Failure paths

- Every rejected promise or raised error reaches a user-visible state. Nothing spins forever.
- A retry cannot create a duplicate order, receipt, payment, or signature request.
- Sent-but-unconfirmed is shown as unknown, not as failed or done.
- Errors are matched by name or kind, not by message substring, unless the producer only offers a message.

## 11. Security and trust boundaries

- External input (wire bodies, URL params, wallet or user data) is parsed and validated at the boundary.
- No secrets, keys, or private data in logs, URLs, or error reports.
- Permission and grant checks happen on the server or before signing, not only in the UI.

## 12. Unknown flows to every derived figure

When a read can fail or be unknown, follow its value into every figure computed from it, not only the surface that shows the value itself: totals, earnings, APY, health, "nothing yet" copy. `?? 0`, `?? []`, `|| 0` and `?.x ?? default` on an unknown read turn "we don't know" into "zero". Grep the diff for them and check each one against an unknown input.

- `sumStake(pool?.entries ?? [], …)` made a failed pool read show "Earning $0" and "Nothing earning yet", while the pool's own card correctly said unknown. Every round checked the pool card; none followed the pool into Earning.

## 13. Errors still reach the error reporter

Observability is part of the failure path. Whenever code replaces an error with another error or with a state (`catch → new KnownError(...)`, a failure mapped to `{ outcome: 'unknown' }`), check that the original error still reaches the reporter (Sentry or similar): kept as `cause`, or reported before the mapping. Check the level and grouping too: an expected state ("not available yet") must not be an error-level event that groups with a real failure.

- Account setup mapped a failure after signing to `tx_unconfirmed` with no cause, so `captureException` never ran and the reporter got a breadcrumb only. Two reviewers had the mapping in front of them and checked only what the user sees.
- "Not available" clicks logged error-level events with the same fingerprint as a real incompatibility, the exact issue the team watched at launch.

## 14. Side effects that outlive their owner

For every toast, notification, redirect or success callback that fires when async work ends, ask what happens if the user, account, item or page changed while it ran. The result belongs to the identity that started it.

- After a wallet switch mid-setup, wallet A's "Account ready" toast showed while wallet B was connected. Reviews traced the setup store across a wallet switch, but not the toast.

## 15. The PR's own rule, everywhere it applies

When the PR states a rule ("a failed read is never shown as zero"), check the files it touches for older code that breaks the same rule, and report it. Older code is still a finding.

- An asset with no price was still valued at $0 without marking the total, against a rule stated at the top of the same file, which predated the PR.
