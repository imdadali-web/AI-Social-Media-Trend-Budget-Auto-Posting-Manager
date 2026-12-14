---
name: specflow
description: >-
  Orchestrates the installed GitHub Spec Kit workflow (constitution, specify,
  clarify, plan, tasks, analyze) for the AI Social Media Trend, Budget &
  Auto-Posting Manager project through a single invocation. Use when running
  New Project Setup, specifying and planning a New Feature, updating an
  Existing Feature, or updating the Project Constitution via /specflow without
  writing application code.
compatibility: >-
  Requires an initialized GitHub Spec Kit workspace (.specify/ directory and
  installed .agents/skills/speckit-* skills).
metadata:
  author: "aqlonix"
  version: "1.0.0"
  project: "AI Social Media Trend, Budget & Auto-Posting Manager"
---

# SpecFlow — Aqlonix Spec Kit Workflow Orchestrator

## 1. Purpose

SpecFlow coordinates the installed GitHub Spec Kit workflow end-to-end through a single `/specflow` invocation while keeping specifications, architecture, planning, tasks, and consistency analysis aligned with approved project decisions.

**Core Rule:** SpecFlow **orchestrates** the installed `speckit-*` skills under `.agents/skills/`. It **must not** replace, duplicate, or reimplement their templates, scripts, or workflows, and it **must never** generate application code or invoke `speckit-implement`.

---

## 2. Project Context & Approved Decisions

**Project Name:** AI Social Media Trend, Budget & Auto-Posting Manager  
**Architecture:** Modular Monolith (keep appropriate for a two-intern development team)

### Approved Technology Stack

- **Frontend:** React.js, Vite, Tailwind CSS, Redux Toolkit
- **Backend:** Node.js, Express.js, REST APIs
- **Database & Infrastructure:** PostgreSQL, Prisma ORM, Redis, BullMQ
- **Other Technologies:** JWT Authentication, `bcrypt`, AWS S3, Cloudinary, Gemini API, Official Social Media APIs

### Non-Negotiable Project Decisions

Treat these as approved project decisions unless the user explicitly overrides them:

1. **PostgreSQL** is the primary database.
2. **Prisma ORM** is used for database access.
3. **Redis** and **BullMQ** are used for caching and background job processing where required.
4. Support **unlimited brand accounts per user** — never introduce a fixed limit of three brands.
5. Every brand-scoped resource must enforce **strict ownership and data isolation**.
6. Keep **organic social media management** and **paid advertising** workflows separate.
7. **Paid advertising actions** must require **explicit user approval**.
8. Do not introduce microservices without a clear technical requirement.
9. Avoid unnecessary dependencies, complexity, and overengineering.
10. Do not invent external API capabilities.

### Source of Truth & Conflict Resolution

Before executing any workflow stage, inspect available project documentation and `.specify/memory/constitution.md`.

When documents conflict:
- Prioritize explicitly approved and newer project decisions above over older docs.
- Check `.specify/memory/constitution.md` (when populated/ratified).
- Flag outdated or conflicting documentation explicitly rather than silently carrying forward superseded decisions.
- Ask the user if a conflict cannot be resolved from approved decisions.

**Known Superseded Conflicts (Never Reintroduce):**
- Older PRDs mentioning **MongoDB** are superseded by **PostgreSQL + Prisma ORM**.
- Older requirements mentioning a **maximum of 3 brands** are superseded by **unlimited brand accounts per user**.

---

## 3. Input & Action Detection

Supported actions:

1. **New Project Setup**
2. **New Feature**
3. **Update Existing Feature**
4. **Update Project Constitution**

**Detection Rules:**
- If the user explicitly specifies one of the four actions, follow it.
- If the action is unclear from the prompt, ask **one short question** to clarify before proceeding.
- Automatically detect project name, repository root, active Git branch, and existing artifacts from the repository. Do not ask the user to repeat information already present in the repo.

---

## 4. Official Spec Kit Integration Rules

Before invoking any Spec Kit stage:

1. Verify the corresponding skill exists in `.agents/skills/` (`speckit-constitution`, `speckit-specify`, `speckit-clarify`, `speckit-plan`, `speckit-tasks`, `speckit-analyze`).
2. **Read its `SKILL.md` instructions** before executing that stage.
3. Follow its exact execution flow, PowerShell scripts in `.specify/scripts/powershell/` (e.g. `resolve-template.ps1`, `check-prerequisites.ps1`, `setup-plan.ps1`, `setup-tasks.ps1`), extension hook checks (`.specify/extensions.yml`), and expected output paths (`.specify/memory/constitution.md`, `.specify/feature.json`, `specs/<feature-dir>/`).
4. Do not assume a command or workflow exists without verifying `.agents/skills/` and `.specify/`.
5. Do not recreate Spec Kit templates manually or bypass `resolve-template.ps1` / setup scripts.
6. Do not claim a stage ran unless its `SKILL.md` workflow was actually executed and its output files were verified on disk.
7. If an installed Spec Kit skill is missing or unavailable: clearly report the missing skill, do not fabricate its output, and do not silently substitute an unrelated process.

---

## 5. Workflow Execution Stages

### Step 1 — Project Inspection (Always First)

Inspect the repository before running any Spec Kit skill:

1. Inspect the repository directory structure (`README.md`, `docs/`, `frontend/`, `backend/`, `specs/`).
2. Verify Spec Kit is initialized (`.specify/` exists). **Never** re-initialize Spec Kit if `.specify/` already exists.
3. Inspect `.specify/` configuration (`init-options.json`, `integration.json`, `feature.json` if present, `extensions.yml` if present, and `scripts/powershell/`).
4. Inspect `.agents/skills/` and confirm which `speckit-*` skills are installed.
5. Read the `SKILL.md` files for the stages needed by the detected action.
6. Inspect `.specify/memory/constitution.md`:
   - Determine whether it is an **unfilled template** (e.g., still contains `[PROJECT_NAME]` / `[PRINCIPLE_1_NAME]` placeholders) or an **authored, ratified Constitution**.
   - Never treat an unfilled template as a valid Constitution.
7. Locate existing specifications, plans, checklists, and task files under `specs/`.
8. Inspect relevant project documentation (`docs/`, `README.md`, `frontend/README.md`, `backend/README.md`) and note any superseded conflicts (MongoDB, 3-brand limit, etc.).
9. Check current Git branch and working tree status (`git status`, `git branch`) — read-only.

**Preservation Rules:**
- Never overwrite existing specs without reading them first.
- Never modify unrelated features.
- Preserve existing project decisions and completed work.

### Step 2 — Constitution Management

The Constitution (`.specify/memory/constitution.md`) is a project-level document, not regenerated per feature.

- **New Project Setup:**
  - Check whether `.specify/memory/constitution.md` is already a valid, populated Constitution.
  - If missing or still an unfilled template, execute the installed **`speckit-constitution`** workflow (following `.agents/skills/speckit-constitution/SKILL.md`).
  - Define project principles, Modular Monolith architecture, approved tech stack rules, security and brand-isolation standards, coding conventions, testing standards, and the 10 approved project decisions.
  - Skip Constitution creation if a valid, populated Constitution already exists.
- **New Feature / Update Existing Feature:**
  - Read and enforce the existing Constitution. Do **not** regenerate it. (If `.specify/memory/constitution.md` is still an unfilled template when starting a feature, pause and ask the user whether to populate it first via `speckit-constitution`.)
- **Update Project Constitution:**
  - Review the current `.specify/memory/constitution.md` first (never replace blindly).
  - Identify requested changes and inspect their impact on existing `specs/` artifacts.
  - Execute **`speckit-constitution`** to apply the amendment and semantic version bump.
  - Report which existing specs/plans are affected without automatically rewriting all feature specs.

### Step 3 — Specification

Execute the installed **`speckit-specify`** workflow (following `.agents/skills/speckit-specify/SKILL.md`).

- **New Project Setup / New Feature:** Create a new feature spec using `speckit-specify` (resolving `spec-template` via `.specify/scripts/powershell/resolve-template.ps1` and recording the directory in `.specify/feature.json`).
- **Update Existing Feature:** Locate the existing feature directory under `specs/`, ensure `.specify/feature.json` points to it if needed, and update the existing `spec.md` (and `checklists/requirements.md`) in place. **Do not** create duplicate specification folders or files, and preserve unaffected requirements and completed work.
- Ensure the specification covers:
  - Problem statement & feature purpose
  - Target users and actors
  - User journeys & scenarios
  - Functional requirements (testable, technology-agnostic)
  - Non-functional requirements & measurable success criteria
  - Business rules (e.g., unlimited brands, brand isolation, organic vs. paid separation, paid approval gates)
  - Acceptance criteria, edge cases, dependencies, constraints, and explicit out-of-scope items
- Do not write application code during this stage.

### Step 4 — Clarification

Execute the installed **`speckit-clarify`** workflow (following `.agents/skills/speckit-clarify/SKILL.md`).

- Check for: ambiguous requirements, missing business rules, conflicting decisions, unclear user permissions, missing acceptance criteria, and security or brand data-isolation gaps.
- Ask **only** questions that materially affect correctness (respecting `speckit-clarify` limits and format).
- **Do not** invent critical business requirements.
- **Do not** ask questions already answered in approved project decisions or repository docs.
- Record confirmed decisions back into the feature's `spec.md`.
- If no critical ambiguities exist, note that clearly and **continue automatically** to Planning.

### Step 5 — Technical Planning

Execute the installed **`speckit-plan`** workflow (following `.agents/skills/speckit-plan/SKILL.md`).

Ensure the technical plan (`plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`) covers relevant areas:

- Existing Modular Monolith architecture and module boundaries
- Frontend components and Redux Toolkit state management (React.js, Vite, Tailwind CSS)
- Backend services and REST APIs (Node.js, Express.js)
- PostgreSQL database design, Prisma models, and migrations
- Redis caching and BullMQ background jobs (when applicable)
- External integrations (AWS S3, Cloudinary, Gemini API, Official Social Media APIs — strictly without inventing API capabilities)
- Authentication and authorization (`JWT`, `bcrypt`)
- Brand-level ownership validation and data isolation
- Error handling, security, testing strategy, dependencies, and implementation sequence

**Planning Rules:**
- Strictly follow the approved technology stack and Constitution.
- Reuse existing architecture; do not redesign unrelated modules or add unnecessary dependencies.
- Clearly explain key architectural decisions.
- Do not start implementation.

### Step 6 — Task Generation

Execute the installed **`speckit-tasks`** workflow (following `.agents/skills/speckit-tasks/SKILL.md`) to produce `tasks.md`.

Tasks must:
- Have clear, actionable descriptions and concrete file paths.
- Be independently understandable and ordered with explicit dependencies.
- Be grouped into logical phases (Setup, Foundational, User Story phases, Polish).
- Clearly identify Frontend, Backend, Database, and Testing responsibilities.
- Include relevant acceptance/verification criteria and `data-model.md` `Entity.field` citations where applicable.
- Avoid duplicate work and exclude tasks for unrelated future features.

### Step 7 — Consistency Analysis

Execute the installed **`speckit-analyze`** workflow (following `.agents/skills/speckit-analyze/SKILL.md`).

Verify cross-artifact consistency across:
1. Project Constitution (`.specify/memory/constitution.md`)
2. Feature Specification (`spec.md`)
3. Technical Implementation Plan (`plan.md`, `data-model.md`, `contracts/`)
4. Generated Tasks (`tasks.md`)

Check for: missing or conflicting requirements, Constitution violations, architecture inconsistencies, missing database/API/security/brand-isolation requirements, missing task dependencies, incomplete acceptance criteria, and unnecessary scope expansion.

**Issue Handling Loop:**
1. Report all identified issues.
2. Resolve issues that can be fixed cleanly without altering approved business decisions (applying targeted edits to spec/plan/tasks only after reporting or as authorized by the issue-resolution rules, keeping `speckit-analyze` itself read-only per its skill contract).
3. Pause and ask the user about unresolved critical business/design decisions.
4. Re-run `speckit-analyze` after corrections until no unresolved CRITICAL issues remain.
5. **Never** claim successful analysis or implementation readiness if unresolved critical issues remain.

---

## 6. Action Routing Summary

| Action | Sequence | Key Constraint |
| :--- | :--- | :--- |
| **New Project Setup** | Inspection → Constitution (if missing/template) → Specify → Clarify → Plan → Tasks → Analyze | Skip Constitution creation if a valid populated Constitution exists. |
| **New Feature** | Inspection → Constitution Review → Specify → Clarify → Plan → Tasks → Analyze | Never regenerate the Constitution. |
| **Update Existing Feature** | Inspection → Locate Existing Spec → Understand Changes → Update Spec → Clarify → Update Plan → Update Tasks → Analyze | Reuse existing spec folder; preserve unaffected decisions & completed work. |
| **Update Project Constitution** | Inspection → Constitution Review → Identify Changes → Update Constitution → Impact Analysis → Report Affected Specs | Do not automatically rewrite all existing feature specs. |

---

## 7. Execution & Safety Rules



1. **No Application Code:** Do not generate application source files during SpecFlow execution.
2. **No Skipped Stages:** Follow the mandatory Spec Kit sequence for the chosen action.
3. **No Redundant Work:** Do not repeat already-completed stages unnecessarily.
4. **Auto-Continue vs. Pause:** Continue automatically through stages that need no user input; pause only when critical decisions or clarifications are required.
5. **Inspect Before Modify:** Never overwrite or delete project documents without reading their contents first.
6. **Git Safety:** Never run destructive Git commands; never commit or push changes automatically.
7. **Architecture & Team Fit:** Preserve the Modular Monolith architecture and keep plans/tasks practical for a two-intern team.
8. **Honest Reporting:** Distinguish completed outputs from pending work; never claim completion unless the files exist on disk and were verified.

---

## 8. Final Report Format

After completing the workflow (or pausing at a gate), output a structured report with these exact sections:

```markdown
## SpecFlow Final Report

### Project Context
- **Project name:** AI Social Media Trend, Budget & Auto-Posting Manager
- **Action performed:** <New Project Setup | New Feature | Update Existing Feature | Update Project Constitution>
- **Relevant feature name:** <feature name or N/A>

### Workflow Status
- **Project inspection:** <Completed | Failed>
- **Constitution status:** <Created | Valid/Reviewed | Updated | Pending>
- **Specification status:** <Created | Updated | Skipped/N/A>
- **Clarification status:** <No critical ambiguities | Clarified (N questions) | Pending user input | Skipped/N/A>
- **Technical planning status:** <Created | Updated | Skipped/N/A>
- **Task generation status:** <Generated | Updated | Skipped/N/A>
- **Analysis status:** <Passed | Issues resolved & re-verified | Blocked on critical issues | Skipped/N/A>

### Generated or Updated Files
- `<exact/file/path>`

### Technical Summary
- **Main architecture decisions:** ...
- **Database changes planned:** ...
- **API changes planned:** ...
- **Security considerations:** ...
- **Important dependencies:** ...

### Task Summary
- **Total task count:** <N>
- **Frontend tasks:** <N>
- **Backend tasks:** <N>
- **Database tasks:** <N>
- **Testing tasks:** <N>

### Analysis Results
- **Issues identified:** ...
- **Issues resolved:** ...
- **Pending decisions:** ...
- **Remaining risks:** ...

### Implementation Readiness
- **Status:** <Ready for implementation | Not ready (reason)>
- **Next step:** Explicit user request to begin implementation (e.g., `/speckit-implement`), if ready.
```

---

## 9. Implementation Boundary

SpecFlow is strictly a planning and specification orchestrator. After successful consistency analysis:
- **Stop execution.**
- **Do not** generate application code or start implementing tasks.
- Report implementation readiness and wait for the user to explicitly invoke implementation (e.g., `/speckit-implement`).

## Implementation Approval Gate

This gate applies to **application code implementation**, not routine creation or updating of specification, plan, and task documents:

1. SpecFlow must always stop after successful specification, planning, task generation, and analysis.
2. Never start application implementation automatically.
3. When the user requests implementation, first inspect the approved specification, plan, and tasks.
4. Present the implementation approach, affected files/modules, database changes, and execution sequence.
5. Explicitly ask the user for approval before writing or modifying application code.
6. Begin implementation only after receiving clear approval.
7. If approval is not provided, do not start coding.
8. After approval, implement according to the approved tasks without expanding the scope unnecessarily.

---

## 10. Usage Examples

- **New Project Setup:**
  `/specflow` — `Action: New Project Setup`
- **New Feature:**
  `/specflow` — `Action: New Feature` | `Feature: User Authentication` | `Requirements: Secure signup, login, logout and JWT authentication using PostgreSQL.`
- **Update Existing Feature:**
  `/specflow` — `Action: Update Existing Feature` | `Feature: Brand Management` | `Change: Add brand deletion with ownership validation.`
- **Update Project Constitution:**
  `/specflow` — `Action: Update Project Constitution` | `Change: Add a new security or architecture principle.`
