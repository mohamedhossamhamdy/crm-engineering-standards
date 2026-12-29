# CRM Engineering Standards

A reusable, project-independent engineering governance repository for Microsoft Dynamics 365, Dataverse, and Power Platform CRM delivery.

**Repository:** https://github.com/mohamedhossamhamdy/crm-engineering-standards  
**Status:** Public  
**Default branch:** `main`

## Purpose

This repository is the central source for reusable CRM engineering standards, task execution rules, automatic role/skill selection guidance, repository discovery, evidence requirements, and project onboarding templates.

It is intentionally separate from:
- The [Dynamics CRM Engineering Team plugin repository](https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team), which contains the plugin and its executable skill definitions.
- Individual project repositories, which contain project-specific business requirements, schema facts, source code, technical documentation, and decisions.

## Start here

1. [START-HERE.md](START-HERE.md) — how to use this repository.
2. [Universal Project Instructions](instructions/UNIVERSAL_PROJECT_INSTRUCTIONS.md) — copy into each CRM ChatGPT Project's Project Instructions.
3. [CRM Engineering Standards](standards/CRM_ENGINEERING_STANDARDS.md) — general engineering and delivery standards.
4. [Dynamics 365 / Dataverse Engineering](standards/DYNAMICS_365_DATAVERSE_ENGINEERING.md) — platform-specific rules.
5. [Automatic Role and Skill Routing](orchestration/AUTOMATIC_ROLE_AND_SKILL_ROUTING.md) — how to select the right roles, skills, and plugins.
6. [Repository Discovery and Evidence](orchestration/REPOSITORY_DISCOVERY_AND_EVIDENCE.md) — how to inspect central and project repositories without guessing.
7. [Project Repository Configuration](templates/PROJECT_REPOSITORY_CONFIGURATION.md) — project-specific repository configuration template.
8. [Project Knowledge Index](templates/PROJECT_KNOWLEDGE_INDEX.md) — suggested index for project documentation.
9. [Global ITS Document Template](templates/Global_ITS_Document_Template.docx) — mandatory reusable Word master for all Global ITS documents across projects.
10. [Global ITS Document Template Standard](templates/GLOBAL_ITS_DOCUMENT_TEMPLATE_STANDARD.md) — required visual and content rules for using the master.

## Source hierarchy

- Current explicit user instructions and confirmed decisions.
- Approved project-specific requirements and decisions.
- Verified project repository files and source code.
- This central standards repository.
- Official Microsoft documentation.
- General engineering knowledge.

When sources conflict, surface the conflict. Do not silently replace an approved project decision.

## Important limitations

A repository URL alone does not grant access. The assistant must have an available GitHub connection, browser access, or another working retrieval mechanism. It must verify that files were actually retrieved before claiming to have read them.

Markdown instructions are guidance, not executable tools. Skills and plugins can only be invoked when the current ChatGPT environment exposes them.

## Related repository

[Dynamics CRM Engineering Team](https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team) — plugin, role definitions, skill definitions, and skill router.

## Change management

Keep this repository project-independent. Do not place client secrets, credentials, customer records, production exports, or confidential project data here. Project-specific facts belong in the relevant private or appropriately access-controlled project repository.
