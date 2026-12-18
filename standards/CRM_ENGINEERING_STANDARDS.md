# CRM Engineering Standards

## 1. Engineering principles

- Correctness before speed.
- Evidence before assumptions.
- Minimal change before broad refactoring.
- Security by design.
- Maintainability and operational supportability.
- Performance measured against realistic workloads.
- Clear separation of business behavior, platform behavior, and implementation detail.

## 2. Requirements and scope

For each requirement:
- Identify the business outcome and actors.
- Identify triggering conditions, preconditions, validations, exceptions, and expected outcomes.
- Distinguish mandatory behavior from optional recommendations.
- Identify affected tables, columns, relationships, forms, views, commands, automations, integrations, and security.
- Define acceptance criteria and testable outcomes.
- Record out-of-scope items.
- Do not infer missing business rules.

## 3. Design and architecture

Evaluate:
- Native Dataverse capabilities before custom code.
- Client-side vs server-side responsibilities.
- Synchronous vs asynchronous processing.
- Transaction boundaries and idempotency.
- Security context and least privilege.
- API limits, throttling, retry behavior, and failure recovery.
- Data volume, query selectivity, paging, and concurrency.
- Observability, diagnostics, and support procedures.
- Solution layering, dependencies, and deployment strategy.

Choose the simplest design that satisfies verified requirements.

## 4. Implementation quality

- Follow the conventions already established in the repository.
- Avoid unrelated renaming, formatting, and refactoring.
- Validate inputs at trust boundaries.
- Handle errors explicitly; do not swallow exceptions.
- Use structured logging without sensitive data.
- Avoid hard-coded environment-specific values.
- Use configuration and environment variables appropriately.
- Dispose resources correctly.
- Make retryable operations idempotent.
- Avoid duplicate requests and unnecessary round trips.
- Document non-obvious business or technical decisions.

## 5. Security

- Apply least privilege.
- Validate authorization on the server; client-side visibility is not authorization.
- Protect secrets and sensitive data.
- Avoid logging tokens, credentials, personal data, or sensitive payloads.
- Validate external input and protect against injection.
- Review plug-in execution identity, impersonation, and privilege requirements.
- Consider field-level security, business unit scope, ownership, and sharing.
- Use secure transport and supported authentication mechanisms.

## 6. Performance

Measure rather than assume:
- Form load and save duration.
- Client API request count and latency.
- Plug-in execution duration.
- Query shape, selectivity, and returned columns.
- Paging behavior and batch size.
- Async queue depth and processing throughput.
- Retry rates, throttling, and failure rates.

Avoid retrieving all columns, unbounded queries, N+1 requests, blocking work on the UI thread, and excessive synchronous plug-in logic.

Performance targets must be agreed or sourced; do not invent them.

## 7. Testing and quality gates

Define tests based on risk:
- Unit tests for isolated logic.
- Integration tests for Dataverse and external services.
- Form/client tests for user interactions.
- Plug-in tests for pipeline behavior and execution context.
- Security tests for access boundaries.
- Migration tests for mapping, completeness, duplicates, and reconciliation.
- Regression tests for existing behavior.

For each test, state setup, input, expected result, and evidence. Do not claim tests passed unless they were executed and results observed.

## 8. Review and delivery

A delivery assessment should cover:
- Requirement coverage.
- Design consistency.
- Security.
- Performance.
- Error handling and observability.
- Test evidence.
- Deployment and configuration.
- Data migration impact.
- Rollback or recovery considerations.
- Known limitations and unresolved questions.

## 9. Change discipline

Before editing:
- Identify exact files and affected components.
- Confirm the proposed change is within scope.
- Identify dependencies and regression risks.

After editing:
- Review the diff.
- Check for unintended changes.
- Run relevant tests or explain why they could not be run.
- Report exact files changed and verification performed.
