---
name: review-pr
description: Review a GitHub pull request or base-to-head change set for actionable defects, data integrity issues, silent failures, incomplete migrations, and tests that can pass for the wrong reason. Use when asked to review, audit, red-team, or verify a PR or branch before merge. This is a change-set review, not a full scientific review of decision-grade experiment designs, results, or campaign memory; use review-experiment separately when those are in scope.
---

# Review PR

## Choose the reviewer before reading the diff

If you helped plan or write the change, resolve the review target and hand it to a fresh
session or sub-agent before inspecting the patch. Use the same isolation for a requested
independent review, a merge gate, a reversal of prior project memory, or a review that
depends on subtle provenance or artifact consistency. A clean checkout isolates files. The
fresh reviewer must also start without the authoring conversation.

Pass the repository, pinned base and head, PR number if available, and the user's review
criteria. Leave hypotheses, expected findings and prior conclusions out of the handoff.
A fresh reviewer can proceed directly. For quick triage in the authoring session, disclose
the shared context. If an explicitly requested independent review cannot be isolated, say so.

## Scope

Review the pinned change set: completeness, interfaces, migrations, tests, documentation,
regressions, and PR claims. Inspect external evidence only to verify a load-bearing PR claim
or boundary contract. If the PR publishes a decision-grade experiment design, result, or
campaign-memory update, also run `review-experiment` independently against the process
context and source artifacts, recording both the PR head and artifact-producing source SHA.
Combine only after both passes:
deduplicate root causes, preserve both sets of evidence and unresolved disagreements, and use
the base/head comparison to separate introduced defects from pre-existing limitations.

**Step 1 — Fetch PR context:**

Check whether the user provided a PR number or URL. If yes, use the available GitHub
integration or the `gh` CLI to fetch PR metadata first, including the immutable endpoints:

- `gh pr view <number> --json number,title,body,url,baseRefName,headRefName,baseRefOid,headRefOid`

Then fetch the named files and patch for that base/head pair. In a local clone, use
`git diff --name-only <base-sha>...<head-sha>` and `git diff <base-sha>...<head-sha>`.
Without a local clone, use a GitHub comparison addressed by those SHAs or clone the
repository. Do not use a moving `gh pr diff` as though it were pinned.

If the user supplied base and head refs, a branch comparison, or two SHAs without a PR,
resolve them to immutable SHAs and review that pair directly. Treat that comparison as the review target. Only list open PRs when no review target was supplied at all.

**Pin both ends of the diff.** Record the base SHA and head SHA from PR metadata or the
resolved comparison refs. Read
from `git show <head-sha>` and compare `git diff <base-sha>...<head-sha>` rather than using
the working tree or a later live diff. State both SHAs in the output. Anything executed must
run against the pinned head in a throwaway checkout. Before finalising, fetch the PR metadata
again. If either endpoint moved, restart on the new pair or clearly report that the review
covers the old pair. A result from an unpinned or moving tree is uninterpretable.

**Step 2 — Enumerate what the PR claims:**

Before hunting for smells, write down what the diff asserts without saying so. A PR is a set
of implicit claims: this flag reaches the trainer, this test fails if the guard is removed,
this scorer is deterministic, this migration touched every site, this column exists upstream.
Most of them are true. The review is the attempt to find the one that isn't.

Build the list from the diff alone, before you have a theory about what's wrong. A list
written after the hypothesis only contains claims the hypothesis already covers. Keep it to
the load-bearing ones (roughly 5-15 on a normal PR) and rank them by what breaks if the claim
is false.

In your working notes, give each load-bearing claim one of three dispositions: **falsified** (that's
a finding), **verified** (say how, and prefer a check you ran over a passage you read), or
**unverified** (name the check that would settle it). Surface material unverified claims as verification limits. A demonstrated coverage defect belongs in the findings.

**Step 3 — Work the four lenses:**

Read the diff and the surrounding code, applying the techniques in
`references/review_techniques.md`, then examine the claims through the applicable lenses. Keep these as working prompts.

- **Lens 0 — repository and delivery contract.** Does the change obey the repo's own rules:
  repository instruction files such as `AGENTS.md` or `CLAUDE.md`,
  the conventions the surrounding code already follows, one-feature commits, docs kept in
  step with the interfaces they document, the issues it claims to close actually closed?
- **Lens A — the saboteur.** What makes this green for the wrong reason? Take each passing
  test, each clean run, each plausible number, and try to produce a mundane explanation that
  isn't the mechanism the author intends: a fixture standing in for the behaviour, a filter
  that silently drops the failing rows, a default that masks the missing value.
- **Lens B — the statistician.** For any number the PR produces, moves, or relies on: does
  the implementation or PR description say more than the visible estimate, interval, sample
  size, or seed spread supports? Is the comparator the claimed one? Keep this at change-set
  level; route full design and decision-grade statistical validity to `review-experiment`.
- **Lens C — the implementation auditor.** Does the code do what the PR description, the
  commit messages, and the docstrings say it does? Where they disagree, the code is the
  ground truth and the mismatch is the finding.

If a risky claim looks sound, trace it from the caller back to its inputs and record the
assumption on which it depends. Independent evidence can raise confidence. Severity follows
the consequence and likelihood of the defect.

Do **not** read PR comments or linked issue comments during Steps 2 and 3 — reading them first anchors you to others' framing and weakens independent analysis.

**Step 4 — Fetch comments and refine:**

If the target is a branch or SHA comparison without a PR, skip comment fetching and continue
to self-refutation. Use the pinned code as evidence.

Run in parallel:
- `gh pr view <number> --comments`
- For any linked issues (e.g. `fixes #N`): `gh issue view <N> --comments`

Refine your findings using these to:
- Retract or downgrade findings already resolved in prior review rounds
- Treat a claimed resolution as in scope only when its fix exists in the pinned head. A
  comment about a later commit does not resolve a finding against the reviewed pair.
- Distinguish pre-PR reports from post-PR reports in linked issues. **Pre-PR error reports are the motivation for the fix, not evidence against it.** Only post-PR reports are evidence of regressions introduced by this PR.
- Revisit root-cause diagnoses: if the thread shows a proposed fix was already tried and failed, revise the diagnosis accordingly.

**Step 5 — Refute your own findings:**

An adversarial investigation raises the false-positive rate. That is the price of the posture,
and the correction is to turn the same posture on your own output before it ships. Take each
surviving finding and argue the other side: what would have to be true for this code to be
correct as written? Then go and check whether it is.

The refutations that land, roughly in order of how often they do:

- the guard exists somewhere you didn't read - a caller, a decorator, config validation, a CI step
- the input can't reach the state your failure scenario needs
- the behaviour is deliberate and documented somewhere other than where you looked
- you read a version of the file outside the pinned base/head pair
- the test you called circular does reach the real producer, one layer further down

Refute by reading the code you skipped the first time, not by re-reading your own reasoning.
Reasoning that produced a finding will keep producing it.

Then each finding takes one of three exits. Survived its refutation: ships, with the attempt
recorded beside it ("checked the caller in `x.py:40-58`, no guard there") - that line is what
makes the finding cheap for the human to trust. Refuted: does not ship, but the claim it came
from goes into the ledger as verified, since a refuted finding is coverage, not waste.
Neither confirmed nor refuted: ships downgraded and labelled with the check that would settle
it, and never as a Blocker.

This step matters most on a collaborator's PR. Ten findings with three wrong ones in them
reads as gatekeeping, costs the author more time than it saves, and teaches them to discount
the seven that were right.

Write the review for the requester. Draft a contributor-facing comment only when asked.

**Review:**

Help a human reviewer understand what changed, find real defects, and decide where to focus their attention. You are **not** the approver.

We are a data science team. Our PRs touch ML pipelines, data transformations, model serving, evaluation frameworks, LLM-driven agents, and the glue between them. Reviews should reflect that context — data integrity, numerical correctness, eval validity, and model/pipeline behaviour matter more than generic software engineering checklists.

## Principles

- **Evidence over assertion.** Every finding needs a file path and line range (or function name + searchable token). No vague "somewhere in the diff."
- **Uncertainty is fine.** Label speculative findings as such. Include a confidence tag (High/Med/Low). Don't assert bugs you can't prove.
- **High-signal only.** Skip cosmetics. Focus on correctness, data integrity, silent failures, and whether tests/evals actually catch what they claim.
- **Current-run-correct is not enough — flag latent-unsafe paths.** When code is safe only because of how it happens to be invoked (a scorer that pins the validation baseline by convention with no guard against a test baseline; a fill value that's harmless only because eval never indexes it), and a plausible wrong invocation would silently leak, corrupt, or mis-score, that is a finding — sized by its blast radius, not by whether this run tripped it. Verifying the current run reproduces is necessary, not sufficient: say the run is clean *and* flag the unguarded path. This calibration is what most often separates a paranoid reviewer from a lenient one on a decision-grade gate; when in doubt on a gate, escalate the unguarded path rather than down-rate it to a provenance nitpick.
- **Don't hallucinate repo context.** Only assume what's visible in the diff, PR description, or files you've read. If a concern depends on something you haven't seen, ask — don't assert. This includes explanations for observed behaviour: don't assert *why* existing code behaves a certain way without reading it. Verify before putting it in a contributor comment.
- **Verify external references.** If a contributor references another plugin, library, or codebase to justify a design choice, fetch and read it before accepting the comparison. Don't characterise it based on inference.
- **Read beyond the diff.** Use the host's available file inspection and fast text-search
  capabilities, such as `rg`, to examine surrounding code when tracing data flows, verifying
  contracts, or checking for stale references. The diff alone is rarely sufficient.
- **Carry the outside reviewer's disposition — you are usually the only reviewer.** A genuinely different model family rarely reviews our code, so the value has to come from *how* this review is run, not from who runs it. Assume code is safe only by how it happens to be invoked until proven otherwise, and escalate an unguarded path (above) rather than down-rate it because this run didn't trip it. Follow the isolation decision above.

**Large PRs:** For PRs over ~500 lines, prioritise logic and pipeline files over generated outputs, data files, and lock files. State what you deprioritised and why.

## Evidence modes

Use the least expensive mode that can settle each load-bearing claim, and state which modes
the review used:

1. **Source inspection**: read the pinned diff, surrounding code, tests, configuration, and
   repository process rules. Every review uses this mode.
2. **External evidence inspection**: inspect persisted data or run evidence when a PR claim
   depends on something outside the repository. This is distinct from running PR code.
3. **PR-code execution**: run tests, reproducers, or defect injection in a throwaway checkout
   when reading and persisted evidence cannot settle a consequential claim.

### External research evidence

When a load-bearing claim depends on data, models, or run evidence outside the repository,
read [`references/external_evidence.md`](references/external_evidence.md) and follow its
read-only protocol. Do not load it for repository-only reviews. Verify only the PR claim or
boundary contract; independent scientific recomputation belongs to `review-experiment`.

## Throwaway execution checkout

The adversarial stance above is free and applies to every PR. Executing costs time and a
checkout, so spend it where being wrong is expensive: merge-gating PRs, changes to scoring,
eval or data paths, anything whose output feeds a published number, and any PR where a Step 2
claim cannot be settled by reading. A small refactor with green CI doesn't need it. Say which
way you went and why - a review that only read should not sound like a review that ran.

When you execute PR code, use a throwaway worktree, never the reviewed repository's active
working tree:

Put it under your scratchpad directory if the session has one, otherwise a temp path:

```bash
git fetch origin pull/<number>/head
git worktree add --detach <temporary-path>/review-pr-<number> <head-sha>
# run, break, and read in <temporary-path>/review-pr-<number>
git worktree remove <temporary-path>/review-pr-<number> --force
```

A worktree makes source mutations disposable; it is not a process-security boundary. It
shares the host, credentials, network, and Git object store. Treat code, tests, build hooks,
and dependency installers from the PR as untrusted. Run them only inside the host's real
execution boundary, such as its sandbox, container, or disposable VM, with credentials
removed and network disabled unless the check requires it. If that boundary is unavailable
or execution needs new authority, request approval or leave the claim unverified. Never
imply that a worktree alone made arbitrary PR code safe to execute.

`gh pr diff` works on any repo, but the worktree needs a local clone. If the PR is on a repo
you don't have, either `gh repo clone` it first or say plainly that the review was
read-only because the code wasn't available to run - don't quietly drop to reading and
report as though you had run.

Three rules:

- **Never mutate the reviewed working tree.** The author may still be committing into it, and
  a review that leaves a dirty tree behind costs more than it found.
- **Report reproducible commands and their results.** Redact credentials, signed URLs, and
  sensitive arguments. A concrete pass or failure is worth more than reasoning about what a
  test probably does. If you only read it, say you read it.
- **Don't commit, push, or post from the throwaway checkout.** It is for reading and breaking. Fixes and
  comments go to the author, and posting anywhere needs an explicit instruction first.

**Defect injection** is the strongest verification available: introduce the bug a test claims
to catch, and confirm the test fails. The throwaway checkout makes the source edit disposable;
execution safety still comes from the boundary above. Edit the real source, run, then discard
the whole worktree rather than restoring by hand. Prefer editing
source over monkeypatching: `from X import Y` binds into the importing module, so patching the
source module's attribute leaves the test's binding untouched and makes a working guard look
broken. A test that still passes with the defect in place is a finding. Size its severity by
the consequence of the behaviour the test claims to protect; it is a Blocker only when the
unprotected defect is itself merge-gating.

---

## Review techniques

Seven techniques, ranked by value from practice, live in
[`references/review_techniques.md`](references/review_techniques.md), each with the example
that makes it recognisable. Read that file before forming findings.

1. **Question the premise** - does this need to be built, or does it already exist internally or externally?
2. **Trace the data flow end-to-end** - follow one value from entry to final use; the silent drop is in the middle.
3. **Additional checks** - weakened tests, stale references, outputs not derivable from inputs, orphaned artifacts, environment assumptions.
4. **Is the change COMPLETE, not just correct** - grep the concept's old form repo-wide; hunt the green test pinning the old contract; treat docs as callers.
5. **Can this test actually fail** - circular assertions, silent skips, break it on purpose.
6. **Complexity compensating for wrong architecture** - trace defensive clusters back to the constraint that forces them.
7. **Implicit contracts at system boundaries** - inspect the artifact the code consumes; don't trust its variable names.

---

## Output format

Open with the pinned base and head and whether the reviewer had independent context.
Lead with actionable findings in severity order. Close with the checks you ran, their
results, and any material limits. If no finding survived verification, say so.

For each finding, check the behaviour at base and head and label its origin.

- **Introduced regression** covers a defect the change adds or makes worse. Name the
  behaviour that differs at head.
- **Incomplete fix** covers a defect already present at base that persists within the
  change's stated scope. Identify the claim and the case it misses.
- **Unrelated pre-existing issue** covers behaviour already present at base and outside
  the change's scope. Mention it briefly as a follow-up if it warrants action.

Give the location, triggering condition, consequence, evidence and smallest useful
correction. Include the countercheck that ruled out a plausible alternative explanation.
If origin or impact is uncertain, identify the missing evidence. Severity is a separate
judgement: use Blocker for a likely merge-gating defect, Important for meaningful
correctness or coverage failures, and Suggestion for lower-impact improvements.

Keep the claim ledger, change map and lens notes as working material. Include them when
requested or when they help the reader decide what to do. Assess contributor engagement
only when requested or when evidence from the PR discussion bears on a review decision.
Ground that assessment in specific responses and changes.

---

## Contributor comment

After the reviewer has discussed and finalised the review findings, they may ask for a contributor-facing PR comment draft. When drafting:

**Tone and format:**
- Human, collegial. No corporate speak, no jargon walls, no em dashes. Write like a maintainer, not a review bot.
- Plain paragraphs, not bold headers or bullet walls. Numbered lists are fine for questions. A PR comment that looks like a structured report reads as agent-generated.
- Be direct about problems without being condescending. Nudge the contributor to discover issues themselves ("try switching notes during a chat session and see what happens") rather than stating the bug.
- Acknowledge what works briefly and specifically, but be careful what you reinforce.

**Structure:**
- Lead with findings that would change the entire approach. Save smaller items for later.
- Ask before telling. "What does X do in the existing flow?" reveals more than "you're missing X."
- Keep it short. One paragraph of substance, a few pointed questions.
- End with something specific, not a generic closer.
- Match guidance depth to evidence of effort. Genuine codebase engagement gets specific technical pointers. Low engagement gets comprehension questions first. Don't prescribe architectural solutions before verifying the contributor understands the current architecture.

**Low-engagement multi-round PRs:**
- If comprehension hasn't been demonstrated after one or more rounds, lead with: "Before we go further, can you walk me through the main architectural decisions in this PR and why you made them?"
- Don't give further findings until you have an answer.
- Questions with no Googleable answer (e.g. "why did you put X here rather than Y?") reveal understanding better than questions with obvious answers. If the contributor doesn't engage, that is itself the signal.

**Probing questions:**
- Test whether the contributor understands the existing code, not just whether they can fix a specific line.
- Don't ask questions you've already answered in the comment.
- If the PR description already explains a choice, don't re-ask about it.

---

## What to skip

- **Cosmetics.** Don't comment on naming, formatting, or style unless it causes confusion.
- **Style and visual comments when architecture is unsettled.** If structural findings are still open (wrong component boundary, duplicated pipeline, missing abstraction), defer CSS and layout feedback to a later round. Flag them internally but don't raise them — the structure may change and the style discussion becomes moot.
- **Generic checklists.** Don't mechanically run through security/auth/deploy/rollback checklists unless the PR actually touches those areas. Irrelevant checklist items are noise.
- **Merge risk summaries.** The findings speak for themselves. Don't add a "safe to merge" / "needs changes" label — that's the human's call.
- **Boilerplate sections.** If a section would be empty or trivially "N/A", omit it entirely.
