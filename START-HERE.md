# Start Here

## What this repository is

This is the central, reusable engineering reference for all Microsoft Dynamics 365 / Dataverse CRM projects.

It is not a project data repository and it is not itself a plugin. It contains written standards, routing guidance, and templates.

## Setup for a new ChatGPT CRM Project

1. Open the project's **Project Instructions**.
2. Copy the complete content of [instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md](instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md).
3. Paste it into Project Instructions.
4. If the project has a GitHub repository, copy [templates/PROJECT_REPOSITORY_CONFIGURATION.md](templates/PROJECT_REPOSITORY_CONFIGURATION.md), fill in the exact repository URL and branch if known, and add it to the Project Instructions or project reference files.
5. Add relevant project documents to the Project's sources when repository access is unavailable or when specific documents must remain readily accessible.
6. At the beginning of work, ask the assistant to verify repository access and identify the sources it actually inspected.

## Repository roles

| Source | Responsibility |
|---|---|
| This repository | Shared engineering standards, orchestration, evidence rules, templates |
| Dynamics CRM Engineering Team repository | Plugin implementation, role definitions, skill definitions, skill router |
| Project repository | Project-specific business facts, schema, code, architecture, integrations, decisions |
| ChatGPT Project sources | Additional project reference files made available in the current project |

## Expected task behavior

For each task, the assistant should:
- Determine the relevant project and scope.
- Retrieve only the applicable standards and project evidence.
- Select relevant roles and skills when actually available.
- Separate verified facts from assumptions, recommendations, and unknowns.
- Ask only for information that is essential and cannot be verified.
- Avoid unauthorized writes to repositories or external systems.
- Report what was actually inspected, changed, and tested.

## Repository access verification

A successful access check should identify:
- Repository URL and branch/ref used.
- Files actually retrieved.
- Any inaccessible paths or permissions issues.
- Whether the project repository is public or private, if known.

Do not accept statements such as "I reviewed the repository" without file-level evidence.
