# Dynamics 365 and Dataverse Engineering Rules

These rules are general guardrails. Always verify platform/version-specific behavior against official Microsoft Learn documentation and the target environment.

## 1. Schema verification

Never guess table, column, relationship, choice, state/status, or message names and values.

Verify schema using authoritative project metadata, solution files, Dataverse metadata, Web API metadata, SDK metadata, or an approved schema inventory.

Record the source of each important schema fact. Display names are not interchangeable with logical names.

## 2. Client-side development

- Use supported Client API methods for the target app and version.
- Validate form context and control/attribute availability.
- Avoid deprecated global objects and unsupported DOM manipulation.
- Avoid synchronous network calls.
- Use asynchronous patterns and handle rejected promises.
- Do not use client-side visibility as a security boundary.
- Avoid unnecessary form event handlers and duplicate Web API requests.
- Keep scripts modular and scoped to the required form behavior.
- Validate behavior on create, update, read-only, quick create, and relevant form variants where applicable.

Official reference: https://learn.microsoft.com/power-apps/developer/model-driven-apps/clientapi/reference

## 3. Dataverse Web API

- Use the documented Web API endpoint and supported OData syntax.
- Request only required columns using $select.
- Use appropriate filters and paging.
- Respect @odata.nextLink; do not construct continuation URLs manually.
- Handle 429 and transient failures using supported retry guidance.
- Use ETags and concurrency controls where the business operation requires them.
- Verify navigation property and entity set names from metadata.
- Never assume an entity set name is identical to a logical table name.

Official reference: https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview

## 4. Plug-ins and server-side extensions

- Keep synchronous plug-ins short and transaction-aware.
- Use filtering attributes and entity images appropriately.
- Avoid unnecessary Retrieve/RetrieveMultiple calls inside the pipeline.
- Prevent recursion using a justified design, not a blanket depth-only workaround.
- Validate execution context, message, stage, mode, and target.
- Use tracing for diagnostics without exposing sensitive values.
- Throw meaningful InvalidPluginExecutionException messages where appropriate.
- Respect transaction behavior and avoid external side effects that cannot be rolled back.
- Verify plug-in registration and execution identity.

Official reference: https://learn.microsoft.com/power-apps/developer/data-platform/plug-ins

## 5. Custom APIs and integrations

- Verify request/response contracts and parameter types.
- Define authentication, authorization, timeout, retry, idempotency, and error mapping.
- Keep secrets outside source code.
- Validate integration payloads and version contracts.
- Document ownership and support responsibility for each integration.

Official reference: https://learn.microsoft.com/power-apps/developer/data-platform/custom-api

## 6. Solutions and deployment

- Verify solution publisher, unique names, dependencies, and component ownership.
- Avoid unmanaged customizations in controlled production environments unless explicitly approved.
- Keep environment-specific configuration out of source code.
- Validate import order, connection references, environment variables, and required privileges.
- Define rollback/recovery considerations before production deployment.

Official reference: https://learn.microsoft.com/power-platform/alm/solution-concepts-alm

## 7. Data migration and ETL

- Establish source-to-target mappings from verified metadata.
- Define migration order based on dependencies and relationships.
- Preserve alternate keys and references where applicable.
- Define duplicate handling and idempotency.
- Use deterministic watermarks or delta criteria where appropriate.
- Validate paging, batch sizing, concurrency, throttling, and retry behavior.
- Maintain rejected-record logs and actionable error details.
- Reconcile counts and critical field values after each migration phase.
- Protect personal and confidential data in staging, logs, and exports.
- Do not assume that a successful batch response proves complete migration.

## 8. Environment and version verification

Before recommending platform-specific implementation, identify the actual target:
- Dynamics 365 online or on-premises.
- Dataverse organization version where relevant.
- Model-driven app and client API context.
- Server-side runtime and SDK version.
- Development, test, UAT, and production differences.

If the version or environment is unknown and materially affects the answer, ask or retrieve evidence before prescribing a solution.
