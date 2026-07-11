---
name: to-issues
description: Convert a plan, spec, PRD, or the current grill-with-docs conversation into a numbered local Markdown issue document using tracer-bullet vertical slices, then gate it on context-isolated implementation-readiness review and emit an exact orchestrate-issue-implementation command. Use when the user wants implementation-ready issues stored under the repository rather than published to GitHub or another issue tracker.
---

# To Issues

Turn the current plan into independently implementable local issues. Never use an issue tracker, connector, tracker label, parent ticket, or tracker setup workflow.

## 1. Gather the source and choose the output

Use the current conversation context directly, including decisions just resolved through `grill-with-docs`. If the user supplies a plan or spec path, read it completely as an additional source.

Use the output path supplied by the user. Otherwise derive a short kebab-case topic and write one batch document to `docs/issues/<topic>.md`. If that path already contains unrelated work, choose a distinct path or ask before replacing it.

Do not require a separately persisted plan when `to-issues` follows `grill-with-docs` in the same conversation. The final issue document must nevertheless contain all implementation intent and must not rely on the conversation.

## 2. Explore the repository

Inspect the relevant code and checked-in documentation before drafting. Use the domain vocabulary from `CONTEXT.md`, respect applicable ADRs, and follow repository instructions and stable verification entry points.

## 3. Draft numbered vertical slices

Break the plan into tracer-bullet issues. Each issue must deliver a narrow but complete, independently verifiable path through every applicable layer rather than one horizontal layer.

Assign stable identifiers in dependency order:

```text
Issue 1
Issue 2
Issue 3
```

Use these identifiers permanently for local dependency references; never replace them with external IDs.

Classify every issue:

- `AFK`: can be implemented, reviewed, verified, and committed without user interaction.
- `HITL`: contains an explicit human decision or acceptance checkpoint. State that checkpoint in the issue.

Prefer thin AFK slices. Do not classify an unresolved product or architecture decision as AFK.

## 4. Confirm the breakdown

Present the proposed issues as a numbered list with title, type, blockers, and covered user stories when available. Ask the user whether granularity, dependency order, and AFK/HITL classification are correct. Iterate until approved.

## 5. Draft the complete local document

Draft the exact file contents before writing. Use this structure:

```markdown
# <Outcome> implementation issues

**Implementation readiness:** DRAFT

## Execution order

Issue 1 → Issue 2 → Issue 3

## Issue 1: <Title>

**Type:** AFK | HITL

### What to build

Describe the end-to-end observable behavior and every product or architecture decision needed to implement it. Use repository domain language. Do not rely on the conversation or unwritten intent.

Avoid fragile file paths and large code snippets. Include a compact type, state machine, schema, or pseudocode fragment only when it preserves a decision more precisely than prose.

### Acceptance criteria

- [ ] Objectively verifiable behavior
- [ ] Relevant failure, edge, compatibility, persistence, API, or UI behavior
- [ ] Required focused, integration, E2E, or real-provider verification

### Non-goals

- Explicitly excluded behavior when scope could otherwise be misread

### Human checkpoint

For HITL only: state exactly what must be reviewed or decided, when execution must pause, and what evidence the user receives. Omit for AFK.

### Blocked by

None - can start immediately

Or list stable local references such as `Issue 1`.
```

Keep every criterion objectively testable. Cover the successful path and applicable counterexamples, partial failures, migrations, compatibility, retries, cancellation, state transitions, and cross-surface effects. Name exact commands only when the repository defines them as stable entry points.

## 6. Gate on context-isolated review

Before writing the final document, delegate review to a fresh subagent with no inherited conversation context using `fork_turns="none"` or the equivalent. If fresh subagents are unavailable, stop and do not mark or report the document as implementation-ready.

Give the reviewer only:

- the repository and checked-in documentation;
- the chosen output path;
- the exact complete draft document;
- the review task below.

Do not provide the source conversation, plan, PRD, intended solution, suspected gaps, or previous review findings. Ask whether a capable implementation agent can complete every issue unambiguously using only the repository and local issue document.

Require this response:

```text
Verdict: READY | NOT READY

Per issue:
- Issue N: READY, or blocking ambiguities and omissions

Cross-issue findings:
- dependency, ordering, ownership, terminology, or integration gaps

Required document changes:
- concrete decisions or requirements to add; no implementation work
```

Require `NOT READY` whenever behavior, boundaries, acceptance conditions, dependencies, migrations, compatibility, test level, or product/architecture decisions would have to be guessed.

On `NOT READY`, revise the complete document using the original context and repository. Ask the user only for decisions that cannot be derived safely. Spawn every retry reviewer with `fork_turns="none"` and send the entire revised document without earlier findings or explanations. Repeat until every issue and the complete batch return `READY`.

## 7. Write the reviewed document

After a fresh reviewer returns `READY`:

1. Change only the batch marker from `Implementation readiness: DRAFT` to `Implementation readiness: READY`.
2. Write the reviewed content to the chosen local path.
3. Re-read the file and verify issue numbering, execution order, dependencies, types, criteria, and the readiness marker.
4. Do not call any external service or create, update, or close tracker issues.

## 8. Hand off exact issues to the orchestrator

Report the local path and a compact issue/type/dependency list. Before presenting the orchestration command, tell the user to manually review and commit every planning change created during `grill-with-docs` and `to-issues`, including `CONTEXT.md`, ADRs, and the local issue document, then confirm `git status --short` is empty. Do not stage or commit these files for the user.

Label the command as runnable only after that manual commit and clean-worktree check. Emit it using this exact grammar:

```text
Use $orchestrate-issue-implementation to implement <local-path> issues <number-or-contiguous-range> in order.
```

Use the plural word `issues` and the suffix `in order` even for one issue, for example `issues 1 in order`. Prefer a repository-relative path such as `docs/issues/<topic>.md` when the file is inside the repository.

Only include AFK issues in an unattended contiguous range. If HITL issues interrupt the dependency chain, list the AFK ranges separately and state the human checkpoint that must complete before the next range. Do not start implementation automatically unless the user explicitly asks for it.
