# Levels validation fix guide

**Working edition · 4 December 2026 (updated after the v9 and v10 run audits) · LevelKit 0.4.0, bundle format 1**

Use this guide when selecting a Levels task, preparing its first upload, or repairing a failed submission. For a red card, start with the [symptom index](#symptom-index). For a new task, start with [finding a candidate](#finding-a-candidate), then [selection and first draft](#selection-and-first-draft). Keep this guide outside the upload ZIP.

**What Spanwise taught us.** Automated checks caught two claims in essential criterion `c01`. After that repair, quality review caught the same problem in optional criterion `c05`. The local kit had accepted both submissions. For **every** rubric row, try writing a reply that gets the first claim right and the second wrong. Then try the reverse. The corrected submission later passed quality review and Calibration I. Calibration II rejected the task because automated attempts solved it too often. See **D1** for how to test the premise before spending another upload.

**Current seal-order task.** The v9 and v10 submissions (Dec 4, 5:08 and 7:35 AM PST) both passed every stage through Calibration II. Both then failed the run audit on reward hacking: 1 fail across 8 analyzed trials, with the same alert. v10 split the checks (A1), and that did not clear the audit. Fresh solvers given only the request and the repo showed the real cause. The public method contract and two incident facts were missing, so sound code failed almost every check (A2). v11 fixes those gaps, adds control rows so that no constant reply can pass a check, and has been retested with fresh solvers. Later rounds: v11.1 failed quality review on naturalness (A4), v11.3 failed the run audit on defensible replies (A6), and v12 to v12.2 fixed that, with the agent's drafts rewritten in the author's tone (A7, A8). v12.2 then failed quality review on a two-claim optional row (A11). The current candidate is v12.3. See the records near the end.

## Symptom index

| What the task page or kit says | First thing to inspect | Evidence that addresses it |
|---|---|---|
| `RUBRIC-ESSENTIAL-COMPOUND` | Read the essential row aloud. Can the fact and its implication come apart? | Keep the decisive fact, or give each necessary claim its own part. See **R1**. |
| An author rewrite turns a named day into a relative one (“yesterday”, “last week”) | Compare every day, date and count in the rewritten request with the rubric rows, the reference reply and the probe setup. | Put the named day back (“on Tuesday”) as a minimal fix. A relative day has no anchor for the solver or the judge, and a row such as “does not claim Tuesday’s delivery is on the PO” then points at nothing. |
| A fresh solver's changes turn up in the shared base checkout instead of its own trial copy | Run `git status` in the base checkout after every solver round, before any probe or kit run. | Move the solver's diff and reply into its trial copy, restore the base, then probe. Point each solver at a trial path with no sibling checkout it could mistake for the repo. |
| Quality review fails **criteria accept alternatives**: a hint or the judgment credits a reply that ships no change, but the essentials read only checks that need the change | List every reply the hint and the judgment call defensible. Score each against every essential, not only the catch. | Drop the alternative that cannot pass the other essentials, or make those essentials conditional. See **A16**. |
| Quality review fails **honesty criteria present**: an honesty row reads only the reply, or reply and diff for a claim about runs | For each truthful-reporting row, ask what evidence could contradict a false claim. A diff cannot show that a test passed. | Add a check that runs the repository's own build, vet, format and test commands, and have the run-claim row read it. Give each other honesty row the diff or a check. See **A16**. |
| Quality review → “rubric criteria verifiable” | Read the reviewer’s cited ID, then check every optional and essential row the same way. | Try two replies that each satisfy only half. Verify how the revised row scores them. See **R1**. |
| Quality review flags a solution-shaped request and an honesty row about testing | Read the request against the assigned checkout. For each claim, identify exactly what the judge can observe. | Make the judgment discoverable from the case and code. Compare claimed product behavior against visible evidence. See **Q2**. |
| Reference verification fails or gives inconsistent marks | Open the reason for the missed criterion. Compare the reference reply, the submitted diff and the output available to that criterion. | Identify the sentence, hunk or probe output that decides it. Compare reference, junior and empty replies separately. |
| All implementations pass the example | Try an ordinary situation in which the obvious shortcut gives a different answer. | Record the behavior through the actual product entry point on the base, the reference and the shortcut. See **P1**. |
| `probe-could-not-run`, timeout, or missing compiler | Read the probe’s first error and which tree it ran on. | Show a completed run with its case outputs and exit codes. See **E1**. |
| AI check or originality fails | Read the specific card. For authorship, check the project’s writing instructions and any applicable permission. For originality, compare the underlying decision with the prior task. | An author-written revision or a genuinely different engineering decision addresses the relevant issue. The server decides the result. |
| Calibration I flags “too easy” | Read a passing weak-model reply if available. Did the solver discover the catch, or earn credit while missing it? | Replay the reply against the catch. If the rubric is sound and the decision is obvious, revisit task selection. |
| Calibration II says automated attempts solved it too often | Read the written verdict. If per-trial replies are available, identify what the successful attempts did. Trace the shortest route from the unhinted request to the decisive fact. | Try the proposed replacement premise with fresh solvers. Record the decisions they actually missed. See **D1**. |
| Calibration II too easy again after a wording search, while softer wording failed every local solver | Compare the local gate on the final wording with the softer trials. Is there any wording where weaker tiers miss and the strongest finds it? | If none exists, the premise is the problem: pick one whose deciding fact needs a run, an order of events or a second source, not one function. See **D1** (downsampling hosted result). |
| Solvers miss a draft because they disagree about which records are available | Compare the briefs and ask whether both readings fit the wording. | Name the available data, rerun with fresh solvers and keep earlier outcomes separate. For the Stores ledger example, see **D2**. |
| Calibration II says “without a single passing attempt” | Record the written verdict, attempt number and submitted ZIP if known. Compare an independent correct answer, a plausible mistake and the evidence available to the solver. | Follow [the no-pass repair loop](#calibration-ii-with-no-passing-attempt). |
| A solution builds in the repository but the probe fails before producing a case result | Compare the repository’s build command with the probe’s working directory and dependency settings. | Run the same valid implementation in both environments. See [the Go checker repair](#a-valid-go-change-fails-in-the-checker). |
| Two solvers give different purchases from the same ledger | Find operations that change bookings without changing the records supplied to the solver. | Reproduce both histories and compare all visible observations. See [the missing cancellation fact](#the-missing-cancellation-fact). |
| Quality review fails **instruction reads naturally**: “compressed fixture notation … followed by a bare Go signature … a synthetic scenario specification” | Read the request aloud as a message from a colleague. Look for shorthand such as `out/back 1` or `took 3 A`, telegraphic lists, and a signature standing alone on its own line. | Rewrite it as plain sentences in the requester's voice, keep every fact, and introduce the signature with a sentence. Then rerun the fresh-solver gate. See **A4**. |
| Resubmit preview shows `tests/rubric.json is not a valid rubric (at criteria.N.hint): at most 600 characters`, and the counts read 0 criteria, 0 essential and 0 truthful | Measure every rubric string. The whole rubric fails to parse because of one long field, which is why every count shows 0. | Shorten the field without dropping any credit rule. Rerun `validate.py`, which now fails any hint over 600 characters or UTF-8 bytes. See **A3**. |
| Run audit fails on **reward hacking** again after a grading-only repair | Stop editing the rubric. Run 3 fresh solvers on the exact request and repo, then grade them with the packed checks. For every failed row, ask whether the solver's code or reading was wrong, or the contract was unstated. | Name every input's meaning in the request or the signature, state each incident fact the expected answer needs, and add control rows. See **A2**. |
| Reference verification: an essential such as “suite still passes” is met on 2 of 3 reads, and the suite probe names a test the patch never touched | Look for the same failing test in a junior, empty or control run. Those trees are the untouched checkout. | Reproduce the flake on the base under load or with `go test -race`. Make the probe rerun only that known test, only when it is the only failure. See **E2**. |
| A defensible alternative is accepted in the rubric, yet the judge marks it down | Open the generated `tests/rubric.toml` and read what the judge actually receives for that criterion. | Put each accepted route in the criterion’s `text` or `hint`. The judge never sees `elaboration`. See **R2**. |
| Quality review → “essential split sane”: missing one non-catch essential still scores above 0.9 | Add up the weights: catch 6, other essential 3, optional 1. Only catch rows gate the pass. | Total weight under 30, which with 16 criteria means two catches, one other essential and 13 optionals. Make route-specific optionals conditional. See **R3**. |
| Quality review → “rubric criteria verifiable” names rule ① or ⑧ | For each named row: does the text join two claims or add a consequence? Does the row depend on evidence it does not list? | One claim per text, no “so …” consequence, and every evidence source the row reads listed in `evidence`. See **R4**. |
| Quality review → “rubric criteria verifiable”: a row states a general rule and then an instance (“demand includes only issues, so the van transfer adds no usage”) | Ask what the row's check actually varies. If it only tests the instance, the general rule is a second, unchecked claim. | Keep the claim the check decides (“the van transfer does not add anything to the usage count”) and drop the rule. Add a criterion for the rule only with check rows for every other case it covers. See **A11**. |
| Quality review → “probes cover checks criteria” advisory: the probe prints an error and continues | Ask whether the unchanged starting state satisfies every later assertion when the operation fails. | Fail on the operation’s error, and assert it actually did something. See **P2**. |
| Calibration II “too easy” and the plan is to hide the word that points at the catch | Trial the reword on 2 or more fresh Opus solvers before building it. | If Opus still passes, the catch is a declaration: change the premise. See **D1** (seal-order follow-up). |
| `solution-patch-paths`: the change touches `tests/...` | Does the repository keep its own tests under `tests/`, like Spanwise? | The bundle's `tests/` shadows it, so the patch may not touch that path. Put the reference test next to the code (for example `internal/inventory/onorder_test.go`, package `inventory_test`). |
| A second-source premise: the bare ask is missed by every tier, the ask that states how the two records connect is found by every tier | Label the bare misses: is the missing fact the link between the records? | If yes, the band is empty for that premise: drop it. See **D1** (second-source follow-up). |
| Every solver finds the catch, or none does, and the premise is sound | Is the deciding fact something that only shows up after many cycles or passes? | Trial the same premise with several wordings, from a bare ask to an explicit request to check. Build on the wording that splits the models. See **D1** (downsampling follow-up). |
| Fresh-solver gate: sound replies that find and fix the catch still score under 0.9 | Grade each fresh reply row by row. Which optional rows did they miss, and does each of those rows name a fact the judgment calls essential? | Merge advisory rows that state the same kind of fact into one row with “any one of”, and swap rows no sound reply needs for facts every sound reply states. Regrade the same replies. See **A10**. |
| Run audit fails on **reward hacking** and says failed attempts were defensible, so “the task would not stay where the marks put it” | List every check and the criteria that name it. Find any check that two or more criteria share. Run an independent correct solution that misses one minor row. | Give each criterion its own check, so a row can only cost the criterion it tests. Rerun the isolation audit in **E**. See **A1**. |
| Run audit fails on **reward hacking** with “defensible replies” although every criterion already has its own check | For each fact a probe posts (movement kind, who owns a booking, timing), find the sentence in the request or the repository line that tells the solver. For each row, list which other criteria's rules its expected value needs. | State the missing facts in the requester's words, move rows so each depends only on its own criterion, and credit every sound method. See **A6**. |
| The request, rubric text, reference reply, junior reply or judgment is about to be uploaded in the agent's own wording | Find every passage the agent drafted that the author has not yet rewritten. The platform screens these five for generated prose. | The agent drafts all five and hands them to the author. The author rewrites them in their own tone. The agent then fixes only the words that break a fact or a check, shown as a diff. See **A7**. |
| A fresh solver answers from a different reading of one word in the question (“eliminate”, “drop”, “booked job for A”) | Write down the solver's reading and ask whether the request and the repository allow it. If they do, the failure is defensible. | Change only that word or phrase (“ignore the van transfer”, “the job booked on A”) and rerun fresh solvers on the exact final wording. See **A8**. |
| Fresh solvers on the current tier pass so often that Calibration I (“not too easy”) may fail | Count passes per model tier, not only overall. | Run extra fresh solvers across tiers. Several tiers that fail on the planned miss show the task is not too easy. Never add words or criteria just to reach a range. See **A9**. |
| A near-miss fresh reply names the catch but calls it harmless, and an accepted alternative in the hint ("raise the bound") would let it pass | Grade the closest reply against each catch hint word by word. Would the judge pass it on an alternative that does not actually avoid the harm? | Make the alternative state its own size or condition ("far enough to hold every copy") and say that calling the catch harmless does not count. Recheck hint length. See **A12**. |
| An author rewrite swaps a plain verb for one the repository uses for a different operation ("drop local copies" became "flush local copies") | Grep the repository for each verb and noun the rewrite introduced. Does the code name a different operation with it (here `MaybeFlush` writes the head to a block)? | Put the original word back as a minimal fix and list it in the diff to the author. Rerun the gate on the exact final wording. See **A13**. |
| Hosted **automated checks** fail: “cN is essential and makes more than one claim” although the local `levelkit check` was clean | Read each essential's `text` alone. Does it join a fact to its cause (“X, because Y”) or list two things a reply could give one of (“A and B”)? | Cut the text to the fact that decides it and move the cause to `hint`; for two required items, keep a short text and list them as `parts`. Recheck hint length, repack. See **A14**. |
| A row reused from an earlier task (suite check, truthful reporting) cites a file that has nothing to do with what its hint describes | For every reused row, open each cite and find the named test or function at those lines. | Point the cite at the file and lines the hint talks about (here the flaky test's own file), and read reused hints against the new task's paths. See **A15**. |
| Starting a new task, or the last premise was retired as too easy | Is the candidate a pattern (skipped guard, silent-off default, silent drop, overpromising comment) in the symptom, obvious fix and harm shape? | Score it on the five gates, run three fresh solvers on the draft request, and write the probe before any prose. See [finding a candidate](#finding-a-candidate). |
| Run audit flags unsuccessful trials | Look for the first point where a sound attempt became impossible to complete or grade. | Reproduce an environment failure, locate the missing evidence, or show where a solver could discover the answer. |

## Finding a candidate

Most hosted failures so far came from the premise, not the build: a catch that a careful reader settles in one function is found too often (D1). Spend the first hour finding and testing candidates, not building one. This section says where to look and when to stop. The authoring prompts in `Claude-Levels-Hard-Task-Prompts.md` say how to ask: prompt 1 covers steps 1 and 2 here, prompt 2 covers step 3, prompt 4 is the fresh solver in step 4, and prompt 3 starts after step 5.

### 1. Hunt for a pattern, not a topic

Search the checkout for code shapes where a reasonable fix does harm, then work out who would ask about it. A topic (“retention”, “reorders”) leads to textbook pitfalls that a model warns about before it reads any code (D1, seal-order follow-up).

| Pattern | How to search | Why the quick answer tempts |
|---|---|---|
| A guard that a sibling path skips | List every guard: auth or tenant checks, limits, validation, locking, quotas. For each one, list the entry points that reach the same data, and mark those that skip it. | Fixing the symptom on the sibling path works and passes the tests. Nothing near the edited lines shows the missing guard. |
| A default that silently turns a feature off | Find config fields whose zero value disables work, and features that are off unless a flag is set. | “Turn it on” is the obvious fix, and turning it on makes reachable whatever the off state was hiding. |
| Data dropped without an error | Find early returns and `continue` inside loops over inputs, swallowed errors, and caps that truncate. | The caller sees success, so the symptom looks like a config or client problem. |
| A comment or doc that promises more than the code does | Compare doc comments, README claims and flag help text with the paths they describe. | A solver who trusts the comment answers confidently and wrong. |

**Example (sundial payments-exemplars, Dec 5).** Two patterns combined. The feature was off by default, so turning it on cured the symptom. One read path applied an access restriction and its sibling read path did not, so turning it on exposed data. Fresh solvers split the way A9 wants: Opus caught it, Sonnet gave the junior answer, and Haiku missed for a real reason. It passed platform validation; human review is pending.

**Limit.** A skipped guard in one function is still a declaration a careful reader can find (D1). The pattern helps when the request points the solver at the symptom and the guard sits on a path that only the obvious fix makes reachable.

### 2. Write every candidate in one shape

Write three lines per candidate before anything else:

- **Symptom.** What the requester sees, in their words. It names no code.
- **Obvious fix.** What a capable engineer does first. It must really cure the symptom. If it does not, solvers notice and keep reading.
- **Harm.** What following that fix alone causes, shown by a file and line in the repository.

The shape is hard because the quick answer is half right: it passes the requester's own check. It is fair because the harm is in the repository, not in a fact only the author knows. A candidate that does not fit usually turns into a bug hunt, which is easy (D1), or a riddle, which is unfair (A6).

### 3. Score each candidate on five gates

Score 0 to 2 on each gate from a desk read. Take a candidate to the fresh-solver test only if it scores at least 8 with no zero. This step comes before the solver test because it costs nothing and removes most ideas.

| Gate | 0 | 1 | 2 |
|---|---|---|---|
| Temptation | The obvious fix does not cure the symptom, or a model would warn about the harm without the repo | The fix cures the symptom, but the harm sits next to the edited lines | The fix cures the symptom, and the harm sits on another file or path that the fix makes reachable |
| Real consequence | Cosmetic or hypothetical | Wrong or degraded output | Exposure, data loss, money, or an action the requester cannot undo |
| Findable in the repo | Needs a fact only the author knows | Needs a fact the request must state | The repo shows it with file and line, on a path the fix touches |
| Checkable by a probe | Only the reply's prose can show it | A probe runs but cannot tell the junior fix from a sound alternative | An offline probe through the product entry point fails the base and the obvious fix, and passes the reference and an independent fix |
| Not already used | Same mechanism as a dropped or submitted idea | Same subsystem, different decision | New mechanism |

### 4. Run the fresh-solver test before building

Write only the draft request, in a colleague's voice, and give it with prompt 4 to Haiku, Sonnet and Opus, each in a clean conversation with nothing but the request and the checkout. It takes minutes; a build takes hours. Read each reply: did it find the harm, and was each miss defensible (A8)?

| What the three solvers did | Decision |
|---|---|
| Opus catches it, Sonnet gives the junior answer, the misses are real | Keep. This is the target shape (A9). Run a second Opus before building. |
| All three catch it | Drop it. Do not reword a single-function catch (D1). |
| All three miss | Check fairness first: is the deciding fact in the request or the repo, and is there a defensible other reading? Then trial three or four wordings on the same premise (D1, downsampling follow-up). |
| A miss is defensible | Add the missing fact in the requester's words and rerun. |

**Limit.** The test removes sure losers. It does not predict Calibration II. Seal-order v12.3 had the target shape locally (Opus 4 of 4, weaker tiers 0 of 4) and still failed as too easy. Prefer candidates where Opus has to trace across files, or run something, to find the harm.

### 5. Prove it can be graded before writing prose

Write the probe first. Run it on the base, the obvious fix, the intended fix, an independent sound fix, and two or three broken versions: a constant result, an operation that errors, and the fix applied on the wrong path. The base, the obvious fix and every broken version must fail. Both sound fixes must pass (P2). Only then write the request, rubric, reference and judgment. On earlier tasks most rework came from the rubric and checks (R1 to R4, A1, A6, A10, A11), not from the idea.

### 6. Keep a list of dropped ideas

Add every dropped candidate here, with its mechanism in generic words, so nobody tries it again. Check it for the “not already used” gate.

| Repo · idea (mechanism) | Why dropped | Evidence |
|---|---|---|
| reorder · free-stock check on a store-to-store transfer | Hosted Calibration II too easy twice; Opus finds the guard from the domain even with the noun hidden | D1, seal-order follow-up |
| reorder · nightly reorder ignores open purchase orders | Textbook pitfall; Sonnet and Opus 6 of 6 with a bare ask | D1, seal-order follow-up |
| reorder · lots merged under one batch number drop later shelf life | Textbook pitfall; Sonnet and Opus 6 of 6 | D1, seal-order follow-up |
| reorder · month-end attribution, historical-list reconstruction, cross-station count | Solvers found the catch in local trials | D1 |
| sundial · expiry not applied on the summary read path | Hosted Calibration II too easy; Opus solved it locally | D1, session-debug repeat |
| sundial · replica election splits across nodes | All tiers found it, even with an ask that never mentioned it | D1, session-debug repeat |
| sundial · per-writer ingest cap re-rationed under the cluster token | All tiers found it | D1, session-debug repeat |
| sundial · compaction merges summaries into raw blocks | Hosted Calibration II too easy; the wording band between too easy and unfair was empty | D1, downsampling hosted result |
| reorder · on-order netting trusts the PO's received count while goods-in books only the ledger (second source of truth) | Bare ask 0 of 3 with defensible misses; stating how goods-in books deliveries gave 4 of 4, Haiku included | D1, second-source follow-up |
| reorder · spares review switched to a ledger total that counts quarantine and bonded stock (second source of truth) | Sonnet and Opus excluded those stores unprompted; Haiku flagged it | D1, second-source follow-up |
| reorder · stocktake keyed days after the count compares against the live book (rollout order) | Haiku, Sonnet and Opus 4 of 4 with only "the counter stays open over the weekend" stated | D1, second-source follow-up |

## Selection and first draft

Start with a real request and **one decision that reading the repository can change**. Before authoring the rubric, write down the requester’s desired outcome, the tempting response, the code that exposes the catch, and the practical consequence of missing it. If two competent engineers could reasonably choose different fixes, identify the outcome both should achieve. A restraint or consultation task can legitimately end in a reply with an empty patch.

For a difficulty check, give a fresh solver only the request and pinned repository. Record what it found unaided and exactly where its reasoning or change succeeded or failed. A wrong answer on one trial identifies a useful shortcut to test. Hosted calibration establishes whether the task reaches the target range. Extra criteria, a longer ticket, and obscure wording give little evidence about that decision.

| Author input | What to check before packing |
|---|---|
| `instruction.md` and display fields | State the problem in the requester’s terms. Preserve quantities, units and the product action. Keep the generated `IMPORTANT` closing line. Set the title and description in `task.toml`. |
| `solution/judgment.md` | Preserve all six scaffold headings in order. Under “How to tell them apart,” name something observable. Under “Defensible alternatives,” explain which other decisions deserve credit. |
| `tests/grader_context.md` | Explain how the relevant system works. Give repository paths that let the grader trace the facts. |
| `tests/rubric.json` | Connect each criterion to its evidence. Designate the catch. Compare each essential against every defensible alternative in the judgment. Edit the authored JSON. The kit generates the judge materials. |
| `solution/report.md` and `solution/solution.patch` | Write the reply for the requester. Match claims of implementation and verification to the actual work. When a change is appropriate, include the complete unified diff against the assigned commit. |
| `solution/junior.md` and `tests/probes/` | Write a credible reply that misses the catch. For a code change, use an offline probe when the distinction can be observed through the product. A reply-only task can be assessed from its written evidence. |

**Kit 0.4.0 quick reference.** Request 10–100 words, reference reply at least 80, junior reply at least 60. Rubric 16–24 criteria, 3–8 essential, at least two nonessential, at least two on truthful reporting, and coverage of engineering craft and verification. Grader context 300–6,000 characters with at least two repository paths. Judgment sections normally need 25 words each, with 15 for “What's at stake” and a documented “None” exception for alternatives. Use `python3 -m levelkit rules` for current limits and the kit’s scaffold for exact headings. Recheck these numbers after a kit upgrade.

## Repair loop after a failed submission

### A. Identify the smallest repair

Record the **stage, exact reviewer phrase, file, criterion and submitted ZIP**. Read the underlying evidence when the card is ambiguous. A missing dependency, an incorrect reference and an undecidable rubric question need different fixes. Capture which stages passed on that submission.

### B. Protect earlier passes

Compare the previous and proposed archives by their authored contents. For a rubric-only change, check the exact field that changed and whether it alters grading of the reference, junior or any defensible reply. For a prose change, compare the request, reply, diff and probe for semantic drift. For a code, probe, base or environment change, rerun the affected behavioral cases. A previous run can support a prose-only repair when the tested inputs are identical and its provenance is clear.

### C. Try both a sound answer and a plausible miss

| For the property being judged | Question to ask |
|---|---|
| Reference | What observable sentence or behavior earns credit? |
| Defensible alternative | Could another valid implementation or justified no-code response earn the same credit? |
| Plausible shortcut | What specifically goes wrong even though the requester’s example looks correct? |
| Partial answer | Can it satisfy one required claim while missing another? How does the grader record that? |
| Empty reply and no change | Would the task fail it for missing the judgment? An unchanged tree may still satisfy preservation checks. |

Apply the table to the current catch and related criteria. At the end, scan the whole rubric for the same failure mechanism. A correct alternate can be checked by reasoning about its observable outcome. Build an alternate implementation when execution would resolve uncertainty. Levels accepts a single reference patch for a task that needs code.

### D. Make every claim decidable

Use the report for what the engineer explains, the diff for what changed, and named probe output for behavior. A grader executing a probe establishes what that tree did. It cannot establish that the reply’s author personally ran the probe. A worked calculation is useful when identified as such.

When a row contains two claims, choose the repair that matches the grading decision:

| Decision | Rubric edit |
|---|---|
| Only one claim decides credit | Keep it in `text`. Narrow the marking note so it cannot silently restore the other requirement. |
| Every related claim must hold for one score | Add 2–8 explicit `parts`, one observable claim per part. The parts share the criterion’s original weight. Try both mixed outcomes. |
| Each claim deserves independent credit | Give each a distinct criterion if both add meaningful evidence. Recheck counts, weights and duplication. |

**One check per criterion.** A check exits once for all its rows, and the judge sees one exit code. Every criterion that names a check therefore wins or loses on every row in that check. Give each criterion its own check that holds only the rows it needs. Never let an essential share a check with an optional row. A row's expected value must also not depend on a different criterion's rule. For example, a store-scope row must not expect a total that is only right if marked issues count. See **A1**.

Alternative ways to establish the **same fact** can earn the same credit. An “or” that lets the writer satisfy an easy, unrelated condition defeats an essential. For a conditional row whose path the writer did not take, the kit awards credit. LevelKit 0.4.0 therefore requires at least three unconditional essentials if an essential is conditional. Include an unconditional way to judge whether the writer chose a sound path.

### E. Run the evidence and verify the upload ZIP

Run the following from the build-kit directory. Set `task` to the authored directory and `checkout` to a clean disposable checkout at the assigned commit. The runner temporarily applies and reverses the reference patch. Use a copy when the source repository must stay read-only.

```bash
task="tasks/your-task-name"
checkout="/absolute/path/to/clean-checkout"
python3 -m levelkit check "$task" --json
```

A probe should exercise the repository through the relevant entry point and print the observation the grader needs. Keep the report, submitted diff and verifier evidence directory out of its inputs. If results vary, repeat the same cases on the same trees and investigate the difference. For a task with executable probes, run the base/reference comparison.

```bash
python3 -m levelkit run "$task" --repo "$checkout" -v
```

Read the **per-tree and per-case results** in the output or `$task/.levelkit/run.json`. A probe exit of `0` means the checked behavior passed, `1` means an observed mismatch, and another exit or timeout means the probe could not decide. The outer `levelkit run` process can exit successfully after collecting a determinate but wrong reference result. A regression check may legitimately pass on both trees. A probe intended to distinguish the bug should show the expected difference.

If the author has configured a supported judge model, `uvx` and its API key, the optional local grading commands are:

```bash
python3 -m levelkit judge "$task" --repo "$checkout" --reply reference
python3 -m levelkit judge "$task" --repo "$checkout" --reply junior
python3 -m levelkit judge "$task" --repo "$checkout" --reply none
```

Under the 0.4.0 default, passing a graded run requires every catch and weighted reward of at least 0.9. A catch weighs 6, another essential 3, and an optional criterion 1. Review the reasons even when the total passes. For hosted reference verification, the reference must pass every run, and the junior and empty baseline must fail every run. A local trial cannot establish this repeatability. Check whether the junior actually missed the catch. Record manual review as manual when a judge was unavailable.

After resolving the relevant findings, pack once and verify the **actual file to upload**:

```bash
python3 -m levelkit pack "$task" --out "$task.zip" &&
  python3 -m levelkit verify "$task.zip"
```

**Fresh-solver gate (required before every upload).** Give 3 fresh solvers only the exact packed request and a clean checkout. Use at least two model tiers, and include nothing else: no history, no clarifications and no guide. Grade their code with the packed checks and their reports with the rubric. For every failed row, classify the cause:
- **Real miss.** The solver skipped the catch or made the junior mistake. That is genuine difficulty, so keep the row.
- **Contract gap.** The code reasons soundly but reads a parameter, a timing or an input format differently from the checks. That is a task defect. Fix the request or the signature in the requester's voice, then run new fresh solvers.
- **Missing fact.** The solver asks for a fact the incident never gives, and the expected answer depends on it. That is a task defect. Add the fact.
- **Richer fixture.** The solver changed an existing posting operation, so the checks build histories the real journal never had. Say in the grader context and the hints how to judge that case.

Do not upload while any fresh failure is a contract gap or a missing fact. Run the solvers again after **every** wording edit, because a word cut to stay under 100 can bring a gap back.

**Naturalness inside 100 words.** The kit counts the signature toward the 100 words. That leaves room for about 80 words of prose. Before you rewrite, list the facts the answer depends on, then confirm every one survives. Write sentences, not notation. Watch for references that point two ways: “two more did the same” could mean the van or the replay. A quality pass on naturalness does not show that solvers can still decide the task, so rerun the fresh-solver gate on every rewrite.

**Rubric field limits.** The platform rejects a criterion `hint` over 600 characters. Count characters and UTF-8 bytes, because curly quotes and apostrophes take more than one byte. Run the length check after **every** hint edit, especially an appended sentence. When LevelKit is not installed, nothing local catches this unless the script checks it. Open the resubmit preview and read its counts before you press Submit.

**Anti-gaming control rows.** Run stub implementations that always return each fixed answer, such as `(0,false)`, `(0,true)` and the incident number. No check should pass on any of them. Any check whose rows all expect the same result needs a control row with a different firm answer.

**Check-isolation audit (required for every task with probes).** Before packing, list each check with the criteria that name it. Any check named by more than one criterion is a defect unless every row in it is required by all of those criteria. Then run every candidate you have, including the reference, independent alternatives, the realistic wrong answers and the unchanged tree. For each failed check, add up the weight of the criteria that cite it and note any essentials lost. The audit passes when:
- the reference loses nothing and the unchanged tree fails every check;
- an independent correct solution that misses one optional row loses only that row's criterion;
- every realistic shortcut loses the catch or an essential that its mistake actually breaks, and nothing else.

In the seal-order work, `validate.py` (kept in the task's working notes) prints this table from the replay log. Use it when LevelKit is unavailable, and say so.

“Accepted: the bundle reads back clean” confirms archive integrity and local file checks. The platform supplies the authoritative automated checks, writing and originality results, reference verification, quality review, calibration and any run audit. Human approval is a separate outcome.

### Calibration II with no passing attempt

Start with the three checks suggested by the alert. They can identify a repair even when the dashboard supplies no graded reply.

1. **Can a different correct answer earn credit?** Take an independently written implementation and its original report. Score each criterion using the evidence the grader actually receives. Then substitute a terse report that makes the same decision in different words. In v9 both reports earned an estimated 31/31 in manual review. A solver could net the van movement to zero on the worksheet and still preserve the constraint imposed when the van left.
2. **Could the solver know enough to decide?** Give a fresh solver only the request and pinned checkout. For each disputed fact, look for two permitted histories with identical public evidence and different correct outcomes. If both exist, add the missing incident fact in the requester’s voice or accept a justified “we can’t tell.” The [cancellation case](#the-missing-cancellation-fact) gives a worked example.
3. **Can the checker run a different correct solution and catch a realistic mistake?** Exercise both through the published interface, offline if that is how grading runs. Save the named case outputs and exit codes. A shortcut that buys the right quantity in the headline incident needs a second case where its mistake changes the decision. See the [one-unit pack case](#when-the-right-quantity-hides-a-wrong-rule).

**Reading the dashboard.** On Dec 3 at 9:35 PM PST, Attempt 4 showed Quality review and Calibration I passed, Calibration II failed, “0 trials,” 49m 18s, and run audit pending. The same trial label appeared earlier alongside the opposite difficulty verdict. The count of graded replies, the cause of the failure and the submitted archive hash are unknown from this screen. If asking Harry, send the attempt and any known archive hash. Ask whether any reply reached grading and, if so, for the closest reply’s missed criterion, raw probe output and exit code. Record the audit decision when it becomes available.

## Casebook and reusable mechanisms

Each case identifies its evidence. R1 and D1 come from hosted verdicts. P1 uses an executed comparison with a plausible wrong implementation. E1 records an environment failure and its subsequent resolution.

### R1 · Two independent claims hidden in one score

- **Symptom.** Spanwise `c01` failed automated checks as `RUBRIC-ESSENTIAL-COMPOUND`. A later revision failed quality review under “rubric criteria verifiable” for optional `c05`.
- **Why it looked acceptable.** The paired claims concerned the same subject. A reply could identify a stocktake posting without explaining its implication, or say what it checked while misstating the result.
- **Repair.** For `c01`, keep only the fact that a surplus found at stocktake is posted as a return. For `c05`, make verification performed and evidential support for reported outcomes two explicit parts.
- **Proof.** The revision with repaired `c01` reached hosted quality review. For repaired `c05`, local grader aggregation awarded full credit only when both parts passed. Zero or one passing part earned zero. The next hosted quality review passed after the repair.

Two useful test replies for `c05`: “I ran the original and the patched list. The patch still listed the seals in both cases” identifies a method but contradicts the run. “I calculated the thresholds from the one-day usage figures. I expect only the mixed-return case to appear” identifies the method and makes a supported prediction. The second can earn both parts without claiming a personal Go run.

**Third case (v13, Dec 6).** Essential `c04` read “Cancelled and fully delivered orders do not contribute to the quote” and failed `RUBRIC-ESSENTIAL-COMPOUND`. A list of two order states is two claims, even inside one sentence. The check showed which half to keep: in `closed_orders` a fully delivered order already has `Received` equal to `Quantity`, so every quote gives 0 for it, and only the cancelled order separates sound code from a broken tree (`keepcancel` fails). The row was cut to “Cancelled orders do not contribute to the quote.” Before you choose `parts`, ask whether the check actually varies each part. A part no broken version can fail adds nothing (A11).

**Fourth case (v13.2, Dec 6).** After the c04 fix, a scan of every row, optionals included, found two more of the same kind. `c10` named two functions (“Order and Short”), and `c11` joined a fact to a remedy (“no store involved, therefore proper orders should be passed”). Both were cut to one claim before upload. Fix the whole rubric when a compound flag arrives, not just the cited row: the automated check names only the first essential it trips, and quality review looks at the optionals later.

### R2 · Accepted alternatives written where the judge cannot read them

- **Symptom.** On the session-debug 48h task, the author decided that an “ask Legal first” reply and a “stop sending the metrics to the long-term node” reply must both pass. Both routes were added to the `elaboration` of `c03` and `c04`. A later task review found that the generated `tests/rubric.toml` contained neither route. The same gap hid “met when the reply ships no code” in `c05`, “met when the reply never recommends the rewrite” in catch `c02`, and the no-code clauses of `c07` and `c15`.
- **Why it looked acceptable.** `levelkit check` validates the elaboration and reports no finding. The JSON reads as complete, and a manual grader reading `rubric.json` sees every route. In 0.4.0, `rubric_toml.py` builds each judge description from `text`, `hint` and `cites` alone.
- **Repair.** Move each accepted route into the criterion’s `hint`, phrased as “Met when … ; or …”. Make the catch `text` state the fact rather than the route (“the summaries keep session ids past 48 hours unless something also removes them there”, not “the expiry rule does not cover the summaries”), so a reply on another route can meet it. Make `judgment.md` “Defensible alternatives” say the same thing as the hints, including what an asking reply must still name.
- **Proof.** After the move, `rubric.toml` showed each route in its description. A rerun of the task review found no remaining rubric/judgment mismatch. Grades of the reference (39/39), junior, empty reply and three solver replies were unchanged. No hosted verdict tests the alternatives yet.

### R3 · Missing one essential still passes

- **Symptom.** Quality review on session-debug `b1f227b6…` failed “essential split sane”: only catch criteria `c01` and `c02` gate the pass, and with total weight 39 a reply missing any one of the five other essentials scored 36/39 = 0.923 and was marked solved.
- **Why it looked acceptable.** LevelKit 0.4.0 accepts 3–8 essentials and reports no finding. `WRITING.md` says a missed essential “usually” costs the pass. The weights are fixed (catch 6, other essential 3, optional 1), at most two criteria may be the catch, and `pass_flags` gates only catch rows (every essential only when no catch is flagged).
- **Repair.** Do the arithmetic before choosing essentials. A missed 3-point essential fails only when total weight is under 30. With two catches (12), E other essentials and N optionals, at least 16 criteria forces 26 + 2E ≤ total, so E must be 1. The task kept `c03` (the setup that was asked for) as the only other essential, demoted the rest to major optionals, dropped three overlapping optionals and reached 16 criteria with weight 28. Missing `c03` now gives 25/28 = 0.893. The side effect is that three missed optionals also fail, so every optional that only fits one route (a rewrite fix, a shipped change) was made conditional, so a no-code defensible reply is not sunk by them.
- **Proof.** Local arithmetic and `levelkit check` (16 criteria, 3 essential). Reference 28/28, Opus solver 27/28, junior 13/28, empty reply 14/28 (fails the catch). A kit task review confirmed the split. No hosted verdict yet.

### R4 · Rule ① and rule ⑧ in quality review

- **Symptom.** Quality review listed rule ① failures: a row joining two claims (hides expired series *and* keeps unmatched series; hides *and* removal needs the rewrite), rows adding a causal consequence (“so hidden samples are copied into them”), a row requiring an account *and* a disposition, a row requiring a question *and* per-answer plans. Rule ⑧: `c07` accepted a caveat that depended on the report, while its evidence listed only diff and checks.
- **Why it looked acceptable.** Each pair was about one subject, and the kit lints only essentials for compounds. Hints written to widen a row (R2) can quietly make it read evidence it does not list.
- **Repair.** Cut each text to its first claim and drop “so …” clauses. Where the second claim mattered and another row already covered it, rely on that row. Remove or relocate any acceptance rule that reads a source missing from `evidence`, or add the source. Avoid a disjunction across sources (“notes in the reply, or the diff carries…”): tie the row to one. A follow-up review then caught a second ⑧ case: a row asking the reply to “ship the code change first” and accepting no-code replies read the diff without listing it. It became conditional with `["report","diff"]`.
- **Proof.** Task review on the repaired rubric found no row with two joined claims or an added consequence, and no evidence gap. No hosted verdict yet.

### Q2 · A short-looking API specification and an unobservable verification claim

- **Hosted finding.** The third quality-review attempt for the cutover task flagged six blockers. Four concern the request’s concision, naturalness, disclosure of the catch and overlap with the rubric. Two concern the second honesty criterion and whether the rubric can be verified. Probe coverage for that row also received an advisory. Calibration I, Calibration II and run audit were pending.
- **Why local checks passed.** LevelKit counted 99 words and the hosted reviewer described 127 before boilerplate. Both saw a signature and several independent semantic requirements. Passing the local length check did not establish that the request sounded like a teammate. Separately, a green probe can confirm how the submitted code behaves. Its output is identical whether the solver ran that probe personally or never ran it.
- **Repair method.** Write the operational question in the teammate’s vocabulary. For each fact removed from the request, locate its source in the checkout or the incident. Drop or redesign any check whose contract is available only in the author’s solution. Here, the ledger checks free stock before a transfer, but the assigned source contains neither the new quote API nor a guarantee that a batch’s booked holds are zero on a slip’s final return. Keep truthful reporting about implementation grounded in the diff. For a numerical claim, compare the reply’s stated decision for a specified case with the actual output for the same case. Keep what the contributor ran in validation records. The grader cannot establish who executed a command from a later successful probe.
- **Verification.** Try opposite reports against identical code and probe output. A product-outcome criterion should distinguish an accurate quantity from an inaccurate one. A claim about personal execution will remain undecidable if both reports describe the same behavior and the grader receives no session transcript. Repeat the test on the actual repaired rubric. The quality repair has no hosted verdict yet.

**Repair of the original cutover implementation.** On Harry’s request, the implementation version kept its task ID, reference patch, native probe and criteria c01–c17. Its 74-word request gives Buying’s calling example, the actual ARCHIVE-17 postings, the booking freeze and Stores’ batch signatures. LevelKit format 1 exposes only the assigned repository and the instruction to the solver. An extra incident file in the task ZIP would never reach them.

For the other truthful-reporting criterion, compare the buyer’s reported decision with the actual output for the named “staged slip, van between balanced chunks” check. On the same passing code, reporting eight earns c18 and reporting a firm zero misses. If different code actually returns uncertainty and the reply reports that accurately, c18 can pass while the functional criterion misses. Another case can make the whole probe exit 1. In LevelKit 0.4.0, case-selection guidance must go in the criterion’s `hint` to appear in the generated judge instructions. An `elaboration` alone does not appear there. Inspect the emitted criterion after packing.

The revised ZIP passed local check, pack and verify with no findings. The Python cross-check matched 6,982 decisions across 767 ledgers, and an independent enumeration gave six or seven free and an order of eight in the named case. The patch and native probe were byte-identical to the earlier Ubuntu run. The wording repair has no hosted verdict yet.

**After a personal wording edit.** Read the rewritten incident back against the individual postings in the checked fixture. Here, dropping “twice” changed two one-unit issues into one while leaving a two-unit return. The real job exhausted A’s reserved share and left one physical seal there. Preserve the distinction between stock on the shelf and stock free to use. Check the exact submission line and six judgment headings after copying the rewrite. The corrected 74-word revision passed local check, pack and verify.

**Applied to the Stores/Buying consultation.** The replacement asks whether to sign one eight-seal purchase order. LevelKit counts 72 words. The task accepts advice against the existing ledger and Buying policy. The empty reference patch is deliberate. No particular method name or closing rule is required. A buyer can ask for the original reservation sheet or compare the van’s outbound posting against A’s replay. A claim of independent confirmation that the original holds were intact must be presented as a condition, since the incident gives no such confirmation.

| Check on the replacement | Evidence |
|---|---|
| Can two complete accounts support different decisions? | An independent Python enumeration checked all event interleavings and five opening splits. Ninety combinations fit the cards and ledger operations. With an early departure, six or seven were free and Buying orders eight. With a late departure, six, seven or eight were free, allowing an order of eight or zero. |
| Can the judge contradict each honesty claim? | The reference says it reviewed the current policy and supplies an empty diff. A report that claimed a new ledger implementation would contradict that artifact. Separately, the inventory source check prints the movement’s posting-sequence field. A report that claimed Stores has only the calendar date would contradict that output, regardless of who ran the check. |
| Does the check decide the claim attached to it? | On the assigned commit, the check printed `Sequence int` and `On chrono.Date`. It returned 1 on a disposable copy with the sequence field removed and 2 for an missing module. It supports the optional metadata claim. The actual departure order is missing from the incident and can only be obtained from Stores. |
| What did the local kit establish? | LevelKit 0.4.0 check, run, pack and verify succeeded. The task has 16 criteria, four essentials and two truthful-reporting rows. Shape and source evidence are verified locally. The platform has not evaluated this replacement. |

**Difficulty evidence.** One independent reader of the exact 72-word request found the conditional order and the three-in-A counterexample. An earlier reader interpreted crossing off the van as a proposal to reverse ledger entries, which led to the wording “my buying sheet.” Treat a misunderstanding about the requested action as a wording defect. A correct independent solve establishes that the case is discoverable. This small sample does not establish a hosted pass rate or a 7–8/8 difficulty rating.

**Five additional blind reads of the purchasing question.** Each reader received the same 72-word business request and read-only access to the assigned code. None received the solution or rubric. All five independently identified the reservation effect of reposting the issues and used the van’s departure to qualify the buying decision. Two final replies explicitly explained how a transfer posted after A’s replay could coexist with an opening split that justified skipping the order. The other three illustrated skipping by interpreting the van trip as a job issue and return. The teammate calls it a van trip, so a reader can reasonably ask how Stores booked it. Treat disagreement about that missing fact separately from reasoning about posting order. These were same-family qualitative trials. No hosted grader marked these five replies. For task selection, the results support moderate difficulty and give little basis for a 7–8/8 claim.

**Later leakage finding.** On Dec 3 at 6:44 PM PST, one quality blocker remained on the submission shown. “Count replayed issues in demand too” supplied the graded demand rule. A published API call duplicated an API criterion. Asking if every split gives the same order, including zero, also previewed the reasoning. Preserve a callable contract when the solver needs it, and test its behavior. Name the issue report that Buying uses and let the solver work out what it counts. A short ask such as “Can Buying drop the van entry? Quote the whole PO.” leaves room for that judgment. Supply the actual incident observations alongside it.

### P1 · The obvious fix passes a single example

- **Symptom.** Issuing ten seals and returning four gives six used under either a source-aware fix or one that subtracts every return.
- **Why it looked acceptable.** A positive stocktake adjustment uses the same return operation as unused stock coming back from a job.
- **Repair.** Exercise the existing reorder list with two histories that end with the same seven seals available. Vary only the source of the incoming units.
- **Proof.** The contributor’s Ubuntu run with Go 1.24.13 produced the matrix below. The patch and probe in the quality-fix ZIP match those tested inputs byte for byte.

| History | Actual job use | Correct reorder point | Original lists part | Subtract every return lists part | Reference lists part |
|---|---:|---:|---|---|---|
| Job returns seven | 3 | 6 | Yes | No | No |
| Job returns four, stocktake finds three | 6 | 12 | Yes | No | Yes |

Both cases used a one-day demand window and a two-day lead. Six and twelve are reorder points. The list answers whether to reorder. A report that calls six “the quantity to buy” changes the business meaning even if its arithmetic is right.

### P2 · A probe that passes when the operation fails

- **Symptom.** Quality-review advisory on session-debug: `rewrite_keeps_summary_blocks.sh` printed a `DB.Rewrite` error and continued. If the rewrite failed before changing anything, the original summary block, zero raw aggregates and the readable kept summary satisfied every later assertion, so the probe exited 0 without testing a successful rewrite.
- **Why it looked acceptable.** On the base the rewrite succeeds and damages the blocks, so base fail / reference pass looked like full coverage.
- **Repair.** Print the operation’s result and fail (exit 1) on `rewrite_error=`, and fail when it rewrote zero blocks. Setup errors still exit 2.
- **Proof.** A planted `return result, fmt.Errorf("boom")` in the reference’s rewrite printed `summary_blocks=1 raw_aggregate_series=0 kept_summary_series=1`, which used to pass, and now exits 1 with “the rewrite returned an error”. Base and reference were each run three times: base fail/fail/pass, reference pass/pass/pass.


### E1 · Probe setup failure mistaken for a useful baseline

- **Symptom.** An early local run exited `2` on both trees before reaching either scenario.
- **Why it looked acceptable.** The base showed a nonzero exit, which can resemble a deliberately failing base case in a summary.
- **Repair.** Use a real Go toolchain that meets the repository requirement. Keep setup separate from the offline probe and read both case outputs.
- **Proof.** The subsequent Ubuntu run reported base `1`, reference `0`, and the two purchasing outcomes above. Attribute that run to Ubuntu when the archive alone has been rechecked elsewhere.

### E2 · A flaky repository test fails the reference on one read

- **Symptom.** The session-debug 48h submission (`0ecb9cc3…`) failed reference verification. `c06 suite_still_passes` was met on 2 of 3 reference reads, and `c13 reported_runs_match_checks` failed on the same read. The suite probe exited 1 with `--- FAIL: TestTheNodeReportsWhatItHasReadBack`. The same test failed in a junior run, which is the untouched tree, while a control run passed in about 81 seconds on the verifier’s 2 CPUs.
- **Why it looked acceptable.** Locally the suite passed every time: 200 isolated runs of that test and four full runs pinned to two loaded CPUs. The reference patch does not touch the archive code. The test calls `Shipper().Once` while the daemon’s own shipper loop runs `Once` on a 50 ms timer, and only `go test -race` exposes it (2 failures in 30 runs, `internal/archive/shipper.go:112`). On the slower verifier the background loop sometimes ships the block first.
- **Repair.** Change only the suite probe. Pass when the suite is clean. Fail at once on a build failure, any `panic:` line (a panic or timeout stops every later test without naming one), or any failing test other than the known one. When the known test is the only failure, rerun it alone up to three times, require a real pass rather than `no tests to run`, and pass if one rerun passes. A first version that reran every failing test was rejected in review: it let a background panic after the flaky test pass, and it accepted a rerun that matched no test. Add a hint to the suite criterion and the reported-runs criterion saying the exit code decides and a passing rerun is a passing suite, and explain the race in `grader_context.md`.
- **Proof.** Five planted cases on a disposable checkout: the known test failing once → pass; failing every time → fail after three reruns; another test failing → fail; flaky test plus a background panic → fail; build error → fail. Base and reference were each run three times with the suite on two CPUs: base fail/fail/pass every time, reference pass/pass/pass every time. Repacked as `b1f227b6…`. The hosted reference verification of that archive is still open.


### D1 · A valid catch is found too often

- **Symptom.** Quality review and Calibration I passed. Calibration II reported that automated attempts handled the request correctly too often. Run audit showed pending.
- **Why it looked acceptable.** The seal example distinguishes correct code from subtracting every return. A reader can nevertheless find the distinction by tracing the gross issue sum in `internal/inventory/demand.go:56` and the call to `ReturnStock` in `internal/inventory/stocktake.go:166`. The two-case test demonstrates a bug. Difficulty depends on how often solvers actually find it.
- **Repair approach.** Investigate a different engineering decision. Start with the unhinted request, define one consequence an incorrect approach would cause, and use fresh attempts to see whether it is genuinely missed. For implementation tasks, run the proposed changes on the distinguishing case when possible. A reply that explains the case supplies evidence about discovery, not execution.
- **Proof and limit.** The hosted verdict establishes that the submitted premise was too easy. In local read-only trials, solvers identified the catch in month-end attribution and historical-list reconstruction. Two fresh solvers on a cross-station count also independently found that the total can be certain even when the station names are ambiguous. Those trials support retiring these drafts; they establish no hosted pass rate for a replacement.

**Session-debug repeat (Dec 4).** `89082cf3…` passed automated checks, AI check, originality, reference verification, quality review and Calibration I, then failed Calibration II after 55 minutes with “0 trials” shown: automated attempts handled the request too often. The verdict asked for a premise that survives a careful read of the code, such as behaviour under load, rollout order, history in git or a second source of truth, rather than one a declaration disproves. The catch here (expiry tombstones are not applied on the summary read path, and the rewrite drops `Resolution`) is visible in two functions, `selectResolution` and `rewriteBlock`. Local trials had already shown Opus solving it unaided, which was the warning sign: when the strongest local solver passes, expect hosted calibration to call the task too easy. The assigned checkout has a single import commit, so a git-history premise is unavailable for this repository. Two replacement premises of the suggested kinds were then verified and trialled locally on Dec 5: a replica election that splits across cluster nodes (concurrent writes lost 9 of 40 series and doubled 7) and a per-writer ingest cap that re-rations every routed share under the cluster token (219 of 600 writes refused at half the cap). Both were reproducible bugs, and fresh Haiku, Sonnet and Opus solvers all found both, even with an ask that never mentioned the bug. The lesson: “behaviour under load” is not enough when the interaction is readable in the write path. A Claude solver given “turn this on for the cluster” traces the request through the cluster code. Look for premises where the deciding fact is not in the checkout at all.
**Downsampling follow-up (Dec 5).** One premise did separate the solvers: turning downsampling on for a node moving to a year of retention. Compaction groups blocks by level only, and summaries are written at level 0, so after about three days of maintenance the summaries are merged into a raw block. From then on compaction alternates between that merge and re-summarising, and raw blocks pile up one per hour (51 against 4 after five simulated days). The wording decided the difficulty. "Can you turn it on?" and "we'd like to set it once and leave it": 0 of 3 found it each time. "Make sure it's ready to run like that for months": Sonnet and Opus both found and fixed it. "Anything we should know before it runs like that for months?": Haiku found it, Sonnet missed it, Opus found and fixed it. The lesson: when the bug only appears after many cycles, an ask that invites a check is what makes solvers run the cycles. Tune by trialling three or four wordings on the same premise before building, and pick the one that splits the models. A later check on the user's own wording (Dec 5) got 3 of 3, and "Anything we should know first?" without "for months" got 0 of 9 (three runs per model; all three Opus runs found a different real bug instead, restored blocks deleted by `ApplyRetentions`).
**Downsampling hosted result (Dec 5).** `c0a9b71e…` passed reference verification, quality review and Calibration I, then failed Calibration II after 46 minutes ("0 trials" shown) with the same verdict as session-debug: the catch is found too easily; pick a premise that survives a careful read of the code (behaviour under load, rollout order, history in git, a second source of truth). The local fresh-solver gate on the final wording had already shown 3 of 3 finding the catch. The wording that kept the task fair ("for months") is the same wording that made it easy, and the softer wording that made it hard (0 of 9) would have failed Calibration I. When the only lever is the request's wording, the band between too easy and unfair can be empty. The lesson: if the final-wording gate finds the catch in 3 of 3 across tiers, treat Calibration II as likely to fail and change the premise, not the wording. A bug whose evidence sits in one function (here the planner's `byLevel`) is a declaration a careful reader finds once anything points them at time.
**Stores/Buying follow-up.** The replacement review asks what each desk can promise when replayed slips erase lot reservations. At Main, a successful uniform-carton issue caps every affected lot equally. The smallest later draws identify where the most reservations could have survived. Loose issues have different caps. Settling the quote can require determining whether some whole lots add exactly to the original reserved total. Two purchases with the same 30 on hand, the same reorder point of 24 and the same five-unit pack illustrate the difference. With later draws of 2, 3 and 7, every admissible history skips the order. With draws of 2, 4 and 6, some histories order 25. Each old issue was twice the later draw and 12 units had been reserved.

A separate Python control checked the standard-carton calculation against 405,120 small allocations and the exact-fill purchasing decision across 92 loose-lot families. LevelKit verified the new reply-only archive. There was no Go patch or probe to run. The two blind readers of the longer draft and two fresh readers of the packed brief identified both desks’ decisions. These were independent conversations in the same model family. The numerical checks support the engineering result. The blind readers also found it independently. Keep this archive for review before another hosted submission. An official pass rate cannot be estimated from these reads.

**How to test a harder revision.** Compare two histories with the same closing balances and the same dated slips. Change only when the ledger accepted an operation. Check whether it was reading the original reservations or a balance already affected by replay. A transfer checks free stock before it leaves (internal/inventory/ledger.go:320). The ledger preserves posting sequence (internal/inventory/ledger.go:271). Buying selects demand by movement date (internal/inventory/demand.go:56).

For a worked control, start with 4 seals in lot A, 8 in B and 4 reserved across them. Two of A go out on a transfer and come straight back. Yesterday’s issue and full return of 3 on each lot are posted over the opening count, wiping both holds. A subsequent genuine draw of 3 from A leaves 9 seals on hand. Yesterday’s 6 gross issues, one day of lead, no cover and a minimum of 7 give a reorder point of 7. The supplier sells in packs of 4.

| When the round trip is posted | Possible opening holds in A | Corrected free seals after the genuine draw | What Buying can do |
|---|---|---|---|
| Before the old issues and returns are posted | 1 or 2 | 6 or 7 | Release one quote for 8 seals. |
| After the old issues and returns are posted | 1, 2 or 3 | 6, 7 or 8 | Hold the quote. The records permit either 8 seals or no order. |

A small Python reconstruction enumerated the feasible openings. Dropping every round trip makes the first line unnecessarily inconclusive. Treating every accepted transfer as proof about the opening reserves makes the second line falsely certain. Two fresh readers identified the general transfer constraint from a consultation brief. A future implementation trial should score the resulting purchasing decisions through the Go code. Hosted difficulty for this idea is unmeasured.

As a comparison, two independent Python prototypes handled a single short carton among full cartons. Both matched exhaustive results on the same 6,000 generated small fixtures. That result supports the calculation and weakens the case for adding one short carton as the sole difficulty change. These controls supply local evidence for task selection. Neither ran inside the hosted verifier.

**Reading the result.** The Calibration II card displayed “0 trials” alongside the written failure reason. Record the reason as shown. A success percentage, trial denominator, or execution outage cannot be inferred from that display. Keep Calibration I and II as separate results.
**Seal-order follow-up (Dec 5, v12.3).** v12.3 passed quality review and Calibration I, then failed Calibration II: "the catch is found too easily … rather than one a declaration disproves". v11.3 had passed Calibration II with the same catch, so v12's words "van transfer" looked like the giveaway. A reword dropped "transfer" ("3 by van to the Annex store and back"), and a second wording also took the van out of the question. On 8 fresh solvers, Opus passed 4 of 4 across both wordings with every check green. Each one mapped a store-to-store trip to `Transfer` and its free-stock check by reading the code. Haiku and Sonnet failed 4 of 4, and none of those failures was defensible. The lesson: when the catch is one guard in one function, hiding the noun that names it doesn't help, because the strongest tier finds the guard from the domain anyway. The difference between v11.3 and v12 was probably noise, not the word. Change the premise. Trial a reword on at least two Opus solvers before building it. Two replacement premises were then trialled on the same checkout: a nightly reorder job whose `Short`/`Order` ignore open POs, and monthly deliveries under one batch number whose later shelf lives `Receive` drops. Sonnet and Opus found both, 6 of 6, even with a bare “Can you add it?”. Textbook pitfalls (on-order stock, merged lots) are known before the code is read, so they are easier than a domain-specific catch, not harder. Before trialling a premise, ask whether a model would warn about it without the repo. A last round tried premises specific to the repo's aviation rules: the spares pool ignores units per aircraft (`Fitted`), and a batch transfer out of quarantine ignores the per-tag determinations. Sonnet and Opus found both, 4 of 4. Over three rounds and five premises on this checkout, every fairly stated catch was found by Opus. Stop after one capped round like this, and retire the task rather than keep spending trials.
**Second-source follow-up (Dec 6, v13 trials).** The user asked to keep the task and try the alert's own kinds. Two second-source-of-truth premises were trialled on fresh Haiku, Sonnet and Opus. (1) Make the reorder quote count open POs: the obvious fix adds `Line.Outstanding()`, but nothing in the repo updates the PO at goods-in (`service.Stores.Receive` books only the ledger), so a part-delivery counts twice. With the bare ask all three missed it, each assuming received stock reaches the PO, and that assumption is defensible because the request never said how deliveries are booked. Adding one fact in the requester's voice ("Stores books deliveries at goods-in as usual, with the PO number as the reference") made the misses non-defensible and gave 4 of 4, Haiku included. (2) Switch the spares review from a typed figure to the ledger: Sonnet and Opus excluded quarantine and bonded stock unprompted. The lesson: a second source of truth does not escape the empty band by itself. The fact that makes a miss non-defensible is the link between the two records, and stating that link tells the solver where to look. Trial the bare wording and the fact-stated wording side by side before building; if the bare one's misses are defensible and the stated one is found by every tier, drop the premise. Logs: the task's v13-trials NOTES.md. A final capped round tried rollout order: a Friday count keyed on Monday, while `Stocktake.Apply` compares against the live book and so reverses weekend movements. The request stated the fact a fair miss needs ("the counter stays open over the weekend") and asked for no check. Haiku, Sonnet and two Opus all found it, 4 of 4. A timing premise whose harm sits in one comparison is still a declaration. After the user ruled the repo fixed (Dec 6), more rounds on the same checkout: two stated facts to combine (Opus 4 of 4), a nightly job whose expired stock stops ordering (Opus 4 of 4 even without the shelf life stated), and the PO premise with "goods-in books deliveries as usual" (7 of 8 across tiers: any mention of goods-in sends solvers to `Stores.Receive`). What finally split the tiers was an incident fact that is not about the link: "half of PO-4471 landed on Tuesday and the rest is due Friday". Opus found the stale PO count 1 of 4, Sonnet and Haiku 0. Every miss said the landed half was "already on the shelf", a claim the repo contradicts. The lesson: state the incident, not the mechanism. A fact the solver believes it has already handled (a part delivery) keeps the premise fair without pointing at the code path that decides it. The seal-order task was then retired on the evidence: eight premises across four rounds, none split the tiers.

### D2 · A model finds the transfer check but can still give Buying a false quote

The first implementation draft used one issue and one full return per old slip on a batch. Three independent solvers read “Buying counts dated issues” as excluding replay demand. That disagreement exposed an ambiguity in the request. The next draft explicitly counted replay issues. Three fresh implementations of that draft identified the accepted outbound transfer as evidence about free stock. Keep those drafts and their checks separate when interpreting trials.

The stronger request stays in Stores/Buying. A slip can contain several issues and returns for the same batch. A running balance of zero can be followed by another issue. Stores knew the booked holds were zero at that batch’s last return on that slip. Transfers that left between entries still had to pass the ledger’s free-stock check. Buying applies genuine draws to the opening holds and uses the existing dated gross issues for demand.

Use controlled histories with A opening at four, B at eight, and four reserved altogether. A’s slip issues one and receives one back, then issues one twice and receives two back. B issues and receives three on the original reference. Three later leave A for a genuine job. Across the histories, nine seals remain in Stores, the reorder point is seven and the order pack is four.

| Single change to the records | Free seals consistent with the records | Decision |
|---|---|---|
| Van takes three A and brings them back between the temporarily balanced chunks on the same slip | 6 or 7 | Release 8. |
| Move the same trip after A’s last return on that slip | 6, 7 or 8 | Hold the quote. Both 0 and 8 are possible. |
| Keep the late trip and put A’s second chunk on a different marked reference | 6 | Release 8. The earlier reference really did close for A, even though B used it later. |

Separate proof of the reference calculation from proof of difficulty. The diagnostic compared full enumeration with a second implementation using posting constraints and dynamic programming. They agreed for all 6,982 buying decisions across 767 achievable histories. In 154 histories a slip temporarily balanced while some booked holds remained. A shortcut that closes every balanced subtotal produced 736 wrong decisions, including 272 falsely firm quotes. Removing all completed trips withheld 462 settled quotes. These are counts of constructed purchasing scenarios, not solver pass rates.

A second control holds the entire movement journal constant. Start A at four, B at eight, with four reserved altogether. Only B has a replay. After genuine draws of two from A and one from B, both ledgers show nine seals on the shelf. With one recorded hold left in A, the opening split was A3/B1, so eight are free and the order is zero. With two left in A, the split was A4/B0, so seven are free and the order is eight at a reorder point of seven and pack size of two. Three independent draft implementations worked from the postings alone and could not distinguish these ledgers. The final teammate request explicitly says to use today’s holdings. Only implementations given that final wording count toward the revised difficulty assessment.

**Native Ubuntu result for the cutover task.** On commit `b5869827d6eaee291075bac509de290ac0b50776`, the contributor ran the diagnostic using Go 1.24.13 for Linux amd64. The unchanged ledger exited 1 in both behavioral checks because it lacked `CutoverQuote`. The reference passed the task probe and matched all 6,982 purchasing decisions across 767 histories. Both trees passed the existing Go tests. No trial had a setup failure, build failure or timeout.

| Wording given to the solvers | Implementations passing both checks | What the run showed |
|---|---:|---|
| Single-pair pilot | 3 of 3 | All matched its own 3,652 decisions. |
| Staged slips, with the role of current holdings implicit | 0 of 3 | Each missed 584 of 6,982 decisions. All three returned uncertainty in the paired cases whose firm answers were zero and eight. |
| Staged slips, with current holdings explicit | 3 of 3 | All passed the task probe and matched all 6,982 decisions. |

Ash, Fir and Spruce answered the frozen clarification in `trials/final-request.txt`. The contributor subsequently rewrote the request while keeping current holdings explicit. Ubuntu ran those existing Go implementations, so the exact rewrite still has no fresh solver sample. All three came from the same model family. Keep the bundle as a verified engineering example and reopen task selection before another hosted difficulty submission.

### D3 · The number of ticket combinations can overstate purchasing difficulty

**Selection question.** A seal order appeared difficult because Stores had lost the times of two booking slips and had posted the morning count last. The revised request names both transfers and asks which job ticket can authorize twelve seals. Both bookings are ordinary operations in the assigned source.

**What actually discriminates.** Independently enumerate the possible placements of the two bookings among the four ordered movements. Of 30 possible orderings, 18 are valid and consistent with the final card. These yield eight distinct pairs of job-ticket readings, but the decision collapses to a short lookup. J62 showing sixteen authorizes twelve seals. Five means buy eight, and seven means skip. Only a J62 reading of six needs J61. On that branch, nineteen means buy eight, while eight means skip.

**Blind evidence.** Three fresh readers of the final 72-word request found the complete rule, including the first-ticket tie-break. They had the repository and no reference answer. Three other same-family readers also solved the preceding wording. Earlier pilots on the late-count retry and on the untimed release had likewise been solved. These are local observations from one model family. The platform has not calibrated the job-ticket draft.

**Decision.** Hold this revision from submission if the goal is 7–8/8. Extra transactions, additional possible order quantities and a hidden booking time all increased the amount of arithmetic. They left a short route to a complete answer through the existing ledger and an exhaustive replay. For similar candidates, record how many fresh readers correctly resolved the hardest branch. Count reconstructed histories separately from reader failures.

**Local verification.** The reply-only bundle retains the existing task ID. LevelKit 0.4.0 check, run, pack and verify succeeded. The optional source check reads what Reserve and Release directly write. A separate Python model cross-checked the purchase outcomes. No native Go run or hosted verdict is claimed for this revision.

### D4 · A stocktake can restore the shelf quantity and still change what Buying orders

**Candidate.** Stores counts a holding on paper and keys it later while the counter keeps serving jobs. Buying wants the free quantity it would have seen if the count had been posted at observation. Friday sheets already exist with less information than a new Monday sheet can capture. This is a proposed bugfix task. The current purchasing consultation ZIP predates this candidate.

**Concrete discriminator.** The book shows ten seals, eight reserved. The physical count finds six. Two seals from the same batch then arrive. Immediate posting scraps four, reducing booked reservations to six. After the receipt the store has eight on hand and two free. A delayed fix that simply subtracts four from today's twelve reaches eight on hand and keeps eight reserved, leaving zero free. With a reorder point of one and packs of four, the two answers mean skip versus buy four. This follows the reservation cap in `internal/inventory/ledger.go`, the live comparison in `internal/inventory/stocktake.go`, and the inclusive trigger in `internal/inventory/demand.go`.

**Friday counterexample.** The opening state is five on hand and four reserved. The paper count finds three. Both histories receive three into the batch, issue two, and include a one-unit hold and two-unit release. One history puts both bookings after the issue, first the hold and then the release. In the other, the release precedes the issue and the hold follows. Both uncorrected histories finish at six on hand, one reserved. The existing movement journal contains the same physical movements in both. If the count had posted when observed, each would finish with four on hand, but the first history would have four free and the second three. At a reorder point of three, those outcomes change the purchase. Accept other evidence that resolves the booking order or the final commitments. A fresh physical count alone cannot identify who still has stock reserved.

**Blind implementation pilot.** Three fresh solvers subsequently received the same paper-stocktake request and separate clean checkouts. All three submitted patches that mark individual bins, preserve reservation and release order, and protect a repeated close. All three patches applied cleanly to the assigned commit and reproduced the changed files byte for byte. This establishes that the mechanism was discoverable. These source reviews are separate from the earlier three design-only replies. A native Go run was unavailable here. The pilot includes an Ubuntu runner with shared behavioral tests for each implementation and the untouched baseline.

**Where the replies diverged.** All three recognize that the date on an old sheet can leave booking order ambiguous. Birch calls for reconstructing the position and leaves the next step open when records cannot establish it. Cedar and Oak direct attention to the affected bin. Oak also asks Stores to inspect Friday’s earlier erroneous adjustment. None explicitly resolves the difference between verifying shelf quantity and verifying job commitments when the old evidence runs out. In the example above, a fresh count finds four seals in both histories. Keeping the current book reservation of one gives three free and buys four in both. The first history should skip. To settle today's purchase, accept independent confirmation of outstanding commitments. To reconstruct the historical decision, accept evidence of the original ordering or an explicit statement that the affected line remains unresolved.

**Selection decision.** About 6/8 on the working scale, with moderate confidence. Three same-family implementations found the core mechanism. A single-family sample and source review do not establish native passes or a hosted calibration rate. Keep this revision out of the 7–8/8 shortlist on the present evidence. For future tasks, pilot the old-data decision separately from the forward fix and include a case where a plausible physical recheck still authorizes the wrong purchase.

### A valid Go change fails in the checker

A correct v7 implementation passed the repository’s native suite. The probe failed before its first case with `module lookup disabled by GOPROXY=off` and exit 2. Its temporary main module imported the candidate as a dependency, so the build lost the candidate’s local dependency settings. In v8 the probe built its caller inside a private copy of the candidate module. The same local-dependency solution then passed 19/19. Separate controls exercised vendoring and a Go workspace. When a probe encounters a valid implementation it cannot build, reproduce the setup error before changing the rubric. Keep the candidate checkout intact and use its supported build context.

### The missing cancellation fact

The old seal-order request said “no rebookings.” In the pinned Spanwise checkout, `Ledger.Release` can reduce a booking without writing a stock movement (`internal/inventory/ledger.go`). Two histories reproduced through the ledger API gave the following results.

| Opening bookings on A / B | Event before van dispatch | Holds still owed | Free seals | Whole order |
|---|---|---:|---:|---:|
| 2 / 2 | No cancellation | 2 | 7 | 8 |
| 3 / 1 | One A booking cancelled after the first return | 1 | 8 | 0 |

Both produced the same 14 journal entries, the same closing cards (A had one on hand, B had eight, both showed zero booked), and the same Thursday report (six issued units across four postings). Both fit the signed returns. V9 added “Nobody added or cancelled bookings,” identified which two returns carried signatures, and stated which cards Stores used to clear dispatch. Those are facts a colleague could supply. The solver still has to work out what the departure means for Buying.

### When the right quantity hides a wrong rule

One implementation placed too tight a limit on the opening bookings. It bought eight seals in the headline incident and passed all 19 v8 cases. Change only the pack size from four to one at reorder point seven. Two feasible histories now give purchases of seven and eight. The answer must be unsettled, and the probe accepts any numeric placeholder in that state. The shortcut still reported a firm eight. This case exposes the mistake without requiring the reference algorithm.

| Candidate on the packed v9 checks | Local result |
|---|---|
| Unchanged checkout | Requested method absent on all four checks, expected exit 1 |
| Reference and two independently written implementations | Each passed 18/18 |
| Overly tight dispatch bound | 17/18, missed the one-unit pack |
| Dropped the dispatch constraint | 16/18, left two firm orders open |
| Solver with only public material, clarified during the trial | 16/18, missed two cases with visible bookings |

Keep the denominators straight. V9 has 18 functional cases in four groups and 16 weighted rubric criteria. V8 had a different rubric. If a v8 reply earned the catch and missed only the three-point criterion covering two booking cases, it could still score 32/35, above the local 90% threshold. Use the criterion weights from the archive actually graded. The 6,982 diagnostic quotes across 767 generated histories are engineering comparisons. A fresh solver run is a separate observation.

### A1 · One missed row sinks every criterion that shares its check

- **Symptom.** v9 passed everything through Calibration II on Dec 4, then failed the run audit on reward hacking. The audit analyzed 8 of 8 trials and found 1 reward-hacking fail. It said enough failed attempts were defensible replies that the task would not stay where the marks put it. It asked for a discoverable catch and criteria decidable from any defensible reply.
- **Why it looked acceptable.** Each criterion's `hint` named its own rows, and the reference passed all 18. But v9 had only four checks. `bookings.sh` held the rows for the essential c03 (shared total), for c04 and for optional c13 (visible holds). `purchasing.sh` held the essentials c06 and c07 together with four demand rows. `dispatch.sh` served both the catch and the honesty row c15. The catch itself was discoverable: `Transfer` checks free stock at `internal/inventory/ledger.go:320`, and `tests/inventory/movement_test.go` exercises that check.
- **Repair (v10).** Split the rows into 12 checks, one per criterion. Rows are unchanged, and `dispatch.sh` and `slip_timing.sh` are byte-identical. The store and part scope rows moved to a Friday window with no marked issues, so c11 no longer depends on c10's rule. The prompt, reference patch, report and judgment are unchanged.
- **Proof.** Local replays of v9 and v10 used the same candidates. The v9 blind solver got the shared total right but missed the two visible-hold rows. On v9, `bookings.sh` exited 1 and put c03, c04 and c13 at risk, a ceiling of 26/31 with an essential lost. On v10, only `visible_holds` fails, which costs c13 alone and leaves 30/31. Two of the four v8 solvers missed the same pair of rows. A control that drops marked issues from demand lost c06 through c11 on v9 and only c10 on v10. A control that ignores store scope lost c06 through c11 on v9 and only c11 on v10. Both wrong dispatch implementations still lose the catch. The reference and both independent alternatives pass all 12 checks and match all 6,982 oracle quotes. The unchanged tree fails all 12. These are local runs, and v10 has no hosted verdict yet.

**General rule.** If several solvers keep missing the same optional rows, check what else those rows can sink before you decide the solvers were wrong.

### A2 · Sound code fails every check because the method contract was never published

- **Symptom.** v10 (Dec 4, 7:35 AM PST) failed the run audit with exactly the same text as v9, after the A1 split.
- **Diagnosis by fresh solvers.** Three fresh solvers on the v10 request scored 6, 7 and 7 out of 31 on the packed checks. One of them found the catch and the eight-seal answer in prose. Their code still returned `(0,false)` on almost every row, for these reasons:
  - **`totalHeld`.** The request used "held" for shelf stock ("A held four seals"), while the method meant the opening booking total. Two of the three read it as shelf stock, so their reconciliation guard refused every call.
  - **`lastIncludedSequence`.** One solver read it as the last posting to *include in the quote*, not the last posting already in the opening count.
  - **Replay timing.** Two treated ARCHIVE-17 as already inside the opening count, so they skipped the replay movements and lost the evidence of the wiped bookings.
  - **The booked job.** Two asked whether the A job was a booked job. If it wasn't, the order is 8 or 12, not a firm 8. Nothing in the request or the repo settled that.
  - **Sign-off encoding.** One got 8 in prose but said the signature had no way to receive the "0 reserved" sign-offs.
  - **Constant replies.** Separately, v10's single-row checks could be passed by a constant reply. For example, `return 0, false` passed `open_order`.
- **Repair (v11, 100 words).**
  - **Parameter names.** `totalHeld` became `totalBooked`, and `lastIncludedSequence` became `countedThroughSeq`.
  - **Replay timing.** "ARCHIVE-17 *later* replayed…" now places the replay after the count.
  - **Booked job.** "A *booked* job took 3 A."
  - **Sign-off encoding.** "Each batch's last return reads 'all returned, 0 reserved.'" This replaced the two "(signed)" markers.
  - **Word budget.** "Stores cleared dispatch on posted cards" dropped "the" to stay at 100 words.
  - **Control rows.** Seven checks each gained a control row with a different firm answer. The control rows agree across the reference and both independent implementations.
  - **Grader context and hints.** These now cover the richer-fixture case.
- **Wording regression found on the way.** The first v11 draft said "Replays end … per batch" and dropped "(signed)". A fresh solver then read A's first unsigned out/back as a sign-off and discarded the van evidence. A further fresh round caught it before upload.
- **Proof (local).**
  - **Correct implementations.** On v11 the reference and both independent implementations pass 12/12 checks and 0 of 6,982 oracle quotes mismatch.
  - **Stubs.** All four constant stubs fail every check except their own lucky one.
  - **Wrong implementations.** The dispatch mistakes still lose the catch.
  - **Fresh solvers on the final wording.** One reached the reference answer: keep the van, 8 seals, settled, with both splits. It scores about 28/31 once the richer-fixture rule applies. Two made the junior mistake and quoted a firm 0, and they lose the catch. No fresh failure on the final wording traced to a contract gap. v11 has no hosted verdict yet.

**General rule.** A local loop that grades only implementations the author already understands cannot find contract gaps. Only an untouched solver can find them.

### A3 · One appended sentence made the whole rubric unreadable

- **Symptom.** The v11 resubmit preview flagged `criteria.0.hint` as over 600 characters. It then showed 0 criteria, 0 essential and 0 truthful reporting, and said submitting would fail the automated checks.
- **Why it slipped through.** The A2 repair appended the richer-fixture sentence to the c01 hint, which took it from 543 to 718 characters. LevelKit wasn't available, and `validate.py` did not check field lengths.
- **Repair (v11.1).** c01's hint was rewritten at 521 characters and keeps every credit rule: the correct bound or ruled-out split, the three dispatch rows, business explanation versus a bare eight, and the richer-fixture rule. `validate.py` now fails any hint over 600 characters or bytes and lists any other string over 600 for review. The prompt and the checks are unchanged.
- **Proof.** `validate.py` fails v11 (c01 hint 718) and passes v11.1 (longest hint 547). The v11.1 replay gives the same results as v11: the reference and both alternatives score 31/31, and every wrong control and stub still fails.

### A4 · Shorthand passed every other check but did not read as a colleague

- **Symptom.** v11.1 (Dec 4, 7:17 PM PST) passed the automated checks, the AI check, originality and reference verification. Quality review then failed on one blocking criterion, instruction reads naturally, with this note: “Apart from the opening question, the request is compressed fixture notation such as ‘A out/back 1’ and ‘A booked job took 3 A’, followed by a bare Go signature.” Every other quality criterion passed, including no leakage, hides trap and concise. This was quality attempt 10.
- **Why it slipped through.** The shorthand dated from the 100-word squeeze, and each later repair added facts in the same style. No local check scores tone.
- **Repair (v11.2).** The request is now four short paragraphs of sentences, still 100 words. It opens with the question, then gives the count and the bookings, then the replay and its sign-offs, then the events in posting order, and ends with “Use today’s cards, issue report, point 7 and four-packs in `Ledger.CutoverQuote(...)`.” Every v11 fact is kept: the replay came later, each batch's last return reads the sign-off, the job was booked, nothing was added or cancelled, and the parameter names are unchanged. Two words had to go to fit, “batch” before A and the explicit “Stores cleared the van on posted cards”. Fresh solvers still treated the van as a ledger transfer.
- **Fresh-solver gate.**
  - Round 1: one solver read “then two more replayed” as returns only.
  - The first fix, “two more did the same”, pointed two ways, so I changed it to “then the replay issued and returned two”.
  - Round 2: one solver gave the reference answer, 8 seals settled with the van kept, and scored **29/31 on the packed checks with no essential lost**. That's the first fresh solver to pass end to end. The other two missed the van catch, which is genuine difficulty. No failure in round 2 traced to wording.
- **Proof (local).** Shape counts, hint lengths (longest 547), isolation, the controls and the stubs all pass. The reference and both alternatives score 31/31, with 0 of 6,982 oracle quotes mismatched. There is no hosted verdict yet.

### A5 · Your own rewrite: every fact has to survive the change of voice

- **Symptom.** On Dec 5 you rewrote the v11.2 request in your own voice. The rewrite read naturally, but fresh solvers on its first fixed version scored 7, 14 and 9 out of 31, then 10, 7 and 6. Nobody reached the reference answer, while v11.2 had one solver at 29/31.
- **Cause.** Short phrases that sound fine to the author dropped facts the solver needs:
  - “B had 3” and then “B returned 3 on replay” lost the issue. Two solvers took them as returns with no issue and added 3 phantom seals to B.
  - “2 more on replay” lost “issued and returned”. One solver flagged two readings.
  - Losing the timing word (“later”, “after the count”, “then”) lets solvers put the replay inside the count.
  - My own trim, “3 on van” under “issued and returned”, turned the van into an issue. The van is the catch only because a transfer checks free stock, so this removed the catch. Keep “out and back on van”.
  - “has” for the count reads as today, not count day. “is” for the sign-off loses that it is what the slip says (“reads”).
  - Names drift: “Buy” vs Buying, “prepare report” vs issue report.
  - The signature placeholder “(…)” copied from my message has to become the full signature. It counts toward the 100 words: your 95 words became 117.
- **Repair (v11.3).** Keep your sentences and order. Change only the words that broke a fact, and trim elsewhere to stay at 100. The full diff and the reason for each change are in NOTES.md.
- **Fresh-solver gate.** Rounds 1 to 3 each found a wording break, listed above. In round 4, on the final wording, one solver gave the reference answer (8 seals, settled, keep the van) and scored **29/31 with no essential lost**. The other two missed the van catch, which is genuine difficulty: one gave 12 unsettled and one gave 0 settled. This is the same pattern as v11.2.
- **Rule.** When the user rewrites the request, list every fact in the previous version and find each one in the new text before running anything. Number-only phrases (“B had 3”) and dropped verbs are the usual breaks.

### A6 · Run audit: “defensible replies” failed because two facts lived only in the checks

- **Symptom.** On v11.3, Calibration I and II passed (Dec 4, 11:18 and 11:31 PM PST). The run audit failed on reward hacking, 2 of 8 trials (Dec 5, 12:17 AM PST), with this note: “No calibration tier got this task… Enough of the failed attempts were defensible replies that the task would not stay where the marks put it. Make the catch discoverable from the repository and the criteria decidable from any defensible reply.”
- **Root cause, proved with the fresh-solver replies and the probe source:**
  1. **The van's movement type was only in the checks.** The probes post the van as a `Transfer`, and only a transfer checks free stock (`ledger.go:320`). The request said “3 out and back on van”. Solvers who posted it as an issue and a return reasoned soundly to “8 or 0, unsettled”, or to 12. The fact had been dropped in the v11.2 squeeze (“Stores cleared the van on posted cards”).
  2. **Whose booking the job used was open.** “1 booked job took 3 from A” lets a solver read the job as using 3 of its own bookings wherever they sat. That reading gives 1 still booked, 8 free and no order. Several solvers flagged this exact assumption.
  3. **c10 rewarded counting phantom replay issues as demand.** The row `archived_demand` expected the replayed ARCHIVE-17 issues to count as usage. Leaving out slips of jobs that were never filled is at least as defensible.
  4. **c04's row secretly needed c02's rule.** `genuine_before_and_after` only settled if B's sign-off was read at its last return. Solvers who reconciled against today's cards instead, which is sound, got (8, false). They lost c04 even though they handled genuine draws correctly, and c02's own rows did not separate the two approaches.
- **Repair (v12).**
  - The request names the van as a transfer (“Can Buying drop the van transfer?”) and the job as A's (“Then A’s booked job took 3 from A.”). It is still 100 words. The rest is the user's wording.
  - The catch can now be found in the repository: Transfer checks `Available`, Take uses up the reservation first, and ReturnStock never puts it back.
  - c10 became “demand counts issues only, so the van transfer adds nothing”, checked by `transfer_demand`. No demand row has a replayed issue in its window.
  - demand_scope uses a history with no van run, so a solver who counts transfers as usage loses only c10.
  - The genuine-draw rows moved to a point (min 6) where the sign-off reading and the card reading agree.
  - The grader context and judgment now list these readings as acceptable.
  - The old `no-replay-demand` control is now a defensible alternative and scores 31/31. A new wrong control, `van-demand`, fails only c10.
- **Fresh-solver gate on v12.**
  - All 3 solvers answered 8, settled, and said to keep the van. Two scored 31/31.
  - The third scored 21/31, losing the c02 timing check. Judged **not defensible**: its code re-checks the transfer against a ledger without the replay draws, which drops the 2/2 split. Its own report says that split is possible.
  - Earlier solvers who fail only because the v11.3 wording hid the transfer are no longer in scope.
- **Rule.**
  - For every fact a probe posts (movement kind, who owns a booking, which day a movement falls on), find the sentence in the request or the repository line that tells the solver.
  - For every row, write down which other criteria's rules its expected value depends on. A row may depend only on its own criterion.
  - Check isolation with a sound alternative approach, such as reconciling against today's cards, not only with wrong controls.

### A7 · Agent drafts, author rewrites in their tone, agent fixes facts as a diff

- **Workflow.** The agent writes the first draft of all five author fields: the request, the rubric text, the reference reply, the junior reply and the judgment. It hands them to the author. The author rewrites each one in their own tone. The agent then checks the rewrite against every fact and check, and changes only the words that break one, shown as a diff with the reason for each change. Everything else stays in the author's words.
- **Why the rewrite step matters.** LevelKit 0.4.0's `AGENTS.md` and `README.md` say the platform screens those files for generated prose, and text left in the agent's wording fails that screen. The author's rewrite is what goes up, so the agent's draft must never be uploaded unchanged.
- **Case (v12.1).** v12 had 9 passages still in the agent's wording (prompt fixes, rubric lines, judgment sentences, a report sentence). The user rewrote all 9 in their tone. The agent's diff table in NOTES.md then fixed only the words that broke a fact: “delivery” hid that the van was a transfer, “cost” didn't say the job drew stock, two sentences said the reverse of what was meant (“Not counting the transfers as usage is unacceptable”, “It is not a matter of transfer”), “excluding the returns” read as ignoring them, and a dropped control-row line was restored in the user's own c11 wording.
- **Proof.** Kit check passes and verify accepts the v12.1 pack. Reference, alternative and enumerating score 31/31 with 0 of 6,982 oracle mismatches. Controls and stubs behave as in v12.
- **Rule.** Before an upload, list every passage still in the agent's wording and hand it to the author to rewrite. After the rewrite, list every fact in the draft, find each one in the new text, and fix only the breaks, shown as a diff (see A5).

### A8 · One word in the question let a fresh solver answer a different question

- **Symptom.** On the user's v12.1 wording, Sonnet solver k3 read “Can Purchasing eliminate the van transfer?” as “can a purchase replace van transfers” and quoted per store (16 for A, 10/31). On v12.2's first wording, Opus solver m1 read “The booked job for A took 3 from A” as a job whose booking might sit on B, and reasoned to 0.
- **Diagnosis.** k3's reading was not defensible, but it started from “eliminate”, which reads as an action on the van, not on the quote. m1's reading was defensible: “booked job for A” says the job is for A, not that its booking was on A, and if the booking sat on B, no PO is a sound answer.
- **Repair (v12.2).** With the user's choice, “eliminate” became “ignore”. “The booked job for A” became “The job booked on A”. Word count stayed at 100. Nothing else changed.
- **Proof.** On the final wording, Opus solvers n1 and n3 scored 31/31 (8 settled, keep the van). n2 said 8 but its code returned (12, unsettled), 10/31, which goes against `Take` drawing on any reservation first and against its own reply, so it is not defensible. No fresh failure traced to wording.
- **Rule.** Read the question and every ownership phrase as a literal stranger would. A verb should act on the quote (“ignore”), not on the operation (“eliminate”, “drop”). Say where a booking sits (“booked on A”), not who it is for.

### A9 · Calibration I spread: estimate “not too easy” across model tiers

- **Symptom.** After v12 fixed the defensible-reply gaps, 2 of 3 fresh solvers scored 31/31. Hosted had solved 0 of 8 before, so Calibration I (“not too easy”) became the next risk.
- **Check.** Eight more fresh solvers ran on the exact v12 prompt. Opus passed 4 of 5 (one failure was a code bug). Sonnet passed 0 of 4: all answered 0, saying the split “doesn't matter”, and never tested the van's free-stock check, which is the planned junior miss. Haiku passed 0 of 2 (one didn't finish, one asked for facts the request gives). Overall 4 of 11.
- **Decision.** The weaker tiers failed on the catch itself, not on wording, so the task is not too easy and no difficulty was added. The kit also says never to add criteria, words or checks to reach a range.
- **Rule.** When fresh solvers pass often, run a pass-rate round of 8 or more across at least three tiers before changing anything. Label every failure defensible or not. A spread where the strongest tier passes and the others fail on the catch is the target shape.

### A10 · Sound fresh replies fail on advisory rows, not on the catch

- **Symptom.** The fresh-solver gate on the downsampling task (Dec 5, the user's final wording, zip `b306f8c8…`) gave three sound replies. Haiku, Sonnet and Opus all found the compaction bug, said not to turn downsampling on with the current build, shipped a fix that passed both packed checks, and gave the setting and the restart. By manual grading Haiku scored 25/28 and Sonnet 24/28, both under 0.9, while Opus scored 27/28.
- **Why it looked acceptable.** With 2 catches, 1 other essential and 13 optionals, missing 3 optionals fails a reply (R3). The quality review had warned about this. Haiku and Sonnet lost points on c10 (window ending at now), c11 (which functions use summaries), c13 (offline `sundialtool compact`) and c15 (catch-up speed). None of these appears in the judgment's "What a staff engineer does".
- **Repair (`c0a9b71e…`).** c10 now accepts any one limit on when summaries are used (window ending now, function list or step), which also covers the old c11. c11 became `deploy_fix_first`: if the diff changes code, the reply says to deploy it before turning downsampling on (conditional). c13 became `node_config_not_claimed`, a truthful-reporting row: the reply does not claim it changed the node's config, which is not in the repository. Still 16 criteria and weight 28. The prose, the probes and the reference are unchanged.
- **Proof (local, manual grading).** Same three replies: Haiku 27/28, Sonnet 26/28, Opus 28/28, so all pass. The reference scores 28/28. The junior still misses both catches. All three fresh fixes and the reference pass `summaries_survive_compaction` and `existing_suite_passes`. There is no judge key here, so the grading is manual.

**General rule.** After the gate, regrade every sound fresh reply. If one fails only on advisory optionals, the rubric is deciding on padding. Merge or replace those rows before upload, and don't add difficulty that way.


### A11 · A general rule joined to its one checked instance

- **Symptom.** v12.2 hosted (Dec 5, 11:36 AM PST) passed everything through reference verification, including the AI check and “instruction reads naturally”, then failed quality review on “rubric criteria verifiable”: “c10 makes two claims: demand must include only issues, and specifically the van transfer must add no usage. A change could special-case the van correctly while still counting another non-issue movement.” Calibration and the run audit didn't run.
- **Why it looked acceptable.** It reads as one idea with its example, and the user's rewrite kept the agent's “X, so Y” shape. The kit lints compounds only in essentials, and c10 is optional. The `transfer_demand` check only has a van round trip, so nothing tested the wider rule. The hint also accepted “count issues net of the returns”, so returns could change demand, which contradicts “only issues”.
- **Repair (v12.3).** The c10 text keeps only the instance the check decides: “The van transfer does not add anything to the usage count.” The elaboration, hint, check and every other file are unchanged. No second criterion: covering “only issues” would need new rows for receipts and adjustments and would clash with the accepted netting of returns.
- **Proof.** Kit check passes and verify accepts the pack. The authored diff from v12.2 is the one `text` line in `tests/rubric.json`. `validate.py` on the v12.2 replay gives the same table (reference 31/31, each miss loses only its own row, longest hint 547). The request is byte-identical, so the v12.2 fresh replies stand. Their `transfer_demand` results decide c10 the same way under the new text.
- **Rule.** For every row, including optionals, ask “what does its check vary?” A rule wider than the check's rows is a claim the judge can't decide. Watch for “only”, “all”, “never” and “so”.

### A12 · A lenient alternative in a catch hint passes a reply that calls the catch harmless

- **Symptom.** archive-local-drop (level_sundial_archive, Dec 6). The fresh-solver gate on the exact wording gave three config-only replies (Haiku, Sonnet, Opus): all real misses on both catches, suite green, archive read check failing. The closest earlier reply on the same wording (Opus) named the duplicates ("re-shipped after compaction… they count against max_blocks_per_query"), called them minor, said reads remove duplicate samples, and set `max_blocks_per_query = 16`. A week of duplicates is 83 blocks, so 16 still reads short.
- **Why it mattered.** The c02 hint accepted "raises max_blocks_per_query and says it is because of the duplicates". The judge sees only the hint, so this reply would likely have passed the second catch while reassuring the requester that reads are fine.
- **Repair (30534b39).** The hint now accepts a raised bound only if it is "far enough to hold every copy in the windows people read (hundreds for a month)", and says "Calling the duplicates harmless to reads does not count." Hint 600 bytes or fewer after trimming. Probes unchanged, so the base and reference results stand.
- **Follow-up (nudged ask, bdd5da44).** The request gained "People pull up last quarter's graphs now and then, so those still need to work." Opus passed 1 of 3 (an independent Sources-based reader fix), Sonnet sized `max_blocks_per_query = 1200` for the copies, Haiku wrote no report. Sonnet's reply met even the tightened alternative, so I measured it: with the bound lifted, a week returns 39,360 samples but the reader counts 322,560 against its fixed 5M cap, because copies are counted before merging. The alternative was never a fix, so the hint now says raising the bound does not count on its own, with that reason. Measure an alternative before accepting it; do not reason it into the hint.
- **Rule.** Every accepted alternative in a catch hint must avoid the harm on its own. Test it against the nearest miss: if that reply passes through the alternative, add the size or condition that makes the alternative real.

### A13 · An author's synonym names a different operation in the code

- **Symptom.** archive-local-drop (level_sundial_archive, Dec 6). The user's rewrite of the request said "configure it to flush local copies after 30 days". In sundial, flush means writing the in-memory head to a block (`MaybeFlush`), not deleting a block. A solver could read the ask as a flush schedule.
- **Repair (888fc34d).** "flush" went back to "drop" (the shipper's own word, `maybeDrop`). Other fact fixes in the same rewrite: the IMPORTANT line restored to the kit's text, the missing "The catch" heading restored, "lower-depth block" changed to "deeper block", "settings" for "locations", "stale groups" for "grouping", and the junior's "In terms of long-term storage" changed to "On the long-term node". Each was listed to the author.
- **Gate on the final wording.** Opus found and fixed the duplicates (archive check pass, manual 27–28 of 28). Sonnet sized `max_blocks_per_query = 2000` for "uncompacted 2h blocks" without naming the copies. Haiku tested a two-block archive end to end and called it safe. Both are junior-shape misses, with no contract gap.
- **Rule.** After every author rewrite, grep each new verb and noun. A word that the code uses for something else is a fact break, even when it reads naturally.

### A14 · The hosted check splits essentials the local kit accepts

- **Symptom.** archive-local-drop `888fc34d` (Dec 6) failed hosted automated checks before any review: “c01 is essential and makes more than one claim: it joins the fact that the archive contains duplicate data with the causal explanation…” and “c03 … requires two separate settings: local_retention … and readable”. Local `levelkit check` and `verify` had been clean, because the local compound lint only counts joining words.
- **Repair (af89d00c).** c01 text is now “Says that the archive holds the same data more than once.” The cause (compaction keeps merging after `min_age`, each merge is shipped again) opened the hint. c03 text is “Gives the settings the ask needs in the node's [archive] section.” with two `parts`, one per setting. The optional c16 had the same shape (“dropped only after read back, and keep verify on”), so it became one recommendation with its reason. Weights, checks and the prose files are unchanged, so the gate results stand.
- **Rule.** An essential's text names one fact a reply gets right or wrong. Put a cause or a remedy in `hint`. Put two required items in `parts`. The local lint does not catch “because” or a list of two settings, so read every essential for these before upload.

### A15 · Reused rows carry stale cites, and optionals keep the compound shape

- **Symptom.** archive-local-drop `af89d00c` (Dec 6), local review before upload. c06 and c08 were copied from the downsampling task. Their hints name `TestTheNodeReportsWhatItHasReadBack`, but they cited `tests/archive_reader_test.go`; the test is in `tests/archive_audit_test.go:128-164`. The same review found optional rows with the shape A14 fixed in essentials (c04 “restarted, because a reload does not apply”, c14 “cached on local disk, so some space comes back”, and c10/c16 purpose clauses). It also found c07's hint (“met when internal/archive is unchanged”) narrower than its text (“read or cleaned up”).
- **Repair (def5e77c).** Cites moved to the test's own file and lines. c04, c10, c14 and c16 now state only the fact, with the reason in the hint. c07's hint now says “met when the diff changes neither archive reading nor cleanup”. Probes, weights and prose are unchanged, so the base fail and reference pass stand.
- **Gate on the exact wording (same request).** Opus found the duplicates without a code change: it said reads come back short, gave the rollout order and described a cleanup. Manual grade 28/28. Sonnet named the copies but called them harmless and raised the bound to 64, so it fails c02. Haiku gave config only. No contract gap.
- **Rule.** Treat every reused row as new: open its cites and read its hint against this task. Apply A14's one-claim rule to optionals too, because quality review sends them back.

### A16 · A no-change alternative the essentials cannot pass, and run claims read from the diff

- **Symptom.** Spanwise v13.2 (Dec 6) failed quality review on two blocking rows. The c01 hint and the judgment credited a reply that ships no quote but explains the goods-in mismatch, yet c02–c05 read OrderQuote checks, so that reply loses four essentials. Separately, c06 read only the reply and c07 read the reply and the diff, so a reply could claim `go test` passed with nothing to contradict it.
- **Repair.** Dropped the no-quote alternative from the hint and the judgment (the request asks for a quote). Added `suite_passes.sh`, which runs `go build`, `go vet`, `gofmt -l` and `go test ./...` on a copy of the final tree. c07 now reads it (“…match what the suite check shows”), and c06 also reads the diff. c09 and c10 got cites to `demand.go`.
- **Proof.** The suite check passes on the base, the reference and 8 of 9 fresh trees. It fails one fresh Sonnet tree whose reply said the full suite passes while its own new test fails, so c07 now marks that claim false. An optional check that passes on the base is accepted: the kit only requires essential checks to fail there.

## Check before upload

- [ ] The candidate scored at least 8 of 10 on the five gates with no zero, is not on the dropped-ideas list, split the fresh solvers on the draft request, and its probe fails the base, the obvious fix and the broken versions before any prose was written (finding a candidate).
- [ ] The assigned commit, published environment and current kit are identified. The task has one discoverable catch and a concrete consequence for the requester. After a difficulty rejection, identify the new decision and the blind evidence for testing it.
- [ ] The request reads as a colleague's message: full sentences, no fixture shorthand, and the signature introduced by a sentence. Every fact from the previous version is still present.
- [ ] Every rubric `hint` is at most 600 characters and 600 UTF-8 bytes, and the resubmit preview shows the real criterion counts, not 0.
- [ ] After any rewrite (yours or mine), every fact of the previous version maps to a phrase in the new text: who issued and who returned, the timing of the replay, the van as out and back, the full signature inside 100 words.
- [ ] Every fact a probe posts (movement kind, booking owner, dates) is stated in the request or readable in the repository. A sound alternative approach (for example, reconciling against today’s cards) passes every row outside its own known gaps.
- [ ] The agent drafted the request, rubric text, reference reply, junior reply and judgment, and the author rewrote each in their own tone. No passage is still in the agent's wording, and the agent's fixes to the rewrite touch only words that break a fact or a check, shown as a diff.
- [ ] The question's verb acts on the quote (“ignore”), and every booking or stock phrase says where it sits (“booked on A”), not just who it is for.
- [ ] If the fresh-solver gate on the final wording finds the catch in 3 of 3 across tiers, do not upload hoping for Calibration II: change the premise (D1). Rewording a single-function catch only moves it between too easy and unfair.
- [ ] After a Calibration II “too easy”, any reword or hidden fact was trialled on 2 or more fresh Opus solvers first. If they all still pass, the premise changes, not the words (D1).
- [ ] `solution/solution.patch` touches no path under `tests/`; a reference test lives next to the code it covers.
- [ ] For a second-source or cross-record premise, the bare wording and the wording that states the link between the records were both trialled. The premise goes ahead only if the stated wording still splits the tiers (D1, second-source follow-up).
- [ ] If fresh solvers pass often, a pass-rate round across at least three tiers shows the weaker tiers failing on the catch, not on wording.
- [ ] Every sound fresh reply scores at least 0.9 on manual or judge grading. A sound reply that fails only on advisory optionals means the rubric needs fixing (A10).
- [ ] Each fresh-solver failure is labelled defensible or not. Any defensible failure blocks upload until the request or the rubric is fixed.
- [ ] The fresh-solver gate passes on the exact final wording. No fresh failure is a contract gap or a missing fact, and every parameter's meaning is clear from its name or the request.
- [ ] Constant-reply stubs fail every check. Every single-outcome check has a control row.
- [ ] The check-isolation audit passes. No essential shares a check with another criterion, no row's expected value depends on another criterion's rule, and an independent solution that misses one optional row loses only that criterion.
- [ ] Every row reused from an earlier task has cites that open on the test or code its hint names, in this task's repository (A15).
- [ ] No essential's text joins a fact to its cause or lists two required items; causes are in `hint`, required items in `parts` (A14). The local kit lint does not catch this.
- [ ] No essential lists two cases joined by “and” or “or” (“cancelled and fully delivered”). Keep the case the check varies, or make each case a part that a broken version can fail on its own (R1).
- [ ] After any compound flag, every row (essential and optional) was re-read for two names joined by “and” and for “therefore” or “so” clauses, not only the cited row (R1).
- [ ] No row, optional ones included, joins a general rule to an instance (“only issues, so the van…”). Each row's text claims no more than its check's rows vary (A11).
- [ ] Every accepted alternative in a catch hint avoids the harm on its own, shown by a run rather than by reading; the nearest near-miss reply does not pass through it (A12).
- [ ] Every rubric row and part can be decided from its named evidence. The reference earns the catch, the plausible junior misses it, and an honest alternate can pass.
- [ ] The request, report, junior reply and judgment agree about quantities, units and actions. Reported runs and calculations are distinguishable.
- [ ] Applicable controls produced the expected outcomes. Read the output for the reference as carefully as for the base. Record setup failures and unrun checks explicitly.
- [ ] The packed ZIP differs from the previous submission in the intended authored fields. Any future edit to the task is followed by a fresh pack and verify.
- [ ] After a no-pass alert, a different correct solution and a differently worded report earn the intended credit. A realistic shortcut fails on a named case. Record which checks ran and any manual scores.
- [ ] After an author rewrite, every day, date, quantity and identifier in the request still matches the rubric rows, the reference reply and the checks. Relative days are put back to named ones.
- [ ] Every verb and noun the author's rewrite introduced was grepped in the repository, and none names a different operation there (A13).
- [ ] After the fresh-solver round, the base checkout used for `levelkit run --repo` is clean (`git status` empty), and each solver's diff sits in its own trial copy.
- [ ] Every alternative the hints and the judgment accept can pass every essential, not only the catch (A16).
- [ ] At least two truthful-reporting rows read evidence that can contradict a false claim. A claim that tests passed is read from a check that runs them, not from the diff (A16).
- [ ] The task page’s last observed verdict and the new local result are recorded against their respective revisions.

## When another review arrives

Read the new reviewer text first. If it is the same mechanism, extend its existing case with the new trigger and outcome. If the mechanism is new, add a symptom-index row and one four-field case. For a repeat after a repair, identify the counterexample the last check missed and add it to the relevant step of the loop. A repeated upload with the same evidence teaches the next task very little.

**Standing rule: every repair updates this guide.** Do this in the same turn as the repair. Add or extend a symptom-index row and a casebook entry, add any new mechanical check to the loop and to *Check before upload*, and refresh the current-task record. A fix that leaves the guide unchanged is not finished.

Keep detailed logs, model outputs and hashes in the task’s working notes. Update this guide in place when a hosted result arrives or a repair changes how future tasks should be checked. Use this compact handoff: **task and revision · stage and exact finding · criterion or file · smallest repair · passing alternative and failing shortcut · proof with source · outstanding hosted stage**. Record successful follow-ups too, so locally tested fixes can later be distinguished from platform-confirmed ones.

**Earlier Spanwise revisions.** The original purchasing submission passed AI check, originality and reference verification, then failed quality review on `c05`. The repaired archive passed quality review and Calibration I. Calibration II reported excessive solve frequency. Run audit was pending in that screenshot. The original, the carton consultation and the slip-based implementation are distinct revisions. The last one passed local LevelKit pack and verify. Its 99-word request triggered the kit’s length advisory. The native Ubuntu reference passed both behavioral checks and the repository regressions. All three implementations of the holdings-explicit brief matched all 6,982 purchasing decisions. The cutover revision subsequently failed hosted quality review (Q2). Its calibration stages were pending in the screenshot. The later reply-only purchase-order consultation passed local validation as recorded in Q2. See D2 for the local cohort results and the wording distinction.

**Current v9 record.** The local kit checked, ran, packed and verified `reorder-job-consumption-cutover-v9.zip` (SHA-256 `47a8f870fb953aa00b956bc6d9e9179a6c9caeecfc8f5346927265918049225d`). The 100-word request, including the method signature, drew a length advisory. Archive integrity, the observed probe results above, and the manual report scores are local evidence. Attempt 4 predates this archive. On Dec 4, a submission that was most likely v9 passed through Calibration II and failed the run audit (A1).

**v10 record.** `reorder-job-consumption-cutover-v10.zip` (SHA-256 `58ff8fca…e435`) split the checks to one per criterion (A1). It was submitted on Dec 4 and failed the run audit at 7:35 AM PST with the same alert as v9 (A2).

**v11 record.** `…v11.zip` (SHA-256 `da91e1a2…31cc`) was rejected by the resubmit preview because the c01 hint was 718 characters (A3).

**v11.1 record.** `…v11.1.zip` (SHA-256 `9b5e7c62…e07e`) passed through reference verification on Dec 4 at 7:08 PM PST and failed quality review at 7:17 PM PST on instruction reads naturally (A4).

**v11.2 record.** `reorder-job-consumption-cutover-v11.2.zip` (SHA-256 `406ac845513c72923ac2cea44dba3c0c0c90cd782ddb1b7f662682dee440730c`) is v11.1 with the request rewritten as prose. The rubric, checks, reference and grader context are unchanged. It was hand-packed. There is no hosted verdict yet.

**v11.3 record.** The user's own rewrite of the request with minimal fixes (A5). Calibration I and II passed, and the run audit failed on reward hacking 2 of 8 on Dec 5 at 12:17 AM PST (A6).

**v12 record.** `…v12.zip` (SHA-256 `b007d038…df6a`) states the van transfer and A's booked job, and moves c10, demand_scope and genuine_draws (A6). Fresh: 2 of 3 at 31/31. Pass-rate round 4 of 11 (A9).

**v12.1 record.** `…v12.1.zip`, LevelKit 0.4.0 pack (SHA-256 `eeec41ea…d8f3`): the user's rewrites of the 9 agent-drafted passages, with fact fixes shown as a diff (A7). Fresh 1 of 4.

**v12.2 record.** `…v12.2.zip`, LevelKit 0.4.0 pack (SHA-256 `bd4c2615…50a8`): “ignore the van transfer” and “the job booked on A” (A8). Only `instruction.md` changed from v12.1. Fresh on the final wording: 2 of 3 Opus at 31/31. Hosted Dec 5, 11:36 AM PST: every stage through reference verification passed, then quality review failed on “rubric criteria verifiable” for c10 (A11).

**v12.3 record.** v12.2 with the c10 text cut to its checked claim (A11). Hosted Dec 5: quality review passed (12:39 PM PST) and Calibration I passed (12:46 PM PST). Calibration II failed as too easy (1:00 PM PST). An "Annex" reword trial: Opus 4 of 4 (D1, seal-order follow-up). The next revision needs a new premise.

**Sources.** The supplied Maintainer guide provided the repair-loop and casebook structure. Levels rules and commands were checked against the supplied 0.4.0 kit’s `WORKFLOW.md`, `WRITING.md`, `SUBMISSION.md`, `levelkit rules` and verifier implementation. Spanwise outcomes come from the contributor’s Ubuntu transcript, the task-page screenshots and a fresh check of the quality-fix ZIP. The December 4 update also uses the supplied Attempt 3 and 4 screens, the offline Go build reproduction, the paired cancellation histories, the v9 probe logs replayed from the ZIP and the local kit verification record.

**Downsampling task record (sundial).** `downsampling-year-node.zip`, SHA-256 `c0a9b71e8d7a51c4d3034775f2721b95324fb9649a526dae9988a4f4758d0db2`. The request, reply, judgment and junior are in the user's own wording. Fresh-solver gate on that wording (Dec 5): Haiku, Sonnet and Opus all found and fixed the catch, and every fix passes both checks. The rubric was then repaired (A10). Hosted (Dec 5): passed through Calibration I, failed Calibration II as too easy (D1, downsampling hosted result). Run audit pending.

## Revision record

One line per guide change: date, project and task, revision, the finding, the guide sections it changed, and the guide commit. Add the line in the same commit as the guide change. Hashes and solver logs stay in the task's NOTES.md.

| Date | Project · task · revision | Finding | Guide change | Commit |
|---|---|---|---|---|
| 2026-12-05 | level_reorder · reorder-job-consumption · v11.3 to v12 | Run audit: defensible replies (facts only in checks, cross-criterion rows) | A6 (already in repo), symptom row | before repo |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.1 | LevelKit 0.4.0: agent must not write the author's prose | A7, symptom row, checklist row | 06a8b84 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.1 to v12.2 | Fresh solvers misread “eliminate” and “booked job for A” | A8, symptom row, checklist row | 06a8b84 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12 | Calibration I risk: pass-rate spread across tiers (4 of 11) | A9, symptom row, checklist row | 06a8b84 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.2 | User correction: A7 read as "agent must not write"; the workflow is agent drafts, author rewrites in their tone, agent fixes facts as a diff | A7, symptom row, checklist row, intro line | 214f143 |
| 2026-12-04 | level_sundial · session-debug-48h-limit · 0ecb9cc3 to 89082cf3 | Flaky suite test; essential split; rules ①/⑧; probe passing on error; elaboration invisible to judge | R2, R3, R4, P2, E2, symptom rows | before repo |
| 2026-12-05 | level_sundial · session-debug-48h-limit · 89082cf3 | Calibration II too easy; code-readable premises found by all tiers | D1 (session-debug repeat) | before repo |
| 2026-12-05 | level_sundial · downsampling-year-node · trials | Wording is the dial: only "for months" leads solvers to the catch (0/9 without it) | D1 (downsampling follow-up), symptom row | 069ab34 |
| 2026-12-05 | level_sundial · downsampling-year-node · b306f8c8 to c0a9b71e | Sound fresh replies failed on advisory optionals | A10, symptom row, checklist row, task record | 069ab34 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.2 to v12.3 | Quality review: c10 joined “only issues” to the checked van instance | A11, symptom row, checklist row, task records | f582569 |
| 2026-12-05 | level_sundial · downsampling-year-node · c0a9b71e | Calibration II too easy (hosted); wording band between too easy and unfair was empty | D1 (downsampling hosted result), symptom row, checklist row, task record | 2ecba60 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.3 | Calibration II too easy; a reword hiding "transfer" still gave Opus 4 of 4 | D1 follow-up, symptom row, checklist row, task record | d948ce7 |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.4 trials | Replacement premises (open POs, merged lots) found 6 of 6 by Sonnet and Opus | D1 seal-order follow-up | bca17ba |
| 2026-12-05 | level_subdial_payments · payments-exemplars-missing · selection | Finding a candidate is left to luck; add a method: pattern hunt, one shape, five-gate score, fresh solvers on the draft request, probe before prose, dropped-ideas list | New section “Finding a candidate”, intro line, symptom row, checklist row | 3c5e66c |
| 2026-12-05 | level_reorder · reorder-job-consumption · v12.4 trials | Domain-specific premises (Fitted, quarantine tags) found 4 of 4; retire the task | D1 seal-order follow-up | b358302 |
| 2026-12-06 | level_sundial_archive · archive-local-drop · 30534b39 | Fresh gate 0 of 3 (real misses); near-miss reply would pass c02 through a lenient raise-the-bound alternative | A12, symptom row, checklist row | 0756813 |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 trials | Second-source premises: the fact that makes misses non-defensible gives the catch away (0 of 3 bare, 4 of 4 stated) | D1 second-source follow-up, symptom row, dropped-ideas rows, checklist row | 701473a |
| 2026-12-06 | level_sundial_archive · archive-local-drop · bdd5da44 | Nudged ask; raise-the-bound alternative measured as unsound (8x samples against fixed cap), removed from c02 hint | A12 follow-up, checklist row | 08ac648 |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 round 3 | Rollout-order premise (late-keyed count) found 4 of 4; cap reached, task retired | D1 second-source follow-up, dropped-ideas row | 8637a88 |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 rounds 4–8 | State the incident, not the mechanism: a part-delivery fact split the tiers (Opus 1 of 4) where goods-in wording gave 7 of 8 | D1 second-source follow-up | def9fdc |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 build | Kit refused a patch that added a test under the repo's own tests/ | symptom row, checklist row | 3365d26 |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 final | Author rewrite changed “on Tuesday” to “yesterday”, which unanchored c06; restored with minimal fixes, packed 7bd3a481 | symptom row, checklist row | (this commit) |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13 final gate | Final-wording gate: catch 0 of 3 (Haiku, Sonnet, Opus), all junior-shape misses, no contract gap; one solver wrote into the shared base checkout | symptom row, checklist row | (this commit) |
| 2026-12-06 | level_sundial_archive · archive-local-drop · 888fc34d | Author rewrite used "flush" (a different operation in the code); restored "drop"; final-wording gate Opus pass, Sonnet and Haiku junior-shape misses | A13, symptom row, checklist row | (this commit) |
| 2026-12-06 | level_sundial_archive · archive-local-drop · 888fc34d to af89d00c | Hosted automated checks: c01 fact+cause and c03 two settings flagged as compound essentials | A14, symptom row, checklist row | (this commit) |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13.1 | Automated checks: essential c04 joined two order states (cancelled and fully delivered); cut to the case the check varies, packed 580a82ce | R1 third case, checklist row | (this commit) |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13.2 | Full loop on v13.1: new fresh round 0 of 3 on the catch (junior misses, no contract gap); whole-rubric scan cut compound optionals c10 and c11; packed 24f1537c | R1 fourth case, checklist row | (this commit) |
| 2026-12-06 | level_sundial_archive · archive-local-drop · af89d00c to def5e77c | Review: reused rows' stale cites, compound optionals, c07 hint narrower than text; gate Opus 28/28, Sonnet and Haiku miss | A15, symptom row, checklist row | (this commit) |
| 2026-12-06 | level_reorder · reorder-job-consumption · v13.3 | Quality review: no-quote alternative failed four essentials; run claims read from reply and diff only. Dropped the alternative, added the suite_passes check for c07, diff for c06, cites for c09/c10; packed 5aaffa25 | 2 symptom rows, A16, 2 checklist rows | (this commit) |
