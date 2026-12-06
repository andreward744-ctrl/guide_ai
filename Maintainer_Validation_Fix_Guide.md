# AfterQuery validation fix guide

Search the reviewer's phrase in the table. Apply the case's rule. Add a new case only for a new mechanism: four lines (symptom, why it passed, fix, proof). Do not paste replay logs, hashes, or links.

Hard rule: fixing the **latest** red card is not done until the **full validation loop** below passes. Later stages (Adversarial, Calibration) often break earlier ones (Reference, Quality) when you only patch the new hole. Never pack/upload mid-fix.

Hard rule: **every task fix updates this guide**, and while fixing you **must not break** the Validation loop, prior-stage gate, generalization guardrails, or check-before-upload rules. A green zip that leaves the guide stale (or violates those rules to “just make the card pass”) is incomplete.

Before every upload: run **Validation loop (mandatory after every fix)** end-to-end, then `maintkit check` and `pack` (0 errors). Timeouts sum ≤ 315 s. Bundle ≤ 2 MB. No network and no database in the grader. At most 3 rubric blockers. Prompt ≤ 300 words, ASCII, author's prose. Do not edit `instruction.md` unless the human must write prose. On the task page, click **Run checks** on the draft before Submit: it runs the reference checks without spending a submit from the trial allowance. Submit only when it is green.

## After every task fix (guide \+ rules)

Do this in the **same** edit set as the task fix—before pack. Purpose: compound experience and stop local shortcuts from breaking the operating rules.

1. **Fix under the rules** — Apply Validation loop A–E. Do not skip prior-stage gate B, mutant hunt C, guardrails, or ≤3 blockers / unstated-API / singleton-fixture bans to clear one card faster.  
2. **Update this guide** — Same hole → extend the existing case (new trigger only). New mechanism → ≤4-line case **and** a Mechanism catalog row (and symptom-table pointer if needed). Do not paste SHAs, timestamps, or test counts into cases. The guide is a **pack gate**, not a diary: next turn must run C from the catalog, not only append prose.  
3. **No rule regressions** — Before pack, confirm the fix did not: require unstated names, over-apply catalog rows, leave negative ≠ adversarial hunk, promote a 4th blocker, drop F2P that earlier stages relied on, or pack without the local matrix.  
4. **Report (required artifacts)** — case/mechanism; pasted **promise → mutant → result** table (loop C); verify matrix (loop E); zip path. No table → no pack.

## Stop repeating hosted failures (cost control)

Changing models does not fix repeat burns. Hosted Quality/Adversarial re-read the **whole** bundle every submit; fixing only the latest red card is how earlier greens bounce.

| Rule | Do | Do not |
| :---- | :---- | :---- |
| Pack gate | Paste `promise → mutant → fail?` for **every** prompt promise before pack | Call verify on the new test alone “full loop” |
| Fresh Quality | After Adversarial/Calibration, re-run full C \+ E as if Quality never passed | Assume last green Quality still holds |
| One zip | One upload per hole cluster after loop A–E | Upload mid-fix / partial “just this card” zips |
| Distrust harness | If fake/mock pre-sorts, pre-caps, or pre-filters, that is not proof | Trust returned arrays from a helpful stub |
| Prefer F2P | Mechanical test that fails the exact mutant | Rubric blocker churn when F2P can gate it (≤3 hard cap) |
| Honest negative | Adversarial hunk → `negative.patch`; prove it fails the new check | Keep an unrelated old negative |
| Scope the turn | “Apply case X; paste mutant table; verify; pack” | Open-ended “fix validation” with no gate |
| Fix every note | List every note on the failing card in the change record and fix each (or write why not) before one resubmit | Fix the first note and resubmit to see what comes back next |
| Run checks first | Click **Run checks** on the task page and get green before Submit | Spend a submit to learn a Reference failure |
| Guide as gate | Update case/catalog **and** use it on the next C pass | Grow cases while skipping mechanical C |
| Two-sided doorway | For every oracle you tighten or loosen, paste must-fail **and** must-pass before pack | Narrow for Adversarial, or widen for Quality, and submit with the other column empty |

Operating sequence (no shortcuts):  
`fix card` → `both doorway columns` → `promise→mutant table` → `verify matrix` → `guide touch` → `one pack`.

## Two-sided doorway (mandatory on every oracle edit)

Adversarial and Quality pull on the **same** check. Adversarial says the door is too wide (a cheater still passes). Quality says it is too narrow (an honest solution fails). Editing the fake, a regex, or a rubric question moves that door. A fix that only answers the latest card shoves it back, and the other stage fails next submit.

Name the **property**, not the golden spelling. “The query caps each player” is the property. `rn <=` is one spelling.

Before pack, that property needs both columns. Empty column → do not pack.

| Column | Who it protects | What to try |
| :---- | :---- | :---- |
| Must fail | Adversarial, false-positive | Delete the real requirement. The check goes red. Golden and alternative stay green. |
| Must pass | Quality, false-negative | At least two honest shapes that are not the golden spelling. The check stays green. |

Shape checks (SQL text, regex, fake recognition) are the usual bounce. Put them in **one helper** and call that helper from the test. Do not copy a golden-only regex into an `expect`. Prefer the observable result (row count, order, returned fields) when the prompt states a result. Use text only for what a fake cannot see (a cap or filter the database would apply).

Worked pattern: a per-player cap. Must fail \= `ROW_NUMBER` with no filter, and `LIMIT ALL`. Must pass \= `LIMIT`, `FETCH FIRST`, `FETCH NEXT`, and `<=` / `>=` on any window alias. Newest-first is the returned dates. Only an outermost `ORDER BY` (depth 0\) counts as SQL order. A window or `LATERAL` `ORDER BY` left behind after the outer order and the in-memory sort are removed must still fail.

## Validation loop (mandatory after every fix)

Run this **automatically after every grading change** (hidden tests, rubric, grader ids, patches)—including after Adversarial/Calibration fixes when Reference and Quality already passed. Goal: one upload per hole cluster; protect earlier green stages.

### A. Fix the named hole

1. Match the platform phrase → case. Apply that rule (or add ≤4-line case if new).  
2. Prefer mechanical F2P/P2P over a new rubric blocker. Cap ≤3 blockers.  
3. If Adversarial supplies a patch, it becomes `negative.patch`; a blocking check must fail it.

### B. Prior-stage regression gate (do not skip)

Walk **every stage already green on the page**, not only the failing one:

| Already passed | Re-check before upload |
| :---- | :---- |
| Reference | Base 0 F2P; golden/alt apply; golden/alt all F2P+P2P; negative fails ≥1 test of the criterion its calibration names (F2P, or P2P when the miss breaks kept behavior: A8, A11, A12); f2p ids match golden; no base-passing behavior left in F2P (R1). |
| Quality | Symptom table: behavior-in-description, inferrable, prompt clarity, FNR (no unstated export/shape), false-pos/thoroughness (multi-item / string / malformed / batch), blocker validity, atomic, no duplicates (no question implies another), weighting (≥0.95 after one polish miss), polish ≤0.1, no invented paths. |
| Adversarial | Diff negative vs golden (usually one hunk). That miss has F2P or a blocker. One-line siblings on the same surface hunted. |
| Calibration | Real interacting obligation still present; do not weaken it while fixing later cards. |

If any row would fail, fix it in **this** edit set. Do not “upload the adversarial fix and hope Quality stays green.”

### C. Prompt mutant hunt (mechanical — do not skim)

For **every** observable promise in `instruction.md` (not only the latest red card), write one line:

`promise → delete/omit X → still green?`

If yes, add F2P/P2P before submit. If the check is a recognizer (fake, regex, rubric wording), also write the must-pass column from **Two-sided doorway**: two honest shapes, not only the golden spelling. Minimum set when the prompt mentions them: batch arity, cap-in-statement, **result order**, coerce/normalize/case, parse/skip bad input, keep-compat on each entry point, cache identity (A→B→A).

**Harness honesty:** If the fake/driver/mock pre-sorts, pre-filters, or pre-caps rows, returned arrays are not proof of SQL/`ORDER BY`/limit behavior. Assert statement text and/or use an unsorted / unordered fake for that check (see Mechanism: harness pre-orders).

### D. SQL/text / rubric hygiene

- Mocks do not run SQL. Assert the real reader’s text for batch, bound, order, player scope, exclusive `before`/cursor, **and** any page-window / archive-depth bound (e.g. `>= oldest` after a LIMIT subquery).  
- **Predicate inventory (hard, same edit):** When you touch or newly assert **any** filter in a real query string, open that statement and list every date/id/scope predicate on its own line. For each line: F2P (or P2P) that fails if that line alone is deleted, **or** one written reason it is redundant with an existing gate. Soft “hunt siblings later” is a fail—pack is blocked until the inventory is empty.  
- Rubric: behavior in F2P/P2P first; ≤3 blockers; polish ≤0.1; 8–25 criteria; no “and” of two breakable promises; no prompt restatement / invented paths / subjective wording.  
- **Implication sweep (hard, every rubric edit):** group questions by the entry point they name. Inside each group, ask of every pair: would a yes on one force a yes on the other? If so, delete the broader one. Words like “still returns”, “same as before”, “chosen by”, “behavior unchanged” flag an umbrella question. Splitting a question (atomic fix) is not done until its parent is gone. Paste the group list before pack.  
- Tests must not require names the prompt does not give.

### E. Local matrix \+ pack (proof)

1. Complete the **promise → mutant → result** table from C (not only the new check). Each new check’s mutant fails only that check; golden/alt stay green.  
2. `bash verify_bundle.sh repo task --write-ids` → base / golden / alternative / negative table.  
3. Walk **Check before upload** below; skip pack if any row fails—including missing mutant table.  
4. Slow-grader run: base/golden/alternative lanes together on one CPU (`taskset -c 0`), all green (R6).  
5. `maintkit check` \+ `pack` (0 errors, 0 warnings). **One zip only** per hole cluster.

## Reuse on a new task (generalization)

Previous failures are capital. Reuse them as **mechanisms**, not as task names, file paths, or pasted assertions. New tasks may sit on **different repos and languages** (Go, Python, TypeScript, …): the Validation loop, prior-stage gate, and mechanism catalog still apply; only the harness (pytest / go test / vitest / …) and assertion APIs change.

Purpose: save hosted submit cost and calendar time by front-loading known failure modes, then compounding each new miss into the catalog.

### How to reuse (amap)

1. Read the new `instruction.md`. List each observable promise (batch, keep-compat, precedence, index, parse-once, cursor, …)—language-neutral outcomes, not helper identifiers.  
2. For each promise, pick matching rows in **Mechanism catalog**. Re-implement the check in **this** repo’s test stack. Do not paste TS/Python assertions from an old task.  
3. Skip mechanisms the prompt does not imply. Blindly replaying every Q/A id wastes time and causes false-negatives.  
4. When a **new** hosted miss appears: fix via Validation loop, then add ≤4-line case **and** one catalog row if the mechanism is new. That is how experience compounds across tasks and languages.

### Mechanism catalog (language-agnostic)

| Mechanism | Typical mutant | Bake into new task |
| :---- | :---- | :---- |
| Unstated export / shape in F2P | Private / renamed helper; hidden import fails | Grade observable entry points only; never require names the prompt omits |
| Name-forcing grader | Hidden tests import new helpers, so each repair adds their names, files, key formats and the algorithm to the prompt until it reads as a spec | Drive only entry points that exist on the base (the scheduled job, old readers, old lookups) against a fake driver that runs the solver's own SQL; count statements and rows; compare stored output with the old path (P3) |
| Blocker scope narrower than the prompt | A blocking path allowlist omits a test folder the prompt or the appended guidelines point to; an honest solver fails on location | Blocking scope only denies protected files. Size and location go in a non-blocking row whose paths include every test folder the prompt names (P4) |
| Tone rewrite drifts a requirement | Prompt reworded for voice; "identical" becomes "have everything", an order or "null or empty" is dropped, "once per sport" becomes "once per player", "must" becomes "may", a feature is renamed; tests still green because they do not read the prompt | Before pack, line up each requirement sentence of the old and new prompt and map it to the F2P test or rubric item it backs; restore any word whose meaning moved, keep the rest of the voice (P5) |
| Singleton fixture hides N+1 / per-id loop | Per-item call with one-id fixture | Multi-item fixture; assert call count \+ batch arity |
| Injected mock ≠ real reader | Correct only under test double | F2P on the real reader (SQL/text/params or equivalent) |
| Harness pre-orders / pre-caps | Fake always `ORDER BY` or caps before return; impl drops outer order/sort | Unsorted fake or assert outermost `ORDER BY` / explicit result sort in code under test; never trust pre-sorted returns for an order contract. Whole-pipeline fakes: give rows ids in an order unrelated to dates and return heap rows by id, so a window with no ORDER BY picks the wrong games; seed a second sport so an uncorrelated per-player read returns other players' rows (A3, Q25, P3) |
| One-spelling doorway | Recognizer accepts only the golden form (`rn <=`, `LIMIT` only) or accepts a nested clause that is not the real requirement (any `ROW_NUMBER`, `ORDER BY` inside `LATERAL` / `OVER`) | One helper for the property. Must fail: drop the requirement. Must pass: two other honest spellings. Output order is depth 0 only (Q27) |
| Type / encoding coercion gap | “Nice” fixtures hide string/bytes/decimal forms | Fixtures in the wire form the runtime actually returns |
| Happy-path parse only | Unguarded decode; bad row aborts | Malformed input still meets the prompt’s keep/skip contract |
| Case / normalize drop | Skip upper/lower/trim on compare keys | Mixed-case / unicode inputs on every public lookup API |
| Single-slot vs per-key cache | Last-key memo only | A→B→A (or key1→key2→key1) identity test |
| Keep-compat on old path only | New path drops filter / flag / signature / price fields | P2P/F2P on every maintained entry point; assert full return shape (e.g. overPrice/underPrice), not a partial MatchObject (A7) |
| Essential rule non-blocking | Rubric “no” still full credit | F2P or ≤3 blockers; polish ≤0.1; ≥0.95 after one polish miss |
| Atomic “and” | One question, two breakable promises | Split only when each half is an objective behavior. Drop a comment or “maintainer can tell” half; do not keep it as its own question (Q28) |
| Umbrella question left after a split | A broad “still returns what X chose” question sits beside the narrow per-branch questions split out of it; one defect is charged twice | Group by entry point; delete any question a sibling implies. The narrow rows plus F2P/P2P carry the coverage (Q37) |
| Overfit polish | Invented paths, “short/obvious”, prompt restatement | Objective checks on prompt-named modules only |
| Adversarial one-hunk | Golden minus one line still passes | That hunk is `negative.patch` \+ blocking check |
| Base already does it | F2P share \> 0 on unchanged | Move to P2P (R1) |
| Cursor / exclusive bound | Drop exclusive predicate while mocks still “page” | Assert predicate in real query text/binds |
| Predicate on the wrong scope | Delete the delivery filter; a sibling discovery predicate still matches the regex | The stats-delivering scope itself (or a date set it equates to) must carry the filter (Q28) |
| Outer-join / projection drift on a new path | New query inner-joins a lookup (rows without a match vanish) or omits columns the old page returned; mocks return fixed rows so nothing fails | P2P on every maintained path: the lookup is attached by an outer join or a scalar select-list lookup, never filtered non-null; the new page projects every column of the old page; response rows have the same keys and values (Q32) |
| Sampled enumeration | A keep-as-is rule covers a set of values; tests sample two, so deleting a third member passes | Parameterize the keep test over every member (and its aliases and combinations) the base treats as in the set; P2P when the base already does it (A8) |
| Dead entry in a keep-as-is list | Reviewer deletes a list member that input parsing never produces; behavior is identical, so no request-level test can fail it | Run the reviewer's scenario on the base first. If it is a no-op, keep the reviewer patch as the negative and add a P2P source check that the list still holds every member, accepting the list moved to another file or shared from the library (A9) |
| Coverage hole after polish purge | Deleting every placement/comment polish row leaves no code-quality question | Keep one objective boundary row on the prompt-named module (e.g. no data access in the pure evaluator); both patches yes; ≤0.1 (Q31) |
| SQL fixture loses a joined value | A valid query returns a key from the request side of a join. A fixture that copies raw table rows loses it. | Run the bound query on the target engine and compare the projected keys and rows. Include a broad read that filters later and returns the same final answer (C6). |
| Offline SQL fixture misses a dialect clause | The grader translates PostgreSQL into SQLite (or another engine) and knows only the clauses the golden and alternative use; an honest solver's `SELECT DISTINCT ON` (or `LATERAL`, `FILTER`, `IS DISTINCT FROM`, `= ANY`) raises a syntax error, the refresh stores nothing and dozens of parity tests fail | Before every pack, grade at least two fresh solvers on the exact zip; any fixture error message (not an assertion) is a harness gap: teach the fixture that clause, then show a must-fail mutant of the same shape (wrong `DISTINCT ON` keys) still fails (C6, C9) |
| Page window / archive depth | Keep LIMIT \+ cursor; delete lower/upper window (`>= oldest`, depth cap) so first read returns whole archive | Inventory every window predicate; accept any alias, not a name whitelist (Q24, Q28) |
| Exact-boundary clock | Test claims a retry or lease at the exact instant it falls due; an honest worker whose clock also counts real elapsed time is a few ms late | Give every "now due" claim a second or two of slack and keep the "not yet due" probe one second early (C7) |
| Harness patches by module name | The test swaps the session factory (or client) only in the modules the golden uses; a solver that puts the code in another module or imports the factory under another name talks to the real store | Patch by identity: replace every module attribute that *is* the real factory, after importing the entry points (C8) |
| Check-then-commit race | A worker re-checks ownership, then commits in a separate step; black-box tests cannot place a takeover inside that window | Rubric blocker on "check and save in one transaction or under a held lock", naming two honest shapes (Q40) |
| Inclusive boundary untested | Tests probe one unit either side of an expiry, so `<` and `<=` both pass | Add a test at the exact instant (lease end, short lease, second claim) through the call that takes `now` directly (Q42) |
| Migration graph as a 4th blocker | Wrong `down_revision` forks the Alembic history; reviewer wants a blocker but the cap is 3 | F2P that reads the revision graph without a database: one head, new head, previous head is an ancestor of every new revision (Q41) |
| Formatter on an unformatted base | `ruff format --check .` fails on the base tree, so a repo-wide check grades history | Check only the Python files the change adds (`git diff --diff-filter=A` against the base plus untracked); reformat golden and alternative (Q43) |
| Formatter read with the defaults | A reviewer or grader runs ruff without the repository's config and sees line-length diffs; a blocking format row then rejects honest patches, and fresh solvers rarely run a formatter at all | Pass the repository's config file explicitly in the command and name it in the description; keep formatting non-blocking at low weight unless the prompt itself requires a formatter run (Q43) |
| Judged question a test could decide | Migration create/drop and an import boundary left to the judge; an empty `downgrade()` passes every blocker | Run the migration for real on SQLite from the previous head's tables (stamp, upgrade, downgrade, upgrade); check imports with `ast`. Detect new tables by diffing against the previous head's table list, not by a guessed name (Q44) |
| Scope counts on a blocker | `max_files`/`max_changed_lines` near honest sizes on a blocking scope fail a broader honest fix | Blocking scope gets a loose cap (here 80 files, 8,000 lines, no kit warning); expected counts (about 2x the largest honest solution) go on the non-blocking scope (Q45) |
| Event loop blocked by a sync job | The async poller calls the blocking job directly; every functional test still completes because the work finishes eventually | Hold a job open from inside a stage and require the running app to answer a request before the hold times out. Watch for the block happening inside app startup (`TestClient.__enter__`): judge by whether the hold timed out, not by timing the request (Q46) |
| Shutdown checked by judge only | Lifespan never stops its pollers; the old test only timed a TestClient exit, and a never-stopped worker hung the whole run instead of failing one test | Drive `app.router.lifespan_context` inside `asyncio.run`, time the exit, then require no worker task and no worker thread left (ignore `asyncio_` executor threads). Accept task-based and thread-based workers (Q47) |
| Hang instead of a failed test | A mutant that never stops a background worker makes every app-context exit (TestClient `with`) wait forever; the whole F2P command times out with no report, so the grader sees a missing report rather than named failures | Bound every app or thread exit inside the test (wait N s in a side thread, then cancel the leftover tasks on the app's loop and fail). Run the hang mutant through the full F2P command and require a written report within the timeout (Q50) |
| Clock zone hidden by the grader's zone | A default `now` falls back to local `datetime.now()`; the grader runs in UTC so every default-clock test passes | Switch `TZ` with `time.tzset()` inside the test (POSIX strings such as `QQQ+05` and `QQQ-11` need no zoneinfo) and check both directions: behind UTC (a due job is missed) and ahead (a fresh lease is taken over) (A10) |
| Shared-pipeline refactor drops an old side effect | The change pulls the old inline job into helpers shared with the new path; one step (timeline snapshot, audit row, notification) stays only on the new path. Old-path tests check status and payload, not side effects | List every write the base's old path makes (rows, files, snapshots, deletes, messages, counters) and assert each one through the old entry point with the new feature switched off. Base-passing, so it goes to a blocking P2P criterion (A11) |
| Null and empty collapsed on the new path | The old ranking keeps NULL and `''` apart (`= ''` sorts with NULL in one key, `DESC NULLS LAST` puts `''` first in the next, the result returns `''` as is); the new path folds both into null. Tests seed each value alone, so they never compete and every assertion still holds | For every pair of values the old path tells apart (NULL vs `''`, NULL vs 0, missing vs false), seed both in one fixture where folding them changes the winner, and assert the exact old line and raw value (`''`, not null) on the single-pair path and in the stored output. Base-passing, so it is P2P (A12) |

### Guardrails (prevent blind reuse failures)

These are the failure modes of “generalization done wrong.” Enforce them on every new task so catalog reuse does not create the next red card.

| Blind risk | What goes wrong | Guard |
| :---- | :---- | :---- |
| Over-apply catalog | Mechanisms the prompt never stated → false-neg / over-prescribe | Only enable rows whose promise is in `instruction.md` |
| Copy-paste old tests | Wrong language, paths, helpers → Quality FNR / inferrable fail | Reuse mutant **idea**; rewrite check for this repo/toolchain |
| Language lock-in | Assume vitest/pytest/go APIs are universal | Mechanism is outcome \+ mutant; harness is local |
| False security | “We covered the catalog” → skip mutant hunt | Still run Validation loop C+E; catalog is not a pass |
| Last-card tunnel vision | Only mutants for the new Adversarial/Quality phrase; latent prompt promises untested | After *any* fix, re-run C against the full promise list; Quality re-reviews the whole bundle every submit |
| One-sided doorway | Tighten so the cheater fails, and an honest alias/`FETCH`/`LATERAL` form now fails — or widen so the honest form passes, and deleting the real clause passes again | Paste must-fail and must-pass for that property before pack. See **Two-sided doorway** |
| Stale catalog | New hosted miss not abstracted | Same edit: case ≤4 lines \+ catalog row |
| Cost flip | Hours of preflight on a tiny task | Cap: matching rows \+ one mutant hunt \+ matrix; then pack |
| Cross-repo assumptions | Same company monorepo habits (SQL dialect, JSON lib, case rules) | Derive normalize/coerce rules from **this** base code or prompt, not the last task |
| Negative mismatch | Old negative kept while Adversarial gave a new hunk | Platform patch becomes `negative.patch`; prove it fails the new check |

### New-task bootstrap (before first pack)

1. Prompt: author prose; observable contracts only; no helper names you will F2P-import, no new file, key format or algorithm. Grade new behavior through entry points the base already has. Language of the repo does not change this.  
2. Golden \+ alternative (different structure, same observables). Negative \= golden minus one real miss (or the Adversarial hunk when supplied).  
3. Map prompt → **Mechanism catalog** (matching rows only). Implement F2P/P2P in this language’s harness; P2P for keep-compat / base-already-true.  
4. Rubric: ≤3 blockers on gaps F2P cannot fully cover; polish ≤0.1; 8–25 criteria; implication sweep shows no question implying another.  
5. Apply **Guardrails** table. Run Validation loop A–E once on the draft before the first upload.  
6. Pick a focused requirement that no existing task on the repository already covers (a duplicate requirement is refused). Broad tasks take several Adversarial rounds to close every gap. O1.

## Symptom → case

| Platform text | Rule |
| :---- | :---- |
| Calibration II · zero solves with all judged criteria met | Start with the first failing executable assertion. Replay the original patch against the same source. For SQL, compare the bound query and its public result with the target database. Check protected surfaces separately (C5, C6). |
| Dry run · "fix these submit checks first" | Placeholder, base commit, or timeout sum. Kit can be older than the task page. P2. |
| Reference · unchanged passes some tests / share \> 0 | A test of behavior the base already has is in F2P. Move it to P2P. R1, A4. |
| Reference · alternative failed to apply | Apply the exported patch on a clean base. No symlinks. Pasted diffs need a trailing newline. R2, A3. |
| Reference · tests missing from the report | Every listed id must be in the JUnit report. R3. |
| Reference · same golden, conflicting votes | One question, one fact. R4. |
| Reference · question X got different answers on the same patch (judged N times) | The question asks for a judgment ("copy", "drift", "clean", "simple"). Restate it as one property you can point to in a named file, and say what does not count. Q38, R4. |
| Quality · rubric criteria not trivial (base or a near-no-op already says yes) | A structural or maintainability question the base already satisfies. Replace it with a stated requirement the base fails. Keep-behavior questions may say yes on the base only when the change must touch that code and a named mutant breaks it. Q39. |
| Quality · scope controls (blocking scope admits `*` with no file or line cap) | Give the blocking scope a loose cap (about 80 files / 8000 lines, no kit warning) next to its deny list; keep expected sizes on the non-blocking row. Its allow list must still admit every place the prompt allows. Q45, Q48, P4. |
| Reference · golden or base misses a few tests (share 0.95–0.98) that pass locally; alternative passes | Per-test timeout on a slower grader. Rerun lanes on one shared CPU; any test over ~1 s locally or near 5 s under load needs a faster fixture or an explicit timeout. R6. |
| Quality · blocker validity, false-positive resistance, thoroughness | A prompt promise has no blocking test. The supplied negative can still fail while another wrong patch passes. Single-slot memoizer vs per-object cache: A→B→A. Fixtures only JS numbers while DB returns numeric strings. Valid-only `stats_json` hides unguarded `JSON.parse`. One-item MLB refresh hides per-id re-reads. Route history drops exclusive `before` or `>= oldest` while LIMIT/mocks still “page”. Dropping only the delivery `before` still matches a discovery predicate. Fake SQL pre-sorts so dropped `ORDER BY` still looks newest-first. A recognizer that treats a nested clause as the real requirement (any `ROW_NUMBER`, `ORDER BY` inside `LATERAL`) is the same hole. Fix with both doorway columns. Q1, Q7, Q13, Q15, Q17, Q19, Q22, Q23, Q24, Q25, Q27, Q28. |
| Quality · rubric criteria comprehensiveness | A prompt contract (e.g. `readHistory` / exclusive `before` / archive-depth window) is checked only via injected mocks, not the route reader. Add F2P on the real SQL/params; inventory sibling predicates in the same statement. Q23, Q24. A process or placement sentence ("put new mocks in separate files", "don't edit existing tests") with no check: grade it with a blocking deny list or a rubric row, or cut the sentence. Q48. |
| Quality · behavior in task description, blockers inferable, prompt clarity, false-negative | Hidden tests import or require an export/shape the prompt never names. Drop that API from F2P; grade the observable worker/route behavior instead. Do not edit `instruction.md` to name the helper unless the human must. A recognizer that accepts only the golden spelling (`rn <=`, `LIMIT` only) fails honest `FETCH` or another window alias. Widen the property, then re-check the must-fail column. Q22, Q27. |
| Quality · backwards compatibility, verifier integrity, regression safety | An existing parameter or assertion is checked on the old path only, or the test is editable. A new path inner-joins a lookup table (drops rows the old outer join kept) or narrows the response projection while mocks return fixed rows. Q3, Q5, Q13, Q32. |
| Quality · atomic, weighting, scope, code quality / rubric coverage | One question joins two breakable promises; polish/readability shares weight with core behavior; essential rule non-blocking; missing dimension. Primary goals at 0.1 next to other primary goals at 1.0. A fallback chain or an ORDER BY key list is one question per branch or key. Q7, Q8, Q13, Q14, Q18, Q28, Q29. |
| Quality · rubric criteria atomic (a list of filters or conditions in one question) | Split every "A, B and C" or "X or Y" into one question per item. If splitting a blocker would pass 3 blockers, step down rows F2P already gates and drop rows that only restate F2P to stay within 25. Q49, Q29. |
| Quality · rubric criteria no duplicates | A yes on one judged question already implies a yes on another, usually a broad parent kept after its branches were split out. Delete the broad one; keep the narrow ones. Do not reword it into a new question unless it covers a promise nothing else checks. Q37. |
| Quality · rubric coverage (code quality uncovered) | Every judged question is a functional blocker or behavior row, so maintainability has no question. Add exactly one objective code-quality row at ≤0.1 on the prompt-named module, true for golden and alternative, not a placement or comment rule. Q31. |
| Quality · rubric criteria not trivial | A judged question is yes for a stub that calls the named function and ignores the data. F2P already drives that wiring. Delete the restatement; do not replace it with another call-existence question. Q28. |
| Quality · inferrable, overfitting, unambiguous | Rubric names invented paths/tests or subjective “short/obvious”. Ask prompt-named modules or dir-level tests only; drop subjective wording. A comment requirement or “structured so a maintainer can tell” fails every correct solution that simply does the behavior. Delete those questions. Q18, Q28. |
| Adversarial · counterexample scores full credit | Diff the patch against golden first (usually one hunk). That behavior needs a blocker. Sport arg not upper-cased in Underdog index; findBestLine drops overPrice/underPrice; one member removed from a keep-as-is set the tests only sampled; a set member no request can reach (verify the reviewer's claim on the base before copying its suggested test): A1–A5, A6, A7, A8, A9. |
| Calibration I/II · too easy | Add a real obligation. More tests of the same behavior do not help. C1, C2. |
| Calibration II · too few solves | Separate an unfair assertion from a real miss. Replay the patches unchanged. C3. If every solver fails the same test, suspect the harness first: golden-shaped mocks (golden column/key names), an empty board that skips the step under test, a scope parser that misses a valid SQL shape, or an edge case the base never defined. C4. |
| Run audit · environment defect | Failure before collection (missing binary or service) is an env bug. A broken stated contract is not. U1. |
| Local pilot · a strong solver fails timing tests at the exact due time, or tests pass only when the code sits in the golden's module | Harness assumption, not a task miss. Add slack at time boundaries and patch shared factories by identity. C7, C8. |
| Local mutant run · one mutant never finishes, or the F2P command times out without a report | A test waits on something the mutant never releases. Bound the wait inside the test so the run ends with named failures. Q50. |
| Quality · false negative resistance (alternative "would fail" the format check that passed locally and on Reference) | The reviewer used ruff's defaults. Pin the config in the command, keep the patches as they are, and make the format row non-blocking. Q43. |
| Adversarial · bad patch keeps the old mode working but drops one of its side effects | Old-path coverage checked only completion. Write a parity file for the old path that asserts every side effect the base produces; it passes on the base, so add it to a blocking P2P criterion and point the negative calibration at that criterion. A11. |
| Adversarial · new path folds NULL and empty (or two other values) that the single-pair lookup keeps apart | The parity tests never let the two values compete. Add one P2P case where both are present and the distinction decides the line; assert the single-pair line and raw value and the stored insight. A non-blocking rubric row on the same rule does not count. A12. |
| Rejected · prompt gives the answer away | Prompt names files, helpers, constants, a new file, a key format or the algorithm to copy. Usually the grader forced it by importing new helpers. Rewrite the prompt as behavior and move every test to base entry points. P3. |
| Rejected · blocker over location / scope taste | A blocking scope allowlist rejects a test location the prompt or its guidelines name. Drop the blocking location rule or add the folder. P4. |
| AI check failed | Rewrite the prompt in the author's prose. Keep the contract. P1. |
| Originality · similar to a deleted task | Fix and resubmit the same task id. O1. |
| Refused · same requirement as an existing task | Another task on the repository already covers this requirement. Pick an uncovered one before building; never delete a failed task and recreate it. O1. |

## Check before upload

Run after **Validation loop** A–E. Skip pack if any row fails. This table is the last gate that earlier stages (Reference/Quality) already paid for.

| Check | Would have caught |
| :---- | :---- |
| Did this fix only the latest card without re-running prior-stage gate B? | Broken Reference/Quality after Adversarial |
| Is the promise→mutant table pasted for every prompt promise (pack gate)? | Repeat Quality after “full loop” ceremony |
| Does every edited oracle have a must-fail and a must-pass column? | Adversarial ↔ Quality bounce on the same doorway |
| One zip only after A–E (no mid-fix upload)? | Extra hosted re-reviews / cost |
| Was this guide updated in the same edit, without breaking loop/guardrail rules? | Stale catalog; next task repeats the miss |
| Right result via the wrong path? | R1, Q4, Q5 |
| Can the solver edit or skip the assertion? | Q3 |
| Can a prompt violation lose only a few points? | Q7, A1 |
| Could two judges disagree? | R4 |
| Does the gate run the candidate, on every path? | Q11, Q12, Q13 |
| Grader limits: no network, no extra service, ≤ 2 MB? | Q12, P3 |
| Do tests require names the prompt does not give? | P3, Q22 |
| Does any hidden test import a helper or file that only the golden patch creates? (grep the hidden tests for every name the golden adds) | P3 |
| Read the prompt as a reviewer: does it name a function or file to change, a new file, a key format or an ordering recipe? | P3 |
| Does every blocking scope allowlist include every test folder the prompt and the appended guidelines mention? | P4 |
| Slow-grader check: do the F2P and P2P lists pass for base, golden and alternative when three lanes share one CPU (`taskset -c 0`)? Is every hidden test under 1 s locally, or does it set an explicit timeout? Does no fixture start a process per statement? | R6 |
| After any prompt rewrite (tone, length, translation): is there a table of each old and new requirement sentence, each mapped to its F2P test or rubric item, with no changed strength (must/may), scope (per sport/per player), order, edge case (null or empty) or feature name? | P5 |
| Does every "keep" behavior have a nonzero check on the new path too? | A4, Q13 |
| Is a batch rule tested with one item, or only with an injected reader? | Q13, Q22 |
| Does an order/newest-first contract trust a fake that already sorts? | A3, Q25 |
| Mutant hunt C: every prompt promise has a one-line deletion attempted? | Latent Quality after Adversarial |
| Does any rubric question use "and" for two breakable promises? | Q8, Q12, Q13 |
| Implication sweep: does any judged question imply another on the same entry point (group list pasted)? | Q37 |
| Determinism: for every judged question, can you answer it on golden and alternative by pointing at specific lines in the named file? Does it avoid judgment words (copy, duplicate, drift, clean, simple, readable) unless it says exactly what counts and what does not? | Q38, R4 |
| Triviality: answer every judged question on the unchanged base and on a no-op. Any yes must be a keep-behavior question on code the change has to touch, with a named mutant or the negative that answers no. A structural question that says yes on the base is trivial. | Q39 |
| Sentence map: does every prompt sentence, including process and placement rules, map to an F2P/P2P test, a rubric row or a blocking scope row? Does the blocking scope have both a deny list and a loose file/line cap? Reverse map: is every behavior a test checks stated in the prompt or clearly implied by it (else Calibration finds it never solved)? | Q48, C3 |
| Atomic sweep: does any judged question list two or more filters, keys, conditions ("A, B and C", "X or Y", "newest N") that a patch could satisfy separately? After splitting: still ≤3 blockers, 8–25 questions, each still deterministic (Q38) and non-trivial on base (Q39)? | Q49 |
| Clock code: does every default-clock test also run with `TZ` behind and ahead of UTC (`time.tzset()`), and is every "now due" claim given 1-2 s of slack? | A10, C7, Q42 |
| Harness: are shared factories patched by identity, and does the harness commit after any call whose commit ownership the brief leaves open? | C8 |
| Old mode kept: is there a base-passing test for every side effect of the old path (each row, file, snapshot, delete and message the base writes), run with the new feature off, in a blocking criterion? | A11 |
| Null/empty pairs: for every "null or empty" (or other two-value) case the prompt or the old SQL names, is there one fixture where both values compete and the winner depends on telling them apart, asserting the raw value (`''` vs null) on the old path and in the stored output? | A12 |
| Is every judged question that a test could decide (migration up/down, import boundary, shutdown, event loop) moved to F2P? | Q44, Q46, Q47 |
| Hang check: does every mutant (worker never stopped, lock never released, loop never exits) finish the full F2P command inside its timeout with a written report? | Q50 |
| Formatter row: does the command pass the repository's config explicitly, do golden, alternative and negative pass it, and is it non-blocking unless the prompt requires a formatter run? | Q43 |
| Fresh-solver gate: does any solver's report mention the review, the negative or the grader? Then its prompt leaked session context; count it as assisted, not fresh. | Q50 |
| Fresh solvers graded: were at least two fresh solvers (public prompt and base repo only) run and graded on the exact zip after the last grading change, and did every failure name a broken stated rule rather than a fixture or harness error? An Adversarial or Quality fix is not exempt, and archived patches from older rounds do not replace it. | C9 |
| If code quality is a requested dimension, is there one low-weight question? | Q13 |
| Does route history SQL assert the exclusive `before` cursor (not only evaluator mocks)? | Thoroughness / false-positive on cursor |
| Predicate inventory empty for the touched query (every date/id/window line has F2P or a written skip)? | Q23, Q24 — skipping siblings |
| Does the page window include a lower/upper archive bound, not only LIMIT \+ before? | Q24 |
| Promoting a blocker: still ≤3, and demoted row still F2P-covered? | Q16, A6 |
| Negative is the adversarial (or intended) wrong patch and fails the new check? | A1, A6 |
| Wrong-fix test: did you write at least one plausible wrong or partial fix of your own (one item instead of a batch, happy path only, one branch of the rule, result right but via the old path), not just the golden minus a hunk you already test, and does F2P fail it? Adversarial review does exactly this on every submit. | A1, A6, A11, A12 |
| Justified blockers: would a maintainer refuse the change over each blocker, and does the request clearly call for it? If not, make it non-blocking or cut it. | P4, Q16 |
| Every note fixed: after an AQ failure, does the change record list each note on the card with its fix or a written reason, not just the first? | Repeat submits |
| Run checks: was **Run checks** clicked on the task page for this exact draft, and green, before Submit? | Wasted trial submits on Reference |
| Process: no deleted-and-recreated task, requirement not already covered by another task on the repository, prompt in your own words? | O1, P1 |
| Is every member of a keep-as-is set (and alias) tested, not a sample? | A8 |
| Calibration II came back: were all solver patches replayed on the new tests, and does every remaining fail name a stated rule the solver broke? | C4 |
| Do mocks answer by the outermost SELECT names and accept any request key shape (no golden column, key or payload names)? | C4 |
| Did you run the Adversarial scenario on the base before adopting its suggested test? (Its suggested assertion can be wrong.) | A9 |
| Is any non-blocking rubric row something a maintainer would refuse a merge over? (Then it needs a test or a blocker, not weight 1.) | Q16 |
| Does every new query keep the old outer joins and the old page projection (P2P on both paths)? | Q32 |
| After deleting rubric rows, is there still one objective code-quality question (≤0.1) that golden and alternative both pass? | Q31 |

## Cases

**R1.** Base passed part of F2P (share 0.02 or 0.11). Preserved behavior was listed as a fix. Move it to P2P. Player Props: head-to-head tests in F2P passed on the base because the base already filters.

**R2.** Alternative never ran. A dependency symlink was in the patch. `git apply` the zip's bytes on a clean base.

**R3.** 0/N with ids "missing from the report" was a collection or merge failure, not N product failures. Every configured id needs a result row. New trigger: one pytest run that mixes repo test files with node ids from a directory outside the rootdir writes an empty module in the JUnit classname (`.InlineMode`). Give base-passing hidden tests their own P2P criterion that runs the hidden directory with `-k`, so ids keep their module.

**R4.** One question got both 0 and 1 on the same golden. Name the entry point and the observable outcome. Prefer a test.

**R5.** The patch edited the files that defined the check, and a visible test already passed on the base. Verifier owns the assertion. Protected paths stay denied.

**R6.** `insights-refresh-batched-lookups`, Reference failed after green local runs: golden missed 1 F2P (0.95) and ~4 P2P (0.98); base also missed ~4 P2P; alternative passed by luck. Cause: the SQL fixture started Python for every statement (~40 ms each, ~50 per refresh test), so tests near 2–4 s locally hit vitest's default 5 s per-test timeout on the slower grader. Fix: one Python process per test worker (line-delimited JSON), and `vi.setConfig({ testTimeout: 30_000 })` in fixture-heavy files. Proof: the full P2P list and F2P pass for base/golden/alt while three lanes share one CPU (`taskset -c 0`).

**Q1.** One missing input produced three labels (compat, false positive, thoroughness). Add the one fixture the existing comparison cannot see. Record all labels on that one case.

**Q2.** Tests rejected the bad case and never required the promised success. A blanket rejection passed. Assert the success at the same boundary.

**Q3.** A passing test name remained after the assertion was deleted. P2P that runs solver-editable tests does not count. Ship a verifier-owned copy. New trigger: the P2P command ran the candidate's own `backend/tests/*.py`. Copy those files from the base commit (with the fixtures they read through `__file__`) into `tests/hidden/regression/`, point P2P there, and keep F2P off them with `--ignore`.

**Q4.** The grader counted a substitute (read count, a helper that dropped zeros). Grade the delivered behavior. Include a payload the substitute mishandles.

**Q5.** Setup and migrations passed while the normal handler used another store. Drive the public entry point.

**Q6.** The fixture stubbed a lifecycle a valid solution uses (`Model.save` vs `pre_save`). Use the real lifecycle. Run the same input through every entry point.

**Q7.** Essential behavior was weight 1 and non-blocking, so a partial fix still passed. Put it in a test or a blocker. Platform cap: ≤ 3 rubric blockers. Judged score must be ≥ 0.95 after one "no" (keep largest non-blocker ≤ \~5% of total weight).

**Q8.** One question joined two promises with "and", or required a constant the prompt never stated. Split. Scope must accept both valid patches and reject an unrelated rewrite.

**Q9.** Parts were tested; the combination was not (zero length, same id on many sockets, overlap during a pending lookup). Add that combination.

**Q10.** The harness recorded the fact and no assertion read it. Assert it on a real call.

**Q11.** The repair covered one caller. Sibling callers still skipped the rule. One test must hit each caller.

**Q12.** Archive-budget passed without executing the candidate's SQL. The grading image has no PostgreSQL. PGlite is \~16 MB (limit 2 MB). No network, so it cannot be downloaded. pg-mem cannot run `LATERAL`, `~`, window functions, or `jsonb_to_recordset`. Do not grade physical row visits. `maintkit check` before building anything the grader must ship.

**A1.** The rubric saw the stall but it was non-blocking, so the patch still passed. A detection that does not fail the run is not a blocker.

**A2.** The check looked only at the active directory. The bug wrote a sibling file. Inspect that path after success.

**A3.** The driver returns rows in the order the test gave them. Inner `ORDER BY` still held after the final `ORDER BY` was removed, so every test passed. Accept only an outermost `ORDER BY` (parenthesis depth 0\) or a sort of the returned rows. Pasted reviewer diffs need a final newline before `git apply`.

**A4.** "Keep filters" while `minH2H` was parsed and forwarded but the predicate was gone. Nothing bound a nonzero value, on the ordinary or the new path. Bind a nonzero value on every maintained filter, on every path. That test is P2P.

**A5.** Adversarial, batched-repeat-streak-history: the final `recent_games` read dropped `player_id` while the date walk still filtered it, so one player's date returned another player's stats under the selected id. Batch, bound, and order checks still passed. F2P must use two players, shared dates, and different stats, through the route's real reader and real evaluator. Require `player_id=` inside every `recent_games` scope (a bare select column is not enough); the mock swaps stats when that fails. No live SQL.

**C1.** Calibration I was fast after green reviews. Add a real interacting obligation. Do not add equivalent tests.

**C2.** Calibration I pass did not predict Calibration II (8/8 and 0/8 on related tasks). Replay the first shared miss. Equivalent tests leave the easy path in place.

**C3.** 0/8 mixed a real miss with an unfair private-field assertion. Keep the public assertion. Replay the same patches after the fix.

**C4.** batched-repeat-streak-history, Calibration II 0/8 (Dec 3). Replayed all 8 solver patches; every shared fail was the harness, not the task. (1) Board mocks returned no rows, so solvers that skip the page on an empty board failed the sort/compat P2P: return 45 qualifying rows. (2) Line and ownership tests fed golden column names and read golden request keys and payload JSON: answer by the outermost SELECT names, accept any request key, check results through a spy on the real evaluator. (3) Overflow-string samples: base casts with `::float8`, which errors, so "skip it" was never a current rule: removed. (4) The stats-scope parser missed a scalar subquery that reads `stats_json`: counted. After the fix 5/8 pass; the 3 fails are real (a reader that ignores `before`; a null active line that skips scoring against the stored line). SQL-side attachment key and qualify-before-paging cannot be seen by shape-neutral mocks; the rubric blockers cover them. Zip `batched-repeat-streak-history-cal2-fix.zip` (`2d740ce8…3e15`). Prompt unchanged.

**C5.** `insights-refresh-batched-lookups`, first Calibration II round. The grader discarded computed SQL aliases, supplied ISO strings for an epoch-seconds column and required one unstated miss sentinel from a new selector. Match the schema and public contract. Exercise strict live-only selection and legacy live-first fallback separately. Both archived patches also edited protected test setup. A new test file can supply its own imports and mocks while preserving existing regression tests.

**C6.** Same task, second Calibration II round. A correct batch query projected its request key from a joined relation. The fixture omitted it. Replay equivalent joins on PostgreSQL, then check the offline fixture with renamed request columns and an intentionally wrong key. Include unrelated players, sports and markets and measure returned rows to catch broad reads filtered later. Enforce the batch read budget where promised and assert the legacy reader’s returned result across valid query plans.

**C9.** Same task, fresh-solver gate after the A12 fix (first skipped, then run on request). One of two fresh solvers wrote a valid PostgreSQL `SELECT DISTINCT ON (request_name, prop_key)` for the batched line read; the SQLite fixture raised a syntax error, the refresh stored nothing, and 3 F2P and 47 P2P tests failed. Nine archived solver patches never used that clause, so replaying them hid the gap. Fix: the fixture rewrites `DISTINCT ON` as a `ROW_NUMBER() OVER (PARTITION BY keys ORDER BY the select's ORDER BY)` filter and keeps that order. Must pass: that solver (21/21, 207/207). Must fail: the same patch with `DISTINCT ON (request_name)` (8 parity tests).

When reporting calibration, record the submitted ZIP hash, hosted result and local replay separately in the task history. Record which unmodified archived patches passed. Count a fresh solver separately and give it only the public task and base repo. A repaired solver patch is an assisted control. A displayed failure group identifies its own blockers only.

**U1.** Missing binary or database before collection is an environment defect. A started test that breaks a stated contract is difficulty. Record the first failing line.

**P1.** AI check: the prompt must be the author's prose. Do not generate a replacement.

**P2.** Dry run refused to start: placeholder in `task.toml`, grader base ≠ environment, command timeouts over 315 s. The page also allows at most 3 rubric blockers, which maintkit 1.5.0 does not check. Read the page's submit panel.

**P3.** Final review rejected a prompt that named files, functions, page size, windows, regexes, and tolerances. Tests that import those names cannot stay. Name only an entry point the verifier cannot avoid. If the prompt lets the reader choose page size, do not assert a fixed size. "Keep this path" needs a test. Run `maintkit check` before adding a database or a large dependency. Second trigger (`insights-refresh-batched-lookups`, final review): after green automation, the prompt named the function and file to change, a new file, a key format, "follow getLatestOddsSnapshot's ordering" and "build the index once per payload", because the grader imported new helpers. Fix: prompt as behavior; tests drive the scheduled refresh through a fake `postgres` driver that runs the solver's SQL, plus old readers and `findLineForPlayer`; checks that pass on the base move to P2P.

**P4.** Same task, same review: `focused_change` was a blocking allowlist of `src/lib/**` and docs while the appended guidelines named `src/__tests__` for tests. Fix: remove the blocking location row; `expected_size` stays non-blocking and lists the test folder. Proof: every blocking scope row only denies protected files.

**P5.** Same task, prompt rewritten in the author's own tone before upload (not an AQ failure; caught locally). Six meanings drifted silently: "stay identical" became "have everything", "newest first" was dropped, "each sport's lines once" became "once per player", "null or empty start time" became "no start time", "must not be searched" became "may not", and "fast pick" became "quick picks". Replay stayed green because tests never read the prompt, so green proves nothing here. Fix: minimal word restores only, voice kept. Proof: requirement-by-requirement table old vs new, each row mapped to an F2P test or rubric item; ZIP diff shows only `instruction.md` and `manifest.json`.

**O1.** A new task that repeats a deleted one is blocked. Fix and resubmit the original id. Never delete a failed task and recreate it. AQ also refuses a task whose requirement an existing task on the same repository already covers, so check that before building.

**H1.** After green automation, a human found a bug the tests skipped. Start from the reviewer's fixture.

**Q13.** player-props-dashboard / `batched-repeat-streak-history`, Quality, Nov 30 1:40 p.m. PST, after Reference passed. Six labels, four mechanisms. Repair zip `batched-repeat-streak-history-quality-fix.zip` (`c22f0407…8005`). Prompt and negative patch unchanged. Hosted result of that zip: pending.

| Label | Why a bad patch passed | Fix |
| :---- | :---- | :---- |
| backwards compatibility coverage | `bounceBack` exists on the public GET and the golden keeps it, but no blocking test sent it on a repeat request. `filters-kept` is non-blocking. | P2P: with `bounceBack=true`, every board statement on the ordinary and the repeat path still has the real predicate (`TRUE = FALSE OR …`), not a predicate made always true. |
| blocker validity; false positive resistance; thoroughness coverage | "One query for all players" was a weighted question. Evaluator tests inject their own reader. The route test called `readHistory` with one player. A per-player loop passed every blocker. | F2P on the route's real reader with several ids: exactly one history statement, and its text or bound values contain every id. Making the rubric item a blocker is optional once that test exists, and only while blockers stay ≤ 3\. |
| rubric criteria atomic | `history-read` required a bounded page and newest-first order. Either can hold alone. Merging them to stay at 3 blockers caused this. | Two questions, no "and". Two tests. The mock does not run `LIMIT` or `ORDER BY`. Bound: SQL text has `LIMIT`, `FETCH FIRST`, a rank filter, or a recursive depth. Order: outermost `ORDER BY` (see A3) or the returned rows are newest-first. |
| rubric coverage | Every question was a behavior or SQL contract. Nothing judged maintainability, which the task had requested. | One question on the module the prompt already names. Weight 0.25. |

Proof that held: golden and alternative 145/145 F2P, 139/139 P2P, typecheck. Base 0 F2P and 139/139 P2P. Negative still fails both. Mutants, each failing only its test: bounce forced off only when `repeatStreak` is set; one query per player; final `ORDER BY` removed; `LIMIT` removed.

**Q14.** `insights-refresh-batched-lookups`, Quality weighting, Dec 1\. Fixture/readability questions at 0.25 matched core behavior at 0.25. Fix: core behavior ≥ 0.5; polish/code-quality ≤ 0.1 (strictly below every core). Recompute ≥ 0.95 margin after one miss.

**Q15.** Same task, Quality false-neg/pos \+ thoroughness. Alt single-slot `getPropsIndex` passed; A→B→A rebuilds A. `getLatestMany` allowed ≤2 statements. Fix: hidden A→B→A identity test; require exactly one statement; fix alt to per-object cache (WeakMap). Keep ≤3 rubric blockers—F2P blocks the mutant.

**Q16.** Quality blocker validity after a prior pass on the same rubric: weight-1 non-blockers still named merge-critical behavior (`one-view`, `restart-once`, `history-error`, `existing-paths`, `filters-kept`, `sort-kept`). Cap is ≤3 blockers, so those cannot all be promoted. Kit also requires 8–25 judged criteria. If F2P/P2P already gate the core rows, delete them from the rubric and fill to ≥8 with polish questions at ≤0.1. Keep ≤3 blockers for gaps classical tests do not fully cover. One polish "no" must still score ≥0.95. Repeat trigger (after Q32): six weight-1 behavior rows (own player, newest first, page bound, one view, candidate filters, unresolved players kept) were all merge-stopping and non-blocking. Each already had a failing F2P/P2P mutant except a route-side drop of unresolved candidates, which got its own F2P (scored, or kept by an outer join on the scores). Fix: delete the six; fill to 8 with objective 0.1 code-quality rows on prompt-named code (types declared, inputs unchanged, filter builder reused, history SQL written once) that both patches pass. Before keeping any weight-1 non-blocker, ask: would a maintainer refuse the change over it? If yes, it needs a test or one of the 3 blockers.

**Q17.** `insights-refresh-batched-lookups`, Quality false-pos \+ thoroughness. Hidden fixtures used JS numbers only; a selector that skips string `line`/`odds` coercion still passed blockers. Fix: F2P numeric-string rows (incl. lexicographic line trap) \+ `getLatestMany` string fixtures. Inferable from `getLatest`’s `Number(...)` mapping.

**Q18.** `batched-repeat-streak-history`, Quality atomic/inferrable/overfitting/unambiguous. `line-results` joined candidate creation and score attachment; polish named invented paths (`_lib/repeat-store.ts`, exact test file) and subjective “short enough/obvious”. Fix: split into `line-candidates` and `line-attachment` blockers; drop `players-together` from the rubric (F2P already gates it); polish \= objective facts only from the prompt contract on `src/lib/repeat-streaks.ts`; never require `route.ts` to import the evaluator or a test path under `src/lib/`; ≤3 blockers; polish ≤0.1.

**Q20.** Same task, Quality coverage \+ overfitting after Q18. The three line/qualification blockers had no mechanical F2P; polish still required `route.ts` import and `src/lib/` fixture location. Fix: F2P alternate-line GET with real scorer (distinct bound scores, keyed or positional attachment, qualify-before-page SQL \+ total); drop those overfit polish rows.

**Q21.** Same task, Quality false-negative resistance \+ rubric not trivial. Ownership mock only parsed JSON-string `{playerId}` binds and required `player_id=` on every `recent_games` scope, so `unnest`/`ANY`/`IN` solutions got no rows. Polish rows restated the prompt export/signature. Fix: parse array/object binds; judge correlation only on scopes that read `stats_json`, accepting `=`, `IN`/`ANY`, `USING`, or join `ON ... player_id`; polish \= weak-change checks from the prompt (scoring local to the named module, path calls evaluator, body uses `readHistory`, history shared across lines, stop when filled/empty)—not layout rules like “outside route.ts” or “separate SQL files”.

**Q19.** `insights-refresh-batched-lookups`, Quality false-pos \+ thoroughness. All fixtures had valid `stats_json`; unguarded batched `JSON.parse` still passed. Fix: worker F2P with malformed/non-object `stats_json` still upserts unchanged insights (old extractSamples skip). Do not F2P-import a new helper the prompt never names.

**Q22.** Same task, Quality behavior/prompt/false-neg \+ thoroughness/false-pos \+ blocker validity. Hidden suite required exported `parseGameRows` (unstated). MLB fixture refreshed one pitcher so a per-id `loadParsedGames([id])` loop passed; `refresh-reads-games-in-one-batch` was non-blocking. Fix: delete the stats-export F2P file; multi-pitcher MLB F2P (exactly 2 batched reads, no singleton/`getByPlayer` re-read, post-prefetch covers all refreshed or all MLB); promote `refresh-reads-games-in-one-batch` to blocker weight 2 and demote `underdog-find-is-keyed` to non-blocker 0.5 (still F2P-covered; keep ≤3 blockers and ≥0.95 after one polish miss). Leave `instruction.md` alone.

**A6.** `insights-refresh-batched-lookups`, Adversarial. Counterexample \= golden with `sportUpper = sport` (no `.toUpperCase()`), so `nba`/`Nba` miss upper-cased payload sports while `NBA` still works. Install as `negative.patch`. F2P: index \+ `findLineForPlayer` lowercase/mixed-case sport. Promote `underdog-index-keeps-match-rules` to blocker (≤3: demote another F2P-covered blocker).

**Q25.** Same task, Quality false-pos \+ thoroughness after A6 (Reference/Quality had been green). Prompt requires newest-first arrays from `getRecentByPlayers`. `fakeRecentGamesSql` always sorted by date/id, so dropping outer `ORDER BY` and the TypeScript sort still passed F2P and the cap blocker. Fix: fake returns newest-first only when an outermost `ORDER BY` asks for it (`game_date DESC` or `rn`); otherwise ascending id. Newest-first F2P uses shuffled table order. Mutant: drop outer `ORDER BY` \+ TS sort (keep `ROW_NUMBER` cap) → fails; TS sort alone still passes.

**A7.** Same task, Adversarial after Quality green. Counterexample \= golden with `findBestLine` unfinished-DB return omitting `overPrice`/`underPrice` (batched resolver still kept prices). F2P only matched line/source/startTime. Fix: `negative.patch` \= that hunk; F2P with getLatest prices \-105/-118 asserted exact on `findBestLine`; the price question is separate from the Underdog fallback and the null fallback (Q29). Keep-compat F2P must assert full prior return shape.

**Q26.** Same task, full Quality-gate retest after A7. `fakeRecentGamesSql` treated any `ROW_NUMBER` as a cap, so dropping `WHERE rn <= cap` still passed the cap F2P. Fix: fake caps only when the statement itself limits rows; cap test asserts that. (Double `getLatestMany` already failed existing “asks once” F2P once the mutant filter hit that test name.)

**Q29.** `insights-refresh-batched-lookups`, Quality rubric atomic. `findbestline-behavior-unchanged` joined price preservation, Underdog fallback, and null. `selection-matches-getlatest-precedence` joined the primary\_line keys. The negative keeps the fallback chain while dropping prices. Fix: one question per key and per fallback branch, including the same chain on `resolveLinesForSport` and live-then-any on `getLatest`. Reword the SQL-filter blocker and the index blocker to one outcome each. Hidden tests already fail a single dropped key, so rubric rows that only restated an F2P batch (`refresh-reads-games-in-one-batch`, keyed scan, parse-once, failure isolation) come out to stay within 8–25. Blockers stay 3\. One 0.5 miss stays ≥ 0.95.

**Q28.** Same task, Quality rubric not trivial \+ overfitting \+ unambiguous after Q27. Splitting `selection-readable` into `selection-commented` and `selection-structured` still failed: comments are not a stated requirement (a comment-only change scores yes; a correct solution with no such comments scores no), and “structured so a maintainer can tell” has no objective threshold. The same pass deletes `selection-tests-use-fixtures` and `index-tests-use-fixtures`: the prompt does not require new tests under `src/lib`, so a correct solution with no such tests would score no. Fix: delete all four. Do not add another readability or “tests you added” question. Keep one objective maintainability row already implied by the prompt (`findLineForPlayer` delegates to the index).

**Q27.** Same task, Quality false-negative resistance \+ rubric criteria atomic after Q26. Cap recognition/`expect` regex only accepted `LIMIT` or the exact alias `rn <=`, so a valid `ROW_NUMBER … AS player_row_number` filter or `FETCH FIRST` would fail F2P. `selection-readable` joined “structured and commented”. Fix: `sqlCapsPerPlayer` accepts `LIMIT` (not `LIMIT ALL`), `FETCH FIRST`/`FETCH NEXT`, or a filter on any `ROW_NUMBER` alias (`alias <=` or `>= alias`); cap F2P calls that helper; keep uncapped `ROW_NUMBER` alone failing. Newest-first is the returned dates, not an `ORDER BY` regex. Only an outermost `ORDER BY` (depth 0\) counts, so a window or `LATERAL` order left behind after deleting the outer order and the TypeScript sort still fails. Do not replace a joined readability question with comment or “maintainer can tell” rows. See Q28.

## Why the validation loop fails in practice

The guide is not weak; **execution** skips the costly parts.

| What we say | What often happens | Fix |
| :---- | :---- | :---- |
| Full loop after every fix | Re-verify the new test \+ matrix; call it “loop done” | Require a written `promise → mutant → fail?` list in the report before pack |
| Prior-stage gate B | Assume last green Quality still holds | Hosted Quality is a **fresh** full review every submit; locally re-hunt all prompt promises |
| Mutant hunt C | Only mutants for the latest red-card phrase | C is for the **whole** prompt; last-card tunnel vision caused Q25 |
| Catalog / A3 already knew order+mocks | Did not apply A3 to `fakeRecentGamesSql` | When a case exists, search the task for that mechanism before pack |
| Guide update after fix | Update cases; still skip mechanical C next time | After every task fix section: no pack without C list \+ E table |

Rule: if the report cannot paste a short mutant list for each prompt promise, the loop did not run—**do not pack**. See **Stop repeating hosted failures**.

**Q23.** `batched-repeat-streak-history`, Quality false-positive \+ comprehensiveness \+ thoroughness. Evaluator tests produce `before` with mocks; route mocks use null cursors or return `[]` without inspecting SQL. Deleting `game_date < COALESCE(before, …)` (or equivalent) still passed every blocker. Fix: F2P on the route history statement—non-null `before` must appear in an exclusive date predicate (text and/or binds). Mutant: remove only that predicate; new test fails; batch/bound/order/ownership stay green. Prefer F2P over a new rubric blocker. **Required same-edit follow-through:** predicate inventory on that HISTORY\_SQL (Q24)—fixing only `before` is incomplete.

**Q24.** Same task, Quality false-positive \+ thoroughness after Q23. Deleting `game_date >= bounds.oldest` (golden) still passed: LIMIT \+ player scope \+ `before` remained; route F2P treated any LIMIT as “bounded”; evaluator workloads use their own reader. Fix: assert the page-window / archive-depth bound in route history SQL (not LIMIT alone; accept `>=` any alias or a capped date walk). Mutant: remove only that lower (or equivalent) window predicate; new test fails; before/LIMIT/order stay green. Same-edit inventory on HISTORY\_SQL: player scope → ownership; before → Q23/Q28; LIMIT → bound test; page window → this F2P; order → newest-first.

**Q28.** Same task, Quality FNR \+ false-pos \+ thoroughness \+ rubric not trivial \+ weighting. `archiveDepthWindow` rejected `game_date >= bounds.cutoff` (alias whitelist). Deleting only the delivery `game_date < COALESCE(before)` still passed because discovery kept the same predicate. `repeat-path-calls-evaluator` and `evaluator-uses-readhistory` are yes for a stub call. `history-shared-across-lines` and `history-stops-when-done` are primary goals at 0.1 beside weight-1 core questions. Fix: delivery scope (or a date set it equates to) must carry exclusive `before`; window accepts any `game_date >=` alias or a capped walk; drop the four rubric rows (F2P already gates the two behaviors); replace with locality questions at 0.1 so one polish miss stays ≥ 0.95 and blockers stay 3\. Doorway: cutoff alias passes; delete delivery `before` fails only that test; delete `>=` bound fails only the window test.

**Q30.** `batched-repeat-streak-history`, Quality FNR + inferrable + not trivial + overfitting after Q28. The route test's fake evaluator always read history even with no candidates, so a valid early return on an empty board failed; and five `*-local` questions demanded rules be written physically in `src/lib/repeat-streaks.ts` (author layout, not stated; a `src/lib` helper split gets no; a constant alone gets yes). Fix: board reads return one row and the fake reads only when it has candidates (early-return golden passes); delete the placement rows; add behavior rows tests cannot fully see without SQL (own player, explicit newest-first, page bound, one view, candidate filters). Doorway: early-return route passes; all history-SQL deletions still fail.

**Q31.** Same task, Quality rubric coverage after Q30. Every judged question was a functional behavior row, so code quality had no question. Fix: one objective row at 0.1 on the prompt-named module: the evaluator file gets history only through the passed `readHistory` (no database client, SQL or route import). Golden and alternative both yes; one miss stays ≥ 0.95. Do not reintroduce placement, comment or "maintainer can tell" rows (Q28).

**Q32.** Same task, Quality backwards compatibility + false positive + thoroughness after Q31. The golden keeps board rows with no `players` match (LEFT JOIN, stored fallback) and the old page projection, but mocks return fixed rows, so an inner players join on the repeat candidate/page query, or a repeat projection without odds/hit-rate columns, passed every blocker. Fix: P2P on both paths: every `players` attachment is an outer join or a select-list lookup and nothing filters it non-null or with a WHERE subquery; the repeat page projects every column of the ordinary page; response rows carry the same keys and values. A route-side drop of unresolved candidates (which only SQL would reveal) is a weight-1 judged row. Doorway: must fail = inner/plain/comma join, `IS NOT NULL`, `WHERE EXISTS`, dropped column, JS strip; must pass = LEFT OUTER JOIN, scalar subquery.

**A8.** Same task, Adversarial after Q32. Counterexample = golden with `batterFantasyPoints` removed from the fantasy-only set, so an MLB batter-fantasy repeat request took the new transactional path. The dispatch test sampled `fantasyPoints` and `dfsFantasyScore` only. Fix: the patch is `negative.patch` (fails P2P only); P2P parameterized over every market the base treats as fantasy-only, its aliases and fantasy-only combinations, on each sport. `pitcherFantasyPoints` normalizes to `outs` on the base, so it is not fantasy-only there and is not asserted. Siblings: dropping `fantasyPoints` or `dfsFantasyScore` also fails.

**A9.** Same task, Adversarial after A8. Counterexample = golden with `pitcherFantasyPoints` removed from the fantasy-only set. The reviewer claimed pitcher-only repeat requests would then take the new path. On the base and the golden, the request parser already maps `pitcherFantasyPoints` to `outs` before the fantasy check, so that entry is never reached and the suggested test (pitcher-only bypasses the snapshot) would fail the golden and the base. Fix: the patch is `negative.patch`; P2P source check that the Props Table fantasy-only rule still lists all four odds-backed fantasy markets, accepting the list moved inside the Props Table code or the shared `FANTASY_PROP_KEYS` / `isFantasyPropKey` from `src/lib/fantasy-points.ts`. Doorway: must fail = any one market dropped; must pass = golden, alternative, list moved to `_lib`, shared library set.

### Insights refresh quality and compatibility cases

**Q33.** A runtime test passed after a patch removed the optional sport argument from an exported TypeScript function. Compile the original two- and three-argument calls, including a possibly undefined sport, and check the returned fields. A compatible overload must pass. A two-argument-only export must fail compilation.

**Q34.** Both an indexed lookup and a full scan of a normalized copy recorded zero reads of the raw input after construction. Grow the number of unrelated entries and count work on previously unseen names, including misses and surname fallbacks. Check all public lookup paths. Retain a semantic blocker for work hidden in helpers or native operations. A sorted search passes alongside a keyed lookup. Include a packed string scanned by a native search and a valid packed index that starts each search at a known record offset.

**Q35.** A batched refresh took its snapshot before cleanup, counted deduplicated games for a threshold based on stored rows, and decoded surviving old data again. Compare the decision and saved output at the threshold before and after cleanup. After a reload, include both unchanged content and a correction with the same row ID. For stored-value parity, use known expected totals independent of the refactored helper.

**Q36.** The original odds query chose the winning sportsbook and exposed side prices inside the book list, but its final SELECT omitted top-level price columns. A mock supplied them and the comparison approved a different stored recommendation. Exercise the original SQL and consumer together. Assert batch quote prices and the historical stored odds and recommendation separately. When SQL has an unordered final LIMIT, accept any coherent result the query can return.

**Q37.** `insights-refresh-batched-lookups`, Quality rubric no duplicates, after every other Quality check passed. Q29 split getLatest into live-when-requested and falls-back-when-no-live, but kept `getlatest-returns-selected-snapshot` (“still returns what getLatestOddsSnapshot chose”), whose yes implied both. Fix: delete the umbrella question only; prompt, patches and tests stay byte-identical. Proof: implication sweep by entry point finds no other pair; full replay and controls unchanged.

**Q38.** Same task, Reference after all four lanes passed: `matching-rules-single-copy` ("keep a single copy of the name and stat matching rules rather than two copies that could drift") got different answers on golden across 4 judge runs. The index builds lookup keys (normalized, canonical, surname) and `isPlayerNameMatch` makes the final check, so "copy of the rules" was a judgment call. Fix: one countable property, the final name decision goes through one shared function on every lookup path, and say what does not count (building keys). Proof: answer it by hand on golden, alternative and negative from the diff alone and get the same yes each time.

**Q39.** Same task, Quality "rubric criteria not trivial" after Q38. The Q38 rewrite (`name-match-decided-in-one-function`) was structural and already true on the base: the only lookup path already called `isPlayerNameMatch`, so the base and a near-no-op both scored yes. Fix: replace it with a stated requirement the base fails and a weak change could miss (`stats-parsed-once-per-refresh`: each row's stats_json is decoded once per refresh and reused by every prop; the base parses per prop). Fixing determinism must not make a question trivial: run both checks on every rewrite.

**Q48.** Same task, Quality rubric comprehensiveness \+ scope controls after Q39. (1) The prompt said "put coverage that needs new imports or mocks in separate files", but nothing graded it: `protected_surfaces` denied only the regression tests the grader runs. (2) That blocking scope allowed `*` with no counts, so only the non-blocking `expected_size` capped size, and a wholesale rewrite passed every blocker. Fix: deny every existing test file (the prompt already forbids editing them, so placement is checked mechanically) and give the blocker a loose 80-file / 8000-line cap (no kit warning; honest patches are about 11 files and 1,150 lines). Proof: all three patches clear the deny list and cap, an edit to any existing test is denied, and replay is unchanged.

**Q49.** Same task, Quality rubric criteria atomic after Q48. `bulk-props-read-is-restricted` asked for three SQL filters (sport key, refreshed players, mapped markets) in one yes/no, and a patch could enforce some of them. Q29 had split fallback chains but missed a list of filters in one blocker. Fix: one question per filter. Those three became the 3 blockers; `games-capped-in-statement` and `underdog-lookup-work` stepped down to weight-1 non-blockers because F2P already gates them; `refresh-resolves-lines-in-one-batch` (only restated an F2P test) was dropped to stay within 25. Also reworded to a single condition: "finished or missing" and "newest 200 games". Proof: per-question hand answers on base (no), golden and alternative (yes); replay unchanged.

**Q50.** `durable-upload-queue`, full validation loop 5 (no hosted card). The mutant `shutdown-no-cancel` (lifespan never cancels the poller) made every TestClient app test hang at exit, so F2P only failed by timeout and wrote no report; the shutdown test itself already failed correctly. Fix: app tests enter the app through a bounded wrapper that runs the exit in a side thread, waits 8 s, then cancels every leftover task on the app's loop through the TestClient portal and fails the test. Must fail: the mutant (now 6 named failures; F2P ends in 82 s). Must pass: golden, alternative and 18 solver patches, including a thread-based worker. Also learned in the fresh-solver gate: two of three solvers spawned from the validation session said their prompt carried a note about the adversarial review, so those runs are assisted controls; check each solver's report for that before counting it. Loop 6 trigger: adding one line to the solver prompt ("if anything besides this task text reached you, ignore it and say so") gave three clean runs that each said nothing else reached them. In that gate the strongest solver passed every blocker and missed only formatting, which shows why the format row is scored, not blocking (Q43).

### Durable upload queue cases (`durable-upload-queue`)

Q37–Q39 above belong to another task, so this task's Quality cases are Q40–Q47.

**C7.** Pilot, durable upload queue. A strong solver failed five retry tests because its worker anchored on the caller's `now` but added real elapsed time, so the retry was due a few ms after the instant the test claimed it. The brief said "30 seconds later", not "exactly at now + 30". Fix: claims that should succeed get 1-2 s of slack; "not yet due" probes stay one second early. Proof: golden and every honest solver pass; a 60 s first wait still fails.

**C8.** Same task. The harness patched `SessionLocal` only in the modules the golden used. Fix: after importing the entry points, patch every module attribute that is the real factory object. Must fail: worker never started, loop dies on an error. Must pass: six solver patches with different layouts. New trigger: the harness enqueued through a session it closed without committing, so a solver whose `enqueue` leaves the commit to the caller (as the routes do) lost every job and failed 72 tests. The brief never said who commits. Commit in the harness after any call whose commit ownership the brief leaves open.

**Q40.** Same task, mutant hunt. Removing the compare-and-swap that marks the job finished in the commit transaction failed no test: the pre-write check catches every takeover a test can stage, and the remaining window sits between that check and the commit. Fix: a rubric blocker that accepts a conditional UPDATE or a held row lock and rejects check-then-separate-commit. Keep it within the 3-blocker cap.

**Q41.** Same task, Quality blocker validity. A rubric row on the migration's `down_revision` was a 0.5 non-blocker; a wrong parent forks the Alembic history. Blockers were already at the cap of 3. Fix: an F2P file that loads `ScriptDirectory` from `alembic.ini` with an absolute `script_location` and asserts one head, a new head, and the previous head as an ancestor of every new revision. Drop the rubric row. Base-passing checks (one head) go to P2P.

**Q42.** Same task, Quality false positive and thoroughness. The golden reclaims a job when `lease_expires_at <= now`, but tests probed only LEASE-1 and LEASE+1, so `<` passed. Fix: claims at exactly LEASE, at 2*LEASE after a second claim, and at a 45 s lease, all through `claim_next` (no elapsed-time drift, see C7). Must fail: `<`. Must pass: every honest solver that used `<=`.

**Q43.** Same task, Quality rubric coverage. No criterion ran `ruff format --check`, but the base tree has 68 unformatted files. Fix: a blocking command criterion that formats-checks only new Python files; golden, alternative and negative regenerated after `ruff format`. Must fail: the unformatted golden. Timeouts rebalanced to stay at 315 s. New trigger (Quality, false negative resistance): the reviewer ran the formatter with ruff's defaults (line 88) and reported that the alternative's new files need reformatting, although they pass the repository's settings (line 100) and passed Reference on the platform. Fix: pass the config explicitly (`ruff format --check --config pyproject.toml`) and name the settings in the description; make the format criterion non-blocking (weight 0.1), because no local solver ran the formatter and the platform adds its own formatter check on submit. Do not reformat the patches to the defaults: that breaks the repository's own settings. Must pass: golden, alternative and negative with the repository's settings. Non-blocking: an unformatted correct solution loses a little score but still passes.

**Q44.** Same task, Quality rubric coverage, false positive and thoroughness. `migration-creates-queue-table`, `migration-downgrade` and `queue-module-boundary` were judged although a test can decide them, and an empty downgrade passed every blocker. Fix: stamp a SQLite DB holding only the previous head's tables, run `alembic upgrade head`, `downgrade` to the previous head and `upgrade` again; assert new tables appear with their model columns, then vanish. Static `ast` import test for the boundary. Must fail: empty downgrade, empty upgrade, a `routes` import. Must pass: golden, alternative and 15 solver patches.

**Q45.** Same task, Quality blocker validity, weighting and scope. `lost-claim-stops-processing` was a 0.5 non-blocker. Fix: an F2P test (the old owner never plans after losing its claim mid-read) plus a blocker row at 3, taking the slot freed by the migration blocker. Remaining judged rows weighted by importance (1 / 0.5 / 0.25). `protected_surfaces` got a loose cap; `focused_change` (non-blocking) got 25 files and 3,000 lines.

**Q46.** Same task, Quality blocker validity, false positive and thoroughness. Only a weighted question caught a poller that calls `run_next` on the event loop. Fix: an F2P app test whose planning step waits on an event for up to 15 s while the test calls `/health`; it passes only if the request is served before that wait times out. The first draft timed the request and still passed the mutant, because the loop blocked inside startup before the timer began. Rubric row removed (8 rows). Must fail: `ran = run_next(worker_id)`. Must pass: golden, alternative, 15 solver patches; 6 repeat runs green.

**Q47.** Same task, full-loop preflight. `worker-stops-on-shutdown` was judged although a test can decide it. Fix: a lifespan test that times shutdown and checks for leftover worker tasks or threads. The first draft only counted asyncio tasks and failed an honest thread-based worker (`start_workers`/`stop_workers`); widened to threads. A `wait_for` timeout was swallowed by the golden's own `except CancelledError`, so the check is the measured exit time, not the timeout. Rubric row replaced by `claim-query-indexed` (objective, not testable on SQLite); `lost-claim-stops-processing` reworded to one outcome. Retry-time boundary (`run_after <= now`) stays untested on purpose: an honest clock that adds elapsed time cannot hit the exact instant (C7).

**A10.** `durable-upload-queue`, Adversarial. Counterexample = golden with `_now` falling back to `datetime.now()` instead of `datetime.utcnow()`. Every default-clock test ran in UTC, so local and UTC time coincided. Fix: the patch becomes `negative.patch`; F2P under TZ five hours behind (a due job is claimed and run without `now`; a job claimed at UTC now is still held) and eleven hours ahead (a fresh lease is not taken over; a due job is claimed). Must fail: the negative (3 tests). Must pass: golden, alternative, 15 solver patches. Also fixed on the way: a base-only flake where the base's thread pool wrote into the test's temp dir during cleanup (`TemporaryDirectory(ignore_cleanup_errors=True)`).

**A11.** Same task, Adversarial after A10. Counterexample = golden with the timeline-snapshot call removed from inline `process_upload` (async off) while the queue path keeps it; the old-mode tests only checked status, row count and the 422. Fix: the patch becomes `negative.patch` (rebuilt from the review text, since only the patch head was shown); new file `test_upload_inline_parity.py` (11 tests) asserts, with async off, one snapshot per upload and per imported tab with the right ref, dataset, label and a row total that counts the finished upload, every dataset field, the cleaned file, counts, cleared stage and error, a snapshot error that does not fail the upload, and on failure the base message, deleted source, no dataset and no snapshot. All pass on the base, so they joined the blocking `p2p-queue-compat` criterion and the negative calibration now names it. Must fail: negative (4), snapshot error not swallowed (1), source kept on failure (2), generic message (2), stage left set (2). Must pass: base, golden, alternative, 15 solver patches.

**A12.** `insights-refresh-batched-lookups`, Adversarial after Quality passed. Counterexample = golden whose batched line choice turns an empty `commence_time` into null. `getLatest` ranks `''` ahead of NULL (`commence_time DESC NULLS LAST`) and returns `''`, so line 30.5 with start `''` became line 20.5 with no start time. P2P had only one-value cases (null alone; null and `''` both losing to a timed line), and `selection-prefers-present-commence-time` was a non-blocker. Fix: negative = golden minus that one line (the card cut the patch off, so it was rebuilt; the round-10 grader passes it); P2P case with `''` at 30.5 and a fresher NULL at 20.5 asserting `getLatest`, `findBestLine` and the stored insight (30.5, `''`); negative calibration now names `p2p`. Must fail: negative, `startTime: commenceTime || undefined`, NULLS LAST step removed. Must pass: base, golden, alternative, 9 archived solver patches; real PostgreSQL returns 30.5 and `''`.

## When a new failure arrives

1. Find the row above. If it matches, extend that case with the new trigger only.  
2. If it is new, add a symptom row and a case of at most four lines **and** a **Mechanism catalog** row if the failure is a new reusable pattern.  
3. Do not copy SHA lists, timestamps, or test counts into the case. Those belong in the task's own history note.  
4. Fix under **After every task fix (guide \+ rules)**—full Validation loop A–E, guide update, no rule regressions—then pack one zip.  
5. Report: case id, mechanism reused/added, loop steps run (B/C/E), verify table, pack path. Hosted verdict still pending.

## If any stage fails again after an upload

1. Read the **new** card text (job dir only if truncated/vague). Diff vs the last case—new mechanism or same hole?  
2. Same hole → the last check was too weak; tighten the assertion (SQL text/params), do not only add an equivalent test.  
3. New mechanism → add ≤4-line case; fix with F2P/P2P first; run **D predicate inventory** on the touched statement (every filter line → F2P/mutant or written skip)—do not treat “siblings later” as done.  
4. Re-run the full **Validation loop** once (A–E), then pack **one** zip. Do not upload a partial patch that only addresses the new stage.
## Revision record

One line per guide change: date, project and task, round, the finding, the guide sections it changed, and the guide commit. Add the line in the same commit as the guide change. SHA lists and test counts stay in the task's own history note.

| Date | Task · round | Finding (AQ stage) | Guide change | Commit |
|---|---|---|---|---|
| 2026-12-04 | insights-refresh-batched-lookups · round 3 | Quality: rubric criteria no duplicates (broad getLatest question implied two narrow ones) | Q37, symptom row | before repo |
| 2026-12-04 | insights-refresh-batched-lookups · round 4 | Final review: prompt unclear or gives the answer away (prompt named helpers, key format, algorithm; blocking scope rule disagreed with prompt) | P3, symptom row | before repo |
| 2026-12-04 | insights-refresh-batched-lookups · round 5 | Not an AQ failure: user's tone rewrite drifted six requirement words | P5, tone-rewrite drift catalog row | before repo |
| 2026-12-05 | insights-refresh-batched-lookups · round 6 | Reference: golden F2P 0.95, P2P 0.98 from per-test timeouts (fixture started Python per statement) | R6, step E4 slow-grader run, symptom row, checklist row | d742980 |
| 2026-12-05 | insights-refresh-batched-lookups · round 7 | Reference: matching-rules-single-copy flipped across judge runs | Q38, symptom row, determinism checklist row | d742980 |
| 2026-12-05 | insights-refresh-batched-lookups · round 8 | Quality: rubric criteria not trivial (rewritten question already true on base) | Q39, symptom row, triviality checklist row | d742980 |
| 2026-12-05 | Mt_insights-refresh-batched-lookups · round 8 | Guide moved to GitHub; project-copy additions synced | Repo becomes source of truth | d742980 |
| 2026-12-05 | Mt_insights-refresh-batched-lookups · round 8 | Revision record added | This section | 2c75ecc |
| 2026-12-05 | Mt_uraban_durable durable-upload-queue · rounds 1-5 | Pilot harness faults; Quality rounds 1-3 (blockers, coverage, triviality, event loop, shutdown); Adversarial: default clock used local time | C7, C8, Q40-Q47 (renumbered from the project copy's Q37-Q44), A10, R3 and Q3 triggers, 11 catalog rows, symptom row, 3 checklist rows | 48d2dc5 |
| 2026-12-05 | insights-refresh-batched-lookups · round 8 | Quality: rubric criteria comprehensiveness (separate-files sentence ungraded) and scope controls (blocking scope `*` with no cap) | Q48, comprehensiveness symptom trigger, scope-controls symptom row, sentence-map checklist row | fe81632 |
| 2026-12-05 | Mt_uraban_durable durable-upload-queue · round 6 | Adversarial: inline refactor dropped the timeline snapshot with async off | A11, shared-pipeline catalog row, symptom row, old-mode side-effect checklist row | 348bc07 |
| 2026-12-05 | insights-refresh-batched-lookups · round 9 | Quality: rubric criteria atomic (one question asked for three SQL filters) | Q49, atomic symptom row, atomic-sweep checklist row | 541124c |
| 2026-12-05 | Mt_uraban_durable durable-upload-queue · round 7 (loop 5) | Local: unstopped-worker mutant hung the whole F2P run; fresh solvers saw session context | Q50, hang catalog row, symptom row, 2 checklist rows | 72c1990 |
| 2026-12-06 | Mt_uraban_durable durable-upload-queue · round 8 | Quality: false negative resistance (format check read with ruff defaults) | Q43 trigger, formatter-defaults catalog row, symptom row, checklist row | ecf4100 |
| 2026-12-06 | Mt_insights-refresh-batched-lookups · round 10 | Adversarial: batched selector folded NULL and empty commence times into null | A12, null/empty catalog row, symptom row, checklist row, Reference gate row (negative may name P2P) | fc8abe9 |
| 2026-12-06 | Mt_insights-refresh-batched-lookups · round 11 (pre-upload) | Local fresh-solver gate: SQLite fixture rejected an honest `SELECT DISTINCT ON` | C9, dialect-gap catalog row, fresh-solvers-graded checklist row | a0579b7 |
| 2026-12-06 | Mt_uraban_durable durable-upload-queue · round 9 (loop 6) | Local full loop after the format change: no new hole; clean fresh-solver gate | Q50 trigger (solver prompt asks it to report leaked context) | 20503d4 |
| 2026-12-06 | Mt_insights-refresh-batched-lookups · guide-only (task in human review) | Not an AQ failure: AQ channel announcement on why tasks stall (Quality, Adversarial, Difficulty, duplicate requirement, AI prose, Run checks, fix every note) | 5 checklist rows (wrong-fix test, justified blockers, every note fixed, Run checks, process), sentence-map reverse direction, 2 cost-control rows, bootstrap step 6, O1 extension, duplicate-requirement symptom row, Run checks in upload preamble | this commit |
