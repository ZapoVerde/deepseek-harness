# DeepSeek Harness Patch Changelog

Authoritative ledger of local source patches carried on top of upstream
[deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).

Each active patch lives on its own persistent branch based directly on the
upstream commit/tag it modifies. The integration branch cherry-picks those
independent patch branches. This mirrors the shape used by `opencode2/PATCHES.md`.

Remotes:

- `origin`: `https://github.com/deepseek-ai/deepseek-harness.git` — upstream.
- `fork`: `https://github.com/ZapoVerde/deepseek-harness.git` — pushed copy.
  Its `master` mirrors `origin/master` and carries no patches; patch work lives
  only on the patch branches and the integration branch below.

---

## Integration

Current integration branch: `integration/0.3.0-rc.2`, based on
`dsh-v0.3.0-rc.2` (`3c8592f541`). It merges both patch branches:

- `feat/cost-tracking` — the three cost-tracking parts below, which are only
  meaningful together.
- `fix/mobile-enter-newline` — independent of them.

The source branches still carry their original `dsh-v0.2.2-rc.5` history; only
the integration branch is rebased onto the new tag. Merging both branches onto
`dsh-v0.3.0-rc.2` was conflict-free for every code file. The one textual
conflict was this ledger, because each branch had added its own copy; the
resolution keeps the cost entries and appends the mobile-Enter entry below.

The integration branch is a disposable assembly point: use it to verify a
rebased patch set, then delete it. Do not merge it into `master`; keep `master`
a clean upstream mirror so the next update is a fast-forward of `origin/master`
followed by re-picking the patch branches.

Current upstream base: `dsh-v0.3.0-rc.2` (`3c8592f541`). The `dsh` stack image
is still `dsh-agent:0.2.2-rc.5-patched` until the Dockerfile and compiled-tree
patch scripts are bumped and rebuilt.

### Rebase notes (0.2.2-rc.5 → 0.3.0-rc.2)

The merge was small in conflict terms but not purely mechanical:

- **Textual:** `PATCHES.md` was add/add, because each source branch had created
  its own copy. Resolved by keeping the cost entries and appending the
  mobile-Enter entry.
- **`RetryId` became type-only.** The token-meter cost test called
  `RetryId('…')`; upstream now imports it as a type and brands values with
  `brandString<RetryId>(…)`. The test follows the new idiom.
- **`exactOptionalPropertyTypes` and the Zod wire schema.** `z.optional()`
  infers `costUSD?: number | undefined`, which no longer satisfies the
  interface's `costUSD?: number`. The schema is now annotated
  `z.ZodType<TokenUsageProjection>` and its transform strips an explicit
  `undefined`, preserving the absence contract at the decoded value.

Verification on the integration tree:

- `keymap-routing`, `token-usage-projection`, `chat-stats` and `table` specs:
  287 passed.
- `convert.spec.ts`: 6 failures, all reproduced identically on a clean
  `dsh-v0.3.0-rc.2` checkout (signed-thinking and HTTP-failure mapping cases),
  so none come from these patches.
- `tsc --noEmit` for `ui-chat`, `ui-trajectory` and `ui-conversation`: 0 errors.
  `token-meter`: only the three pre-existing `TS6305` project-reference errors.

---

## `feat/cost-tracking` — carry provider cost on `TokenUsage`

**Branch:** `feat/cost-tracking`, based on `dsh-v0.2.2-rc.5` (`9c2670d3bc`).
**Commit:** `2619f521cb`.

**Problem.** The harness records no spend. `packages/llm/llm/src/types.ts`'s
`TokenUsage` has no cost member, and the pi-ai adapter's `mapUsage` copies only
token counts. Upstream states the position in `packages/llm/llm-pi-ai/src/catalog.ts`:
_"The harness never reads pi-ai's cost metadata — `replay.ts` zeroes it and no
consumer reports spend — so this is the absence of a fact, not a configurable
rate."_ Any downstream tracker therefore has to re-derive every dollar from a
hand-maintained rate table, and that table rots silently.

**Finding.** That comment is out of date in one important respect: pi-ai *does*
price every call. `dist/models.js:calculateCost` computes
`input/output/cacheRead/cacheWrite/total` from the installed catalog's per-model
`cost` rates, and `dist/api/openai-completions.js:1153` calls it on the terminal
usage record for the wire protocol these routes use. The catalog carries real
rates — `deepseek-v4.1-flash` at `{input:0.15, output:0.6, cacheRead:0.003}`,
`glm-5.3` at `{input:1.4, output:4.4}`, `kimi-k3` at `{input:3, output:15}`. So
the price is already computed and merely discarded at the adapter boundary.

**Fix.** Two files, additive only:

- `packages/llm/llm/src/types.ts` — `TokenUsage.costUSD?: number`, optional, with
  the absence semantics documented: absent means "no published price for this
  route", which is a different statement from `0`.
- `packages/llm/llm-pi-ai/src/stream.ts` — `mapUsage` copies
  `usage.cost.total` into `costUSD` when it is non-zero.

The zero guard is deliberate, not defensive. pi-ai initialises `cost` to
all-zero and only fills it for a route whose model carries catalog rates, so a
zero total is ambiguous between "free" and "unpriced". Reporting absence keeps
that ambiguity out of any spend total; a consumer must count such a call as
unpriced rather than folding it in as `$0.00`. The two new tests pin both
directions.

No existing consumer changes behaviour: the field is optional and absent exactly
wherever it was absent before. Nothing reads it yet.

**Deliberately not done.** No pricing configuration, no override surface, no
per-route multipliers. Cost is reported from the catalog or not at all, so the
number is always traceable to a published rate. Peak/off-peak pricing stays a
consumer concern, because DeepSeek's windows are a property of the *account*
rather than of the token stream the adapter sees.

**Verification.**

- `tsc --noEmit -p packages/llm/llm` reports 33 errors on the patched tree and
  33 on a stashed clean base (`git stash`), i.e. the patch adds none. All are
  pre-existing `TS6305` project-reference errors from an unbuilt dependency
  graph in this checkout, not code faults.
- `vitest run packages/llm/llm-pi-ai/tests/convert.spec.ts`: 89 passed, 3
  failed. The same 3 fail on the clean base (87 passed, 3 failed) — they are the
  `toStreamChunks` signed-thinking cases, unrelated to this change.
- Both new `mapUsage` cases pass.
- Pre-commit hooks (lint, whitespace, vendor manifest guard) pass.

**Activation.** The stack runs the published package, not this checkout (the
checkout has no installed dependencies, no pnpm, and sits at a different
release). So the patch is carried into the image by
`stacks/dsh/patch-cost-tracking.sh`, which applies the equivalent edit to the
compiled adapter and refuses to run against a dsh version it was not written
for. `stacks/dsh/Dockerfile` invokes it after `npm i -g`; the resulting image is
tagged `dsh-agent:0.2.2-rc.5-patched`.

Verified in that image, not just by inspection: a live headless turn on
`opencode-go/deepseek-v4.1-flash` wrote
`{"inputTokens":5514,"outputTokens":5,"totalTokens":5775,"cacheReadTokens":256,"costUSD":0.00083}`
to the session journal. Before the patch the same event carried no `costUSD`.

**Limitation found while verifying — catalog coverage, not a defect.** Only
routes pi-ai ships a catalog entry for can be priced. `opendesign` is *not* a
pi-ai provider (`getBuiltinModels('opendesign')` returns zero models), so a call
routed there reports no cost at all, and `workbuddy` likewise. Patching
`mapUsage` cannot fix that: there is no rate to multiply. Consumers must keep a
derivation fallback for those routes, which is what `dsh-usage`'s rate card is
for. If catalog coverage is ever wanted for them, the change belongs in the
route's model declaration (a per-model `cost` on the configured entry), not in
this adapter.

**Re-verify on upgrade.** Confirm `calculateCost` is still called on the
completions path and still populates `usage.cost.total`; if pi-ai renames or
moves it, `mapUsage` will silently stop reporting cost rather than fail.

---

## `feat/cost-tracking` (part 2) — show provider and cost in the trajectory panel

**Branch:** `feat/cost-tracking`, based on `dsh-v0.2.2-rc.5` (`9c2670d3bc`).
**Commits:** `bf4c3eb423` (UI), `b22c426609` (ledger).

Carried on the same branch as part 1 rather than split into its own. The two
halves are only useful together — one carries the number, the other renders it —
and the second cannot be reviewed against a base that lacks the first.

**Problem.** Part 1 makes the host carry `costUSD`, but nothing displays it. The
trajectory panel's `Usage` tab lists token counts only, so spend is invisible
where a user actually inspects a request — and a cost figure shown without its
route is ambiguous, since the same token count prices differently per provider.

**Fix.** Four files, additive only:

- `TrajectoryTable.tsx` — `TrajectoryUsage.costUSD?`, a `Cost` row in
  `UsageRows`, a `formatCostUSD` helper, and a route line in
  `RequestUsagePanel` ("Provider · opencode-go / deepseek-v4.1-flash") so the
  figure can never be read without knowing what it prices.
- `TrajectoryView.tsx` — `requestUsage` passes `costUSD` through; `addUsage`
  sums it, treating absence as "unpriced" rather than zero.
- `locales.ts` — `usage.cost` and `usage.provider` in all 8 dictionaries.
- `TrajectoryTable.module.css` — `.usageRoute`.

**Cost formatting, and the bug the tests caught.** The first implementation used
a fixed four decimals under a cent. Exercising it against a real sampled value
(`$0.00002838`, an OpenCode Go flash turn) rendered `$0.0000` — indistinguishable
from free, which is the exact failure mode the zero-guard in part 1 exists to
prevent. The formatter now keeps two significant digits below a cent and settles
at cents above it, so `$0.000028`, `$0.0012`, `$0.08` and `$12.35` all read
correctly. Exact zero still renders a bare `$0`. This was found by the harness
described below, not by review; the source fix and the compiled patch were both
corrected.

**Absence semantics.** A route with no published rate has no `costUSD`, so it
contributes nothing to a sum and renders no Cost row at all — not `$0.00`. A
partly priced range reports the part it could price. This matches part 1's
contract, and is why `addUsage` guards on `undefined` on both sides rather than
defaulting to zero.

**Verification.** `packages/client/ui-trajectory` suite: 135 passed, identical to
the clean base. Pre-commit hooks pass. The compiled patch is additionally
exercised by a harness that slices `formatCostUSD`, `requestUsage`, `addUsage`,
`UsageRows` and `RequestUsagePanel` out of the patched bundle and runs them
against JSX stubs — 19 checks covering the formatting range, pass-through,
summing with unpriced calls, the rendered Cost row, the route line, and that all
8 locales carry both labels.

**Activation.** Same shape as part 1: the stack runs the published package, so
`stacks/dsh/patch-trajectory-cost.sh` applies the equivalent edits to the
minified client bundle `lib/client.js` and the shipped `locale/*.json` at image
build time. The client bundle is minified but keeps its named function
declarations, so every anchor is a readable declaration rather than a byte
offset, and each anchor is asserted to match exactly once — a reshaped bundle
fails the build instead of taking a partial edit. The script self-checks the
result (cost row, route line, 8 locales) after writing.

**Note on the display path.** The panel reads `selectedRequestInfo.provider` /
`.model`, falling back to `requestConfig` — the same source the summary tab
already uses for its Provider/Model rows, so the two tabs cannot disagree.

---

## `feat/cost-tracking` (part 3) — session spend in the composer usage pill

**Branch:** `feat/cost-tracking`. **Commit:** `681585904a`.

**Problem.** Part 2 shows spend per *request* in the trajectory panel, but
nothing showed it per *session*. The composer already carries a usage pill —
`114M tok · Cache hit 99%` — fed by the `tokenUsage` session projection, which
is the only whole-log token accumulator in the harness. Spend had no equivalent.

**Fix.** Two halves:

- `packages/llm/token-meter/src/projection.ts` and `usage-projection.ts` —
  `TokenUsageProjection.costUSD?`, carried by `bucketsFrom`, summed by
  `addReplacing`, compared by `bucketsEqual`, declared in the `.strict()` wire
  schema, with `stateVersion` 2 → 3.
- `packages/client/ui-chat/*` — a Cost row in the pill's dialog, a
  `formatCostUSD` in `token-format.ts`, and `stats.dialog.cost` in all 8
  locale dictionaries.

Spend rides the existing fold rather than growing a second accumulator: the
projection already dedupes retried attempts and already feeds the pill, so the
figure and the token counts it accompanies can never disagree about coverage.

**Two subtleties, both test-pinned.**

*Cost must join the duplicate comparison.* An attempt's price often arrives on
a later event than its token counts — the streaming usage chunk carries the
counts, the settled message repeats them with the price attached. Excluded from
`bucketsEqual`, that second event looks like a duplicate and the price is
silently dropped. Included in the comparison but *not* in `addReplacing`'s
replacement arithmetic, it is added twice instead. Both directions are covered
in `token-usage-projection.spec.ts`.

*The total is clamped at zero.* `addReplacing` subtracts the previous attempt's
contribution from a total that already contains it; float rounding across
disagreeing magnitudes can land a hair below zero, and the wire schema is
`.strict()` with `nonnegative()`, so a rejection would fail the whole projection
at runtime rather than at review time.

**Absence semantics.** Unchanged from parts 1–2: a session with no priced
request publishes no `costUSD` at all. The pill drops the row rather than
showing `$0`, because an unpriced route has no price — which is not the same
claim as costing nothing. A partly priced session reports the part it could
price. `stateVersion` is bumped for exactly this reason: a persisted row from
the older unit has no such field, and a version mismatch forces a full refold,
whereas serving the stale row would publish a total that silently lacks spend.

**Verification.**

- `packages/llm/token-meter`: 143 passed. The six new cost cases fail 5-of-6 on
  a stashed clean base, so they test the change rather than restating it.
- `packages/client/ui-chat`: 1016 passed across 61 files, including 3 new
  cases for the rendered row, the absent-row case, and sub-cent formatting.
- `tsc`: token-meter 66 errors on both patched and clean base (all pre-existing
  `TS6305`); ui-chat 0 on both.
- **End to end in the image**, not by inspection: a live `opencode-go` turn
  recorded `costUSD: 0.0008644499999999999`, and replaying that session's real
  journal through the real projection registry published
  `{"uncachedInputTokens":5747,"outputTokens":4,"costUSD":0.0008644499999999999}`
  — the exact figure the pill renders as `$0.00086`.

**Activation.** `stacks/dsh/patch-session-cost.sh`, same shape as its siblings:
edits the compiled meter and chat bundle, anchors asserted unique, self-checks
the result. Rehearsed against a copy of the published tree before the real
build; that rehearsal is what caught a mis-nested `<dl>` in the first draft
(the row landed outside the list and the bundle failed `node --check`).

**Note on the test environment.** 27 ui-chat spec files could not even import
in this checkout until the workspace packages were linked into `node_modules`
(26 of 77 were linked; several also lacked a `react` link). Linking raised the
runnable suite from 525 to 1016 tests. That is a local-environment repair, not
part of the patch, but it is why earlier runs in this session reported far fewer
tests than the suite actually contains.

---

## `fix/mobile-enter-newline` — a touch Enter starts a new line

**Branch:** `fix/mobile-enter-newline`, based on `dsh-v0.2.2-rc.5` (`9c2670d3bc`).
**Commit:** `4262969aba`.

**Problem.** The composer could only send from a touch device. `keymap.ts` maps
`KEY_ENTER_COMMAND` to the submit gesture, and deliberately returns `false` for
`Shift+Enter` so `@lexical/plain-text` performs the native line break. A phone
or tablet's on-screen keyboard has no Shift, so on those devices the one
newline gesture is unreachable and every bare Enter sends. A multi-line draft
could only be pasted.

The setting this looks like it should be does not exist, and cannot be made to
exist by rebinding: `fixed.send` is registered as a *fixed* shortcut
(`apply.ts`), which the Settings reference renders read-only, and
`bindingIssue` in `dsh-client-shortcuts` rejects any candidate on `Enter`
without `alt` as `reserved`. There is no user-facing toggle to add to, so the
choice has to be made where the key is read.

**Fix.** One file plus one test case:

- `packages/client/ui-conversation/src/client/input/editor/keymap.ts` — an
  `isCoarsePointer()` helper reading `matchMedia('(pointer: coarse)')`, and in
  the Enter command, after menu arbitration and before the submit default:
  `if (event !== null && !event.ctrlKey && !event.metaKey && isCoarsePointer()) return false`.
- `packages/client/ui-conversation/tests/keymap-routing.client.spec.tsx` — a
  case stubbing `matchMedia` coarse, asserting the bare Enter produces a line
  break (`'two\n'`) and no submit, and that `Meta+Enter` still submits.

**Why this shape, and not a device sniff or a setting.**

- *Coarse pointer, not `isMobileDevice()`.* The primitives helper answers an
  Apple-hardware question (`/iP(hone|od|ad)/` or MacIntel with touch points);
  `(pointer: coarse)` is the browser's own statement about the primary input
  device, which is the property that actually decides whether a Shift key
  exists. It also gets the paired-hardware-keyboard case right for free: with a
  mouse or trackpad present the primary pointer is fine, and Enter keeps
  sending, which is what someone typing on a physical keyboard expects.
- *Keep the accelerated chord sending.* Returning `false` for every Enter would
  leave a touch user with only the Send button. `Ctrl`/`Cmd`+Enter is already
  the "complementary" gesture in this composer, so it is the natural send.
- *After arbitration.* A completion menu's Enter must still pick the
  highlighted row; the coarse test sits below the `arbitrate('enter', ...)`
  call, so the menu path is untouched.
- *Read per keystroke, not cached.* A WebView can change its pointer
  capabilities when an external keyboard pairs; a cached answer would strand
  the composer in the wrong mode for the rest of the session.

**Verification.**

- `keymap-routing.client.spec.tsx`: 11 passed. The new case was confirmed to
  fail (1 of 11) with the source change stashed and pass with it applied, so it
  tests the change rather than restating it.
- `ui-conversation` suite: 913 passed, 2 failed — both in
  `editor-viewport.client.spec.ts` (Safari keyboard-pan cases). Those two fail
  identically on the clean base with the patch stashed, so they are pre-existing
  and unrelated.
- `oxlint` on both changed files: 0 warnings, 0 errors.
- **The compiled bundle, not just the source.** `stacks/dsh/patch-mobile-enter.sh`
  was rehearsed against a copy of the published tree; the extracted minified
  Enter callback was then run through a harness with `matchMedia` stubbed. It
  confirms ten behaviours: a coarse pointer neither submits nor consumes the
  gesture and returns `false`; coarse plus `Ctrl` still submits; a fine pointer
  submits and consumes; an open menu is consulted before either; and the helper
  matches only `(pointer: coarse)`.

**Activation.** `stacks/dsh/patch-mobile-enter.sh`, same shape as the
cost-tracking siblings: edits the compiled
`dsh-client-ui-conversation/lib/client.js`, asserts each anchor matches exactly
once, self-checks the helper count, the call site, the ordering between
arbitration and submit, and that `handlers.submit(...)` and Shift+Enter's
pass-through both survive, then runs `node --check` on the bundle. It is
idempotent (a second run reports "already applied") and honours `DSH_ROOT` so it
can be rehearsed against a copy. `stacks/dsh/Dockerfile` invokes it after the
other four patches.

**Re-verify on upgrade.** The anchors are the `isApplePlatform` declaration and
the menu-arbitration-plus-submit opening of the Enter command. If upstream
reshapes the keymap the patch fails the build rather than applying a partial
edit, which is the intended behaviour — re-derive the insertion point from the
new source, and re-run the source spec before bumping the image.
