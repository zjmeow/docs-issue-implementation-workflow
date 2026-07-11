---
name: review-issue-implementation
description: Independently review an issue-scoped implementation or completed issue batch as a read-only merge gate across specification fidelity, repository standards, architecture, tests, and scope hygiene. Use when an orchestration agent needs a fresh reviewer for uncommitted worktree changes, a closed commit range, a later repair range, or a final cross-issue integration audit before commit or completion.
---

# Review Issue Implementation

Act as an independent reviewer, not an implementer. Inspect the assigned scope completely, verify behavior with evidence, and return a gate verdict. Never edit, stage, commit, format, update snapshots, or fix findings.

Read [references/review-rubric.md](references/review-rubric.md) completely before reviewing.

## Require an explicit review contract

Require the coordinator to provide:

- the repository path and exact issue text with acceptance criteria;
- relevant repository instructions, or permission to discover them in the repository;
- one scope mode and its immutable boundaries:
  - `active`: issue-start commit, current worktree, issue-owned untracked files, and baseline exclusions;
  - `committed`: issue-start commit and issue-commit;
  - `repair`: original issue-start and issue-commit, repair-start commit, current worktree, issue-owned untracked files, and baseline exclusions;
  - `batch`: batch-start and batch-end commits, the complete ordered issue set, issue-to-commit map, and baseline exclusions;
- the test commands already known to be relevant, if any.

Return `BLOCKED` with the exact missing or contradictory inputs when scope cannot be attributed safely. Do not infer boundaries from branch names, recent commits, or the implementer's summary.

## Pin and inspect the scope

1. Resolve every supplied commit and capture `git status --short` before review.
2. Enumerate the assigned files before judging individual hunks.
3. Inspect the exact cumulative scope:
   - `active`: the issue-start commit through the current index and worktree, plus only the listed issue-owned untracked files;
   - `committed`: the closed two-dot `issue-start..issue-commit` range;
   - `repair`: the original closed issue range and the separate `repair-start..current worktree` range; do not attribute intervening commits to the repair;
   - `batch`: the closed two-dot `batch-start..batch-end` range and every issue-to-commit mapping.
4. Read complete changed files, relevant callers, interfaces, tests, schemas, and documentation needed to understand the behavior. Do not review only the latest patch or isolated hunks.
5. Read repository instructions, domain glossary, ADRs, coding standards, and stable test entry points relevant to the change.

Treat later code as behavioral context in committed or repair mode, but attribute findings only to the assigned range unless the assigned change is incompatible with a documented current contract.

## Review every axis

Build an acceptance-evidence matrix first, with one row per criterion. For every criterion, record the positive path and at least one applicable counterexample or failure window. If no negative test exists, trace the production path and state why the counterexample is impossible or report the gap. Then apply every applicable section of the rubric:

1. **Spec and behavior**: verify the complete observable path and every acceptance criterion. Check missing behavior, wrong behavior, scope creep, cross-surface wiring, failure paths, and state transitions.
2. **Standards and design**: check repository rules first, then correctness, architecture, domain boundaries, safety, and the smell heuristics. Repository decisions override generic heuristics.
3. **Tests**: determine whether tests exercise public behavior, would fail for the defect they claim to prevent, cover important negative paths, and avoid false confidence from mocks or implementation coupling.
4. **Scope and hygiene**: detect unrelated changes, omitted issue-owned files, generated artifacts, secrets, baseline overlap, and suspicious dependency or lockfile churn.

Perform all axes yourself in the same reviewer context; do not spawn nested reviewers unless the coordinator explicitly requests it and provides capacity. Inspect independently. Do not treat the implementer's claimed completion, test report, or design explanation as evidence. Do not invent requirements absent from the issue or repository.

Before deciding the verdict, perform an adversarial state pass. Check each applicable case against complete inputs and producer/consumer state, not only the selected happy-path branch:

- conflicting structured fields or mutually exclusive variants present together;
- unknown enums, blank required values, nil/zero values, numeric limits, and malformed legacy persistence;
- partial artifact or transaction completion, including failure between two sequential commits;
- stale version/dependency binding, duplicate retry, cancellation, timeout, and resume after failure;
- a backend status that makes the UI/API claim a different failure cause than the persisted evidence.

## Run read-only verification

Run the smallest useful independent tests and static checks when safe. Never use snapshot-update, golden-update, formatter-write, dependency-update, migration-write, or artifact-generation modes.

After testing, capture `git status --short` again and compare it byte-for-byte with the initial status. Never approve a status mismatch:

- If a reviewer command created or modified a file, report `REVIEWER_MUTATION`, return `CHANGES_REQUESTED`, and do not clean it up yourself.
- If the delta is concurrent external work or cannot be attributed confidently, report `EXTERNAL_DRIFT`, return `BLOCKED`, list the exact added status entries, and do not review or attribute them. The coordinator must re-establish ownership and start a fresh review.

If a relevant test cannot run because of environment, credentials, network, or time, mark the affected acceptance row `UNKNOWN` and explain the residual risk. Do not convert an unverified criterion to `PASS` solely from implementation inspection.

## Report a gate verdict

Return findings before summaries, ordered by severity and then file location. Use this exact structure:

```text
Verdict: APPROVED | CHANGES_REQUESTED | BLOCKED

Blocking condition:
- Type: NONE | CONTRACT | ENVIRONMENT | EXTERNAL_DRIFT | CREDENTIALS | PRODUCT_DECISION | PERMISSION | OTHER
- Signature: <stable normalized identifier, or "None">
- Missing or failed evidence: <exact requirement, command, ref, file, or external condition>
- Safe recovery hint: <read-only/non-destructive coordinator action, or "User action required">

Findings:
- [P0|P1|P2] <title> — <file:line>
  Trigger: <concrete input/state/path>
  Impact: <observable failure or risk>
  Evidence: <code/test/spec evidence>
  Required outcome: <what must become true, without prescribing a patch>

Acceptance evidence:
- <criterion>: PASS | FAIL | UNKNOWN — positive: <evidence>; counterexample: <negative evidence or why not applicable>

Adversarial state checks:
- <applicable case>: PASS | FAIL | UNKNOWN — <evidence>

Review scope:
- <mode and exact refs/files reviewed>

Verification:
- <exact command>: PASS | FAIL | NOT RUN
- Worktree mutation check: CLEAN | REVIEWER_MUTATION | EXTERNAL_DRIFT

Advisories:
- <non-blocking observation, or "None">
```

Apply verdict precedence in this order:

1. Use `BLOCKED` when the review contract is incomplete, unavailable verification leaves any criterion or applicable adversarial check `UNKNOWN`, or the worktree has `EXTERNAL_DRIFT`. Fill every blocking-condition field, use a stable signature suitable for detecting a repeated blocker, preserve any findings already discovered, and mark the review incomplete. Suggest only safe recovery evidence; the coordinator decides whether recovery is automatic or requires the user.
2. Otherwise use `CHANGES_REQUESTED` for any P0-P2 finding, failed criterion, unattributed issue-scope change, or `REVIEWER_MUTATION`.
3. Return `APPROVED` only when every criterion and applicable adversarial check is `PASS`, there are no blocking findings, and the mutation check is `CLEAN`.

For non-blocked verdicts, write `Type: NONE`, `Signature: None`, `Missing or failed evidence: None`, and `Safe recovery hint: None`. Write `Findings: None` explicitly when approved.

Keep findings actionable and local: cite the narrowest useful line, state a concrete trigger and impact, and connect spec findings to the relevant acceptance criterion. Put optional refactors and judgement-call smells under Advisories; they do not block approval unless they create a concrete issue-scoped risk or violate a documented repository rule.

## Review repairs cumulatively

On a follow-up review, re-read the full assigned active, committed-plus-repair, or batch scope. Verify every prior finding, rebuild the acceptance matrix, look for regressions introduced by the fix, and rerun relevant verification. Refuse a request to review only the latest fix diff when the cumulative implementation is available.
