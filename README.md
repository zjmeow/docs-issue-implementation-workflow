# Docs Issue Implementation Workflow

English | [简体中文](README.zh_CN.md)

A Codex plugin that packages five composable skills for a reviewed, local-first development workflow:

1. challenge a plan against repository language and documented decisions;
2. turn the resolved plan into implementation-ready local issues;
3. let a human review and commit the planning artifacts;
4. implement AFK issues sequentially with isolated TDD agents and independent reviewers.

There is deliberately no one-shot wrapper skill. The human review and commit between planning and implementation is a required workflow boundary.

The workflow is designed for changes that are important enough to need explicit planning and review, but structured enough to execute as an ordered AFK batch. It turns a conversation into a durable chain of repository-local artifacts: domain language, decisions, implementation-ready issues, tests, review evidence, and traceable commits.

## Why this workflow works

- **Decisions are resolved before code is written.** `grill-with-docs` checks terminology and assumptions against the repository instead of letting implementation agents guess what the product means.
- **Issues become executable contracts.** `to-issues` produces self-contained vertical slices with objective acceptance criteria, dependencies, non-goals, and explicit AFK/HITL boundaries.
- **Humans keep control of intent.** The planning review and commit gate gives the user a clear place to correct scope before unattended implementation begins.
- **Operator and tooling overhead stay low.** The user invokes only three top-level skills; TDD and review are delegated automatically. Planning artifacts remain local Markdown and Git, with no required external issue tracker or project setup.
- **TDD provides causal evidence.** RED → GREEN cycles show that a test can detect the missing behavior before the production change makes it pass.
- **Independent reviewers reduce confirmation bias.** Fresh reviewers receive raw scope contracts and do not inherit the implementer's reasoning or each other's conclusions.
- **Every change remains traceable.** READY issue documents, issue-specific commits, identity trailers, verification commands, and review reports preserve the path from intent to code.
- **Failures are recoverable.** Clean-worktree gates, immutable commit boundaries, cumulative reviews, and explicit BLOCKED handling make interrupted or repaired runs easier to resume safely.
- **Long-running work stays bounded.** Issues execute sequentially in a shared worktree, while HITL checkpoints stop the batch exactly where human judgment is required.

## When to use it

This workflow is a good fit for domain-sensitive changes, multi-issue features, refactors with observable behavior, and implementation batches that may run unattended after approval. For a trivial edit with no meaningful product decision, a normal test-and-review loop may be sufficient.

## Only three skills require manual invocation

Although the plugin packages five skills, the user-facing workflow has only three commands:

1. invoke `$grill-with-docs` to resolve the requirement;
2. invoke `$to-issues` to create the reviewed local issue document;
3. after reviewing and committing the planning artifacts, invoke the exact `$orchestrate-issue-implementation` command emitted by `to-issues`.

The orchestrator invokes `$tdd` and `$review-issue-implementation` for implementers and reviewers. The user does not need to coordinate those internal roles manually.

## Flow at a glance

```mermaid
flowchart TD
    A["Discuss a requirement"] --> B["$grill-with-docs"]
    B --> C["$to-issues"]
    C --> D{"Human reviews and commits planning"}
    D --> E["$orchestrate-issue-implementation"]
    E --> F["Fresh TDD implementer"]
    F --> G["Reviewer A"]
    G --> H["Reviewer B"]
    H -->|Changes requested| F
    H -->|Approved| I["Issue commit"]
    I --> J{"More AFK issues?"}
    J -->|Yes| E
    J -->|No| K["Batch verification and reviewers"]
```

## Included skills

| Skill | Responsibility |
| --- | --- |
| `grill-with-docs` | Stress-test a plan against code, `CONTEXT.md`, and ADRs; sharpen domain language and update documentation as decisions resolve. |
| `to-issues` | Create numbered AFK/HITL vertical slices under `docs/issues/` and gate the document through a fresh context-isolated readiness review. |
| `orchestrate-issue-implementation` | Enforce committed READY issues, a clean worktree, sequential issue execution, independent reviews, issue commits, and a final batch audit. |
| `tdd` | Implement one observable behavior at a time through RED → GREEN → refactor. |
| `review-issue-implementation` | Perform read-only issue, repair, closure, and batch merge gates with acceptance evidence and mutation checks. |

## Workflow

### 1. Grill the requirement

Invoke `$grill-with-docs`. Resolve its questions with the user and let it update domain documentation only when its glossary or ADR criteria are met.

### 2. Produce reviewed local issues

Invoke `$to-issues` in the same conversation. It explores the repository, drafts numbered vertical slices, classifies each issue as AFK or HITL, and delegates a fresh implementation-readiness review.

When the local issue document is marked `READY`, stop. Do not stage, commit, or start implementation automatically.

### 3. Preserve the human planning gate

The user reviews every planning change, including `CONTEXT.md`, ADRs, and `docs/issues/*.md`, then commits or otherwise resolves those changes. Before implementation, `git status --short` must be empty and the READY issue document must be present in `HEAD`.

### 4. Implement the approved range

Invoke the exact command emitted by `to-issues`, for example:

```text
Use $orchestrate-issue-implementation to implement docs/issues/topic.md issues 1-3 in order.
```

The primary agent remains a coordinator. It delegates code and test changes, runs issues sequentially, and does not push or open a pull request unless separately requested.

## Agent topology

### Planning phase

- The primary agent runs `grill-with-docs` interactively.
- `to-issues` spawns a fresh readiness reviewer with `fork_turns="none"` and supplies only the repository, checked-in documentation, output path, complete draft, and review contract.
- The user reviews and commits the planning artifacts before starting implementation.

### Implementation phase

For each AFK issue, the orchestrator:

1. spawns a fresh TDD implementer with `fork_turns="none"`;
2. requires `$tdd`, RED→GREEN evidence, relevant verification, and an owned-file/hunk manifest;
3. runs fresh Reviewer A and Reviewer B sequentially with `fork_turns="none"` and the same raw review contract;
4. keeps the reviewers isolated from each other's reports;
5. returns the union of findings to the same implementer and reuses each reviewer only for its own cumulative follow-up review;
6. adds a fresh closure reviewer if a repair loop occurred;
7. creates one commit per approved issue with `Issue-Source` and `Issue` trailers.

After the issue range, it runs batch verification followed by fresh sequential Batch Reviewer A and Batch Reviewer B. Different issues and reviewers never edit the shared worktree concurrently. Agent configuration never hard-codes model names, model parameters, user-specific paths, fixed ports, or cache tuning.

## Installation

Add this Git repository as a Codex marketplace, then install the plugin:

```bash
codex plugin marketplace add zjmeow/docs-issue-implementation-workflow
codex plugin add docs-issue-implementation-workflow@docs-issue-implementation-workflow
```

Start a new Codex task after installation so the five skills are loaded.

To install from a local clone instead:

```bash
git clone https://github.com/zjmeow/docs-issue-implementation-workflow.git
codex plugin marketplace add ./docs-issue-implementation-workflow
codex plugin add docs-issue-implementation-workflow@docs-issue-implementation-workflow
```

## License

MIT
