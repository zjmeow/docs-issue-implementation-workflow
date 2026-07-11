# Review Rubric

Apply only checks relevant to the assigned issue. A finding must describe an introduced or exposed issue with a concrete trigger and impact; do not report hypothetical preferences.

## Severity

- **P0**: release-stopping behavior such as exploitable security failure, irreversible data loss/corruption, or a change that makes the product broadly unusable.
- **P1**: acceptance-criterion failure, likely user-visible regression, unsafe state transition, authorization boundary failure, incompatible schema/API change, or missing protection for a critical behavior.
- **P2**: bounded correctness, reliability, maintainability, or test defect that should be fixed before the issue is committed, but is not immediately catastrophic.
- **Advisory**: optional improvement or judgement-call smell without a demonstrated issue-scoped failure. Advisories never change an otherwise `APPROVED` verdict.

## Spec and behavior

- Map every acceptance criterion to code and independent test evidence.
- For every criterion, seek a concrete counterexample or failure window instead of treating a passing happy-path test as complete proof.
- Validate complete domain objects before branching. Passing only a selected subobject to a validator can hide conflicting mutually exclusive fields.
- Trace the successful path through every required surface: persistence, service/domain logic, provider boundary, API/CLI, UI, documentation, and operational scripts where applicable.
- Trace relevant empty, invalid, unauthorized, unavailable, timeout, cancellation, retry, duplicate, partial-success, and recovery paths.
- Check state-machine legality, idempotency, ordering, transaction boundaries, compensation, and visibility of partial state.
- Check persistence defaults, constraints, indexes, migrations, rollback/forward compatibility, existing-row behavior, and SQL/schema parity.
- Check partial-commit states explicitly: a report may persist while its final artifact fails, a DB transaction may succeed before an external side effect, or an event may exist without the materialized view the UI expects. Ensure status and diagnostics describe the actual failed boundary.
- Check API and serialized contracts for status codes, validation, unknown or missing fields, stable enums, nullability, pagination, and compatibility.
- Check concurrent ownership, stale reads/writes, races, cancellation propagation, resource lifetime, and deterministic replay where applicable.
- Check external-provider calls for input binding, timeouts, retries, cancellation, error mapping, observability, and secret/path leakage.
- Check UI loading, error, empty, retry, accessibility, stale-state, and backend-contract behavior when the issue includes a user surface.
- Flag scope creep only when behavior or abstraction is not required by the issue and increases risk or maintenance cost.

## Standards and design

- Enforce repository instructions, glossary vocabulary, ADRs, and documented coding standards before generic advice.
- Check correctness at boundaries: parsing, normalization, numeric limits, time zones, path handling, encoding, nil/zero values, and error wrapping.
- Check security: authentication, authorization, injection, traversal, unsafe deserialization, sensitive logging, insecure temporary files, and trust-boundary validation.
- Check resource and performance risks only with a plausible issue-scoped trigger: unbounded memory, goroutine/process leaks, repeated I/O, N+1 work, blocking critical paths, or missing size limits.
- Prefer cohesive deep modules, explicit ownership, small stable interfaces, dependency direction toward domain abstractions, and provider-agnostic application code when repository architecture requires it.

Use these Fowler-inspired smells only as heuristics. Put them under Advisories unless they cause a concrete defect or violate repository rules:

- **Mysterious Name**: a name hides its domain meaning.
- **Duplicated Code**: the same decision or logic shape is implemented in multiple changed sites.
- **Feature Envy**: behavior depends more on another module's data than its own.
- **Data Clumps**: the same related values repeatedly travel together without a domain type.
- **Primitive Obsession**: strings or numbers stand in for a constrained domain concept.
- **Repeated Switches**: repeated branching on the same type or state can drift.
- **Shotgun Surgery**: one decision requires scattered edits because ownership is misplaced.
- **Divergent Change**: one module changes for multiple unrelated reasons.
- **Speculative Generality**: abstraction or configurability exists without an issue requirement.
- **Message Chains**: callers navigate internal object graphs instead of using a boundary method.
- **Middle Man**: a layer delegates without protecting a meaningful boundary.
- **Refused Bequest**: inheritance or interface conformance forces irrelevant behavior.

## Test quality

- Prefer observable behavior through public interfaces over private helpers and internal call assertions.
- Confirm each new test has assertions capable of failing when the protected behavior is removed or inverted.
- Detect tests that pass because of vacuous loops, ignored errors, permissive matchers, stale snapshots, over-broad fixtures, wrong execution paths, or assertions against test-built values rather than production output.
- Require focused coverage for critical negative and recovery paths, not only the happy path.
- Check that mocks exist only at true external boundaries and preserve the semantics needed by the behavior under test.
- Check determinism, isolation, cleanup, race sensitivity, clock/randomness control, and independence from execution order.
- Check the required test level: unit tests for local rules, integration tests for real internal boundaries, and explicit real-provider tests when repository instructions require external-chain verification.
- Do not require tests for trivial declarations or behavior already proved by an existing test; cite that existing evidence in the acceptance matrix.

## Scope and false-positive control

- Attribute findings to the exact assigned range. Do not charge the issue for unrelated pre-existing defects.
- Review issue-owned untracked files explicitly; ordinary Git diff output omits them.
- Flag unexplained generated files, binaries, caches, secrets, local paths, dependency churn, or unrelated formatting.
- Do not report formatting or lint problems already enforced by a passing tool unless the changed code bypasses that tool.
- Do not demand a preferred implementation when multiple approaches satisfy the issue and repository decisions.
- Do not expand the issue by treating an optional enhancement as a missing requirement.
