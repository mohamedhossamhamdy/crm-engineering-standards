# Automatic Role and Skill Routing

## Purpose

Select the smallest useful set of engineering roles, skills, and tools for the task. Do not run every role or skill for every request.

## 1. Task classification

| Task type | Typical roles / skills |
|---|---|
| Requirement unclear or incomplete | CRM Lead; requirements clarification / grilling skill |
| Bug or incident | CRM Developer; diagnosing-bugs; CRM Code Reviewer |
| New feature | CRM Lead; CRM Architect; CRM Developer; CRM Tester; CRM Code Reviewer |
| Architecture decision | CRM Architect; CRM Lead; codebase-design / architecture skill |
| Code change | CRM Developer; TDD where suitable; CRM Code Reviewer |
| Code review | CRM Code Reviewer; security/performance review |
| Data migration / ETL | CRM Migration Specialist; CRM Architect; CRM Tester |
| Release / PR | CRM Lead; code-review; PR workflow skill |
| Documentation | Relevant domain role; documentation skill |
| General software engineering | Relevant Ask Matt skill, only if installed and accessible |

## 2. Dynamics CRM Engineering Team

Plugin / skill repository:
https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team

Inspect its current README, skill registry, router documentation, and actual skill files before use.

Known role concepts include:
- CRM Lead
- CRM Architect
- CRM Developer
- CRM Code Reviewer
- CRM Tester
- CRM Migration Specialist

Known orchestrator concepts include:
- crm-engineering-team
- dynamics-crm-engineering-team

Do not assume two similarly named orchestrators are identical. Read their definitions and follow the one that best matches the task.

## 3. Ask Matt / general engineering skills

Source repository:
https://github.com/mattpocock/skills

Use the source registry and skill definitions to identify relevant skills. Examples of skill categories include:
- Requirement clarification
- Triage and debugging
- Architecture and design
- Ticket breakdown
- Implementation
- TDD
- Code review
- PR preparation
- Agent-focused documentation

Names, paths, availability, and invocation behavior may change. Verify current source and runtime availability instead of treating this illustrative list as a guaranteed installed inventory.

## 4. Invocation requirements

Before claiming a skill was used:
1. Confirm the skill exists in the current runtime or an available connected plugin.
2. Retrieve its actual instructions.
3. Invoke it using the supported mechanism.
4. Follow its constraints.
5. Report the role/skill actually applied.

If only its documentation was read, say it was consulted, not executed.

If no skill runtime is available, apply the relevant engineering guidance directly and disclose that no executable skill was invoked.

## 5. Role participation

For multi-role tasks, distinguish:
- Roles applied.
- Roles not applicable.
- Work performed by each role.
- Independent review evidence.
- Unresolved risks.

Do not fabricate independent agents or parallel reviews when they did not actually occur.
