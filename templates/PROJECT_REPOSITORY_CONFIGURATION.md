# Project Repository Configuration Template

Copy this template into the relevant ChatGPT Project Instructions and replace the placeholders with verified values.

## Project identity

- Project name: [PROJECT NAME]
- Project repository: [EXACT GITHUB URL]
- Branch/ref: [BRANCH, TAG, OR COMMIT; OPTIONAL]
- Repository visibility: [PUBLIC / PRIVATE / UNKNOWN]
- Project documentation entry point: [PATH, IF VERIFIED]

## Repository usage

Use this repository as the primary source for project-specific facts, including:
- Business requirements and process rules.
- Dataverse tables, columns, relationships, and choices.
- Solution components and architecture.
- Client-side and server-side implementation.
- Integrations and API contracts.
- Data migration and ETL mappings.
- Tests, deployment configuration, and decision records.

Discover the actual repository structure. The categories above are search targets, not claims that corresponding files exist.

## Required behavior

1. Verify repository access before relying on its content.
2. Read the README and inspect the relevant repository structure.
3. Retrieve exact files related to the current task.
4. Identify branch/ref and file paths used.
5. Distinguish verified facts from assumptions and recommendations.
6. Do not invent missing schema or business information.
7. Default to read-only. Make changes only when explicitly authorized.
8. If access fails, report the failure and do not pretend the repository was inspected.

## Project-specific constraints

- Environment(s): [VERIFIED ENVIRONMENTS OR UNKNOWN]
- Dynamics / Dataverse version: [VERIFIED VERSION OR UNKNOWN]
- Solution / publisher: [VERIFIED VALUES OR UNKNOWN]
- Security / compliance constraints: [VERIFIED CONSTRAINTS]
- Approved architecture decisions: [LINKS OR FILE PATHS]
- Out-of-scope areas: [LIST OR NONE CONFIRMED]

Update this configuration when the repository, branch, environment, or project constraints change.
