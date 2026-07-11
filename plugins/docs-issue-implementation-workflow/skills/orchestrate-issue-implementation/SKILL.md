---
name: orchestrate-issue-implementation
description: Orchestrate long-running implementation of an ordered batch of committed local issues while keeping the primary agent out of code changes. Use after a local issue document is marked READY and the user asks Codex to implement an AFK range sequentially with a clean-worktree gate, fresh TDD agents, two independent sequential reviewers through the review-issue-implementation skill, repair and closure-review loops, one Git commit per issue, and a final cross-issue audit.
---

# Orchestrate Issue Implementation

Act only as the coordinator. Delegate every code or test change. Keep each issue isolated in its own implementation, review, and commit cycle.

## Establish the batch

1. Read repository instructions and the repository-local issue document completely.
2. Require `git status --short` to be empty before any implementation or audit starts. Treat staged, unstaged, and untracked entries equally. If anything is present, stop and list it; ask the user to commit, stash, discard, or otherwise resolve it manually. Never stage, commit, stash, discard, or modify pre-existing changes on the user's behalf.
3. Require the issue document to be tracked and present in `HEAD`. If it is new, modified, staged, or untracked, stop and ask the user to commit it before continuing.
4. Validate the issue document and requested range before spawning agents:
   - the document contains the exact marker `**Implementation readiness:** READY`;
   - every requested `Issue N` exists exactly once;
   - the requested identifiers form the number or contiguous range named by the user;
   - every requested issue contains `**Type:** AFK`; reject `HITL`, missing, or unknown types;
   - the requested order matches `## Execution order`;
   - every `Blocked by` reference is either an earlier issue in the requested order or is proven complete by a commit reachable from `HEAD` whose message contains both exact trailers `Issue-Source: <repository-relative-issue-document>` and `Issue: <N>`;
   - no acceptance criterion or dependency requires an unresolved product or interface decision.
5. Stop with a precise gate failure for `DRAFT`, missing readiness, HITL, nonexistent identifiers, order mismatch, or unresolved blockers. Do not reinterpret or repair the issue document inside this skill.
6. Inspect relevant history and any surviving execution ledger. Record the batch-start commit. Treat issues already represented by commits as candidates for audit, not proof of completion.
7. Create a compact execution ledger containing the issue document path and commit, batch-start commit and, for each issue, issue-start commit, optional repair-start commit, issue-owned file or hunk manifest, acceptance status, implementation status, reviewer identities, findings and disposition, blocker signatures and automatic-recovery attempts, provisional findings, tests, and commit hash. Update it after every agent turn so it survives context compaction.
8. Treat the READY issue's acceptance criteria as approval for TDD interfaces, behaviors, and planning when unambiguous. Ask the user only when implementation reveals a genuine decision that the document and repository cannot resolve.
9. Announce the validated issue order and start without another confirmation.

The clean-worktree gate means baseline exclusions are always empty. Do not run implementations for different issues concurrently when agents share a working tree.

## Isolate every agent context

Spawn every first-time issue implementation agent, reviewer A, reviewer B, replacement reviewer, closure reviewer, batch reviewer, and batch-repair implementation agent with `fork_turns="none"`. Pass every required input explicitly in its task message. Never rely on inherited conversation history, grill discussion, earlier issue context, implementation summaries, or another reviewer's report.

Continue an existing implementation or review-fix loop with `followup_task` to the same agent instead of spawning a replacement. This intentionally preserves that agent's own implementation context or findings. Do not send reviewer A's report to reviewer B or reviewer B's report to reviewer A.

Do not hard-code model names, model parameters, user-specific filesystem paths, ports, caches, or runtime-specific tuning. Use normal skill discovery for `$tdd` and `$review-issue-implementation`; only the explicit task contract and `fork_turns="none"` are mandatory at initial spawn.

## Recover BLOCKED reviews

Apply this policy whenever any required issue, repair, closure, or batch reviewer returns `BLOCKED`.

1. Invalidate every approval in the current review round. Do not commit, union the round into a valid verdict, or enter the implementation repair loop yet.
2. Record the complete blocking condition and preserve every P0-P2 finding already reported as a provisional finding in the ledger. Provisional findings are not approval-quality conclusions, but they must never be silently discarded.
3. Build the retry key from the review scope, immutable refs, blocker type, and reviewer-provided stable signature. Allow at most one automatic recovery attempt for the same retry key.
4. Classify the blocker as automatically recoverable only when the coordinator can resolve it without changing implementation code, tests, issue requirements, Git state, or user-owned state. Allowed actions are:
   - correct or complete the review contract from the issue document, Git history, or ledger;
   - reconstruct immutable commit ranges or the issue-owned manifest from existing evidence;
   - select the repository's correct read-only verification command;
   - allocate an isolated temporary directory, cache, or free port dynamically;
   - retry one clearly transient tool or environment failure once.
5. Require user action immediately for dirty Git state or `EXTERNAL_DRIFT`, uncertain file ownership, commit/stash/discard decisions, unresolved product or interface decisions, missing credentials or permissions, unavailable required external services, destructive operations, or a retry key that already consumed its one automatic attempt.
6. For automatic recovery, record the action and result, discard the incomplete reviewer set, and spawn the complete required reviewer set again with `fork_turns="none"`, sequentially and from the full scope. Do not pass provisional findings, earlier reports, or suspected answers to the fresh reviewers.
7. After a complete valid review round, reconcile provisional findings. Close one only when a valid reviewer independently rediscovers it and it is fixed, or—after the independent pass—a valid reviewer explicitly rejects it with file/line evidence. Otherwise keep it pending and do not commit.
8. If automatic recovery fails or the same retry key returns again, stop and report the blocker, attempted recovery, provisional findings, and exact user action required.

Never resolve `BLOCKED` by weakening required verification, changing `UNKNOWN` to `PASS`, editing implementation code, or bypassing clean-worktree policy.

## Run one issue cycle

Repeat the following workflow for exactly one issue at a time.

### 1. Start a fresh implementation agent

Record the current clean `HEAD` as the issue-start commit. Spawn a new agent that has not worked on another issue in the batch with `fork_turns="none"`. Give it only the repository, exact issue identifier and text, relevant repository instructions, and the clean issue-start commit.

Require the agent to:

- use `$tdd` through normal skill discovery and follow red-green-refactor;
- treat the READY issue's interfaces, behaviors, priorities, and acceptance criteria as the already approved TDD plan;
- do not ask the user to approve the interface, behavior list, test priorities, or implementation plan again;
- return `BLOCKED` to the coordinator before editing only when the issue and repository leave a genuine product or interface decision unresolved;
- read the issue and directly relevant code before changing anything;
- implement the complete vertical slice, including every required migration, API, UI, CLI, documentation, and verification surface;
- add focused tests first and show observed RED evidence for every newly implemented testable behavior when practical;
- justify behavior that was already covered or cannot be tested before implementation;
- run the smallest relevant tests during development, then all issue-relevant verification;
- inspect the cumulative diff from the issue-start commit and report the complete issue-owned file and hunk manifest;
- report changed files, test commands and results, remaining risks, and any acceptance criterion not met;
- avoid committing, staging unrelated files, rewriting history, or editing the issue source unless its issue explicitly requires that documentation change.

The coordinator must not patch implementation or test files. Return omissions and failures to the implementation agent.

### 2. Run two independent reviewers sequentially

After implementation and tests finish, run two separate fresh review agents one after the other, spawning each with `fork_turns="none"`. Wait for reviewer A to finish before starting reviewer B. Do not reuse the implementer, and do not let either reviewer see the other's response or findings.

Require each reviewer to use `$review-issue-implementation` through normal skill discovery and read its complete instructions and review rubric. Never hard-code or construct a filesystem path to that skill.

Give both reviewers the same raw contract: repository path, exact issue text and acceptance criteria, repository instructions, scope mode, immutable commit boundaries, complete issue-owned untracked files, known relevant test commands, and an explicitly empty baseline-exclusions list. Do not provide implementation conclusions, claimed test results, suspected bugs, proposed fixes, or the other reviewer's output as presumed facts.

Set the scope mode precisely:

- `active`: issue-start commit through the current worktree, including every issue-owned untracked file;
- `committed`: closed `issue-start..issue-commit` range for an already committed issue;
- `repair`: original closed issue range plus a separate `repair-start..current worktree` range, without attributing intervening commits.

Require both reviewers to return the review skill's complete structured report. The issue cannot proceed unless both independently return `APPROVED`, every acceptance and applicable adversarial row is `PASS`, and both mutation checks are `CLEAN`.

If reviewer A returns `BLOCKED`, do not start reviewer B. If reviewer B returns `BLOCKED`, invalidate reviewer A's verdict for that round. Apply the global BLOCKED recovery policy, using fresh A and B as the required reviewer set. For two valid reports, union findings before starting repairs.

Combine both valid reports by union. Deduplicate only findings with the same trigger and required outcome; keep the highest severity and merge distinct evidence. Approval from one reviewer never cancels the other's concrete finding.

### 3. Loop until clean

If either reviewer returns `CHANGES_REQUESTED`:

1. For an already committed issue, record the current clean HEAD as the repair-start commit before edits begin.
2. Send the deduplicated union of findings to the same implementation agent, preserving reviewer ownership.
3. Require tests that reproduce every defect before or alongside the fix.
4. Have the implementation agent fix and rerun relevant verification.
5. Invalidate all earlier approvals. Use `followup_task` to re-run the same reviewer A and then reviewer B sequentially over the complete cumulative scope; never review only the latest fix patch.
6. Repeat until both reviewers return `APPROVED` with all required rows `PASS`.
7. When any review-fix loop occurred, spawn one additional fresh closure reviewer with `fork_turns="none"` after A and B. Give it only the same raw full-scope contract. If it returns `BLOCKED`, apply the global recovery policy with fresh A, B, and closure reviewers as the required set. If it requests changes, repair them, then use `followup_task` to re-run A, B, and the closure reviewer sequentially until all three approve.

Treat any code or test edit after approval as invalidating every approval. Do not weaken tests, reinterpret acceptance criteria, or downgrade concrete defects merely to finish.

### 4. Verify and commit

Once every required reviewer returns `APPROVED`:

1. Run the final issue-relevant verification.
2. Confirm the worktree contains only the recorded issue-owned files and hunks.
3. Stage only that issue-owned manifest.
4. Review the staged diff and reject accidental or generated artifacts.
5. Create one non-amended commit for the issue with a concise outcome-based subject and these exact message trailers:

   ```text
   Issue-Source: docs/issues/<topic>.md
   Issue: <N>
   ```

   Use the actual repository-relative issue document and stable issue number. Every later repair commit must carry the same two identity trailers; a cross-issue repair must repeat `Issue: <N>` for every issue it proves.
6. Record the commit, acceptance matrix, verification, reviewer verdicts, findings disposition, and advisories in the ledger.
7. Require `git status --short` to be empty after the commit. If anything remains, stop and ask the user to resolve it manually before continuing.
8. End every issue agent's participation and use fresh agents for the next issue.

Never combine multiple issues into one commit or rewrite earlier commits to hide repairs.

## Resume safely

Apply the same clean-worktree and READY/AFK gates on every resumed run. If any uncommitted implementation or user change exists, do not resume it automatically; stop and ask the user to commit, stash, discard, or otherwise resolve it manually. Once clean, audit any resulting issue commit through the committed review mode. Do not create an empty or duplicate commit when an existing commit already satisfies an issue.

## Finish the batch

After the last issue:

1. Require a clean worktree, then run or delegate the appropriate batch-level integration or E2E verification.
2. Record the current HEAD as the immutable batch-end commit.
3. Spawn two fresh batch reviewers with `fork_turns="none"` and run them sequentially. Wait for A before starting B, share no conclusions between them, and require each to use `$review-issue-implementation` in `batch` mode through normal skill discovery. Give both the batch-start and batch-end commits, complete ordered issue set, issue-to-commit map, known verification commands, and an empty baseline-exclusions list.
4. If either batch reviewer returns `BLOCKED`, apply the global recovery policy with fresh batch A and B as the required reviewer set. Union findings only after both reports are valid.
5. For requested changes, attribute each finding to an issue or explicit cross-issue repair. Delegate coherent repairs sequentially to a fresh TDD implementation agent spawned with `fork_turns="none"`, review each repair through the same sequential issue-scoped gate, and create a separate non-amended repair commit.
6. Rerun batch verification and two fresh sequential batch reviewers until both approve every acceptance and applicable adversarial row.
7. Require the final worktree to be clean and confirm every issue has approved review evidence and its own commit, including transparent repair commits.
8. Report a compact table of issue, outcome, commit or repair commits, issue verification, reviewer verdicts, and final batch verification.
9. Push or open a pull request only when the user requested it or separately authorizes it.

## Invocation shape

Accept a committed repository-local issue document and exact AFK number or contiguous range:

```text
Use $orchestrate-issue-implementation to implement docs/issues/<topic>.md issues <number-or-contiguous-range> in order.
```
