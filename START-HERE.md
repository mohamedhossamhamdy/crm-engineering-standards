# Start Here

## What this repository is

This is the central, reusable engineering reference for all Microsoft Dynamics 365 / Dataverse CRM projects.

It is not a project data repository and it is not itself a plugin. It contains the shared instruction baseline, written standards, routing guidance, evidence rules, and templates.

## Setup for an existing Global ITS CRM ChatGPT Project

Each project repository contains a complete `PROJECT_INSTRUCTIONS.md` made from two parts:
1. The identical **Universal CRM Project Instructions** section.
2. The project's own repository configuration, source-of-truth paths, isolation rules, and constraints.

For an existing project:
1. Open that project's GitHub repository and read its complete `PROJECT_INSTRUCTIONS.md` from the configured branch.
2. Copy the complete file into that ChatGPT Project's **Project Instructions**.
3. Do not replace the project-specific section with another project's content.
4. Verify the Project Instructions fit the current ChatGPT product limits. If they do not, retain the full universal instructions in the Project's reference sources and put a concise, explicit instruction in Project Instructions to consult that source before each task.
5. Add project documents to Project Sources only when they must remain directly available or repository retrieval is unavailable. Do not add another project's sources.
6. At the beginning of work, verify repository access and identify the exact sources actually inspected.

## Setup for a new ChatGPT CRM Project

1. Copy the complete content of [instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md](instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md).
2. Add the project's verified repository configuration using [templates/PROJECT_REPOSITORY_CONFIGURATION.md](templates/PROJECT_REPOSITORY_CONFIGURATION.md).
3. Add only project-specific source-of-truth paths, evidence rules, and constraints.
4. Keep the universal section identical across projects. Never transfer project-specific facts between projects.
5. Verify the Project Instructions fit the current ChatGPT product limits. If they do not, keep the full universal instructions in Project Sources and use a concise pointer in Project Instructions.
6. Add only the project documents required for direct reference.
7. Verify repository access and identify the sources actually inspected before starting work.

## Repository roles

| Source | Responsibility |
|---|---|
| This repository | Shared engineering instructions, standards, orchestration, evidence rules, templates |
| Dynamics CRM Engineering Team repository | Plugin implementation, role definitions, skill definitions, skill router |
| Project repository | Project-specific business facts, schema, code, architecture, integrations, decisions |
| ChatGPT Project sources | Additional project reference files made available in the current project |

## Global ITS document template

Use `templates/Global_ITS_Document_Template_v2.docx` as the mandatory starting point for every Global ITS document across projects. The approved PDF companion/reference is `templates/Global_ITS_Document_Template_v2.pdf`. Follow `templates/GLOBAL_ITS_DOCUMENT_TEMPLATE_STANDARD.md`. Create a working copy of the Word master, preserve the approved cover and full-width navy project/scope panel, use the approved interior header/footer and formatting styles, and place the refreshed Table of Contents immediately after the cover. Do not recreate the design from memory. The PDF is a companion reference; use the Word file as the editable starting template. The earlier `Global_ITS_Document_Template.docx` file is retained and is not the current master. Client-mandated templates or explicit user-approved exceptions apply only to the specific deliverable.

## Expected task behavior

For each task, the assistant should:
- Determine the relevant project and scope.
- Retrieve only the applicable standards and project evidence.
- Select relevant roles and skills when actually available.
- Separate verified facts from assumptions, recommendations, and unknowns.
- Ask only for information that is essential and cannot be verified.
- Avoid unauthorized writes to repositories or external systems.
- Report what was actually inspected, changed, and tested.

## Shared instruction maintenance

The universal instructions are maintained in `instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md`.

There is no automatic synchronization from this file into project repositories or ChatGPT Projects. When the universal instructions change:
1. Update each project's `PROJECT_INSTRUCTIONS.md` common section from the central source.
2. Preserve the project-specific section unchanged unless its owner approves a change.
3. Verify the common section is identical across all updated projects.
4. Copy the complete updated project file into the corresponding ChatGPT Project Instructions manually.

Do not claim synchronization until each target has been updated and verified.

## Repository access verification

A successful access check should identify:
- Repository URL and branch/ref used.
- Files actually retrieved.
- Any inaccessible paths or permissions issues.
- Whether the project repository is public or private, if known.

Do not accept statements such as "I reviewed the repository" without file-level evidence.
