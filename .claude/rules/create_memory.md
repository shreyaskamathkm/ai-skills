# Memory Bootstrap

## Instruction
Check if `MEMORY.md` exists at the project root. If not, create it now using the template below. 

Alongside creating `MEMORY.md`, also create a skeleton `ARCHITECTURE.md` at the project root with a placeholder flowchart (or infer one from the repo).

Once created, notify the developer. Do not proceed with other tasks until these files are initialized.

## MEMORY.md Template
```markdown
# MEMORY.md — Persistent Project Context Notebook

> [!IMPORTANT]
> **Instructions for the AI Agent:**
> 1. **Read on Session Start:** Read this file completely to absorb project history, active tasks, and core invariants.
> 2. **Update on Checkpoints:** Update this notebook immediately after completing any significant checkpoint or changing task status.
> 3. **Document Conflict Resolution:** When conflicting patterns are identified, document the resolution in the "Core Invariant Decisions" section.

---

## 1. Project Context & Purpose
*   **Project Name:** [Insert Project Name]
*   **Description:** [Short description of core objectives]
*   **Key Users/Clients:** [Who uses this product]

---

## 2. Tech Stack & Invariants
*   **Languages:** [e.g., TypeScript, Python]
*   **Frameworks:** [e.g., React, FastAPI]
*   **Core Invariants:** [e.g., "Always use functional components"]

---

## 3. Core Invariant Decisions
| Date | Decision / Chosen Pattern | Alternative/Rejected Pattern | Context & Rationale |
| :--- | :--- | :--- | :--- |
| [Date] | [Chosen pattern] | [Alternative pattern] | [Rationale] |

---

## 4. Current State & Active Tasks
- `[ ]` **Phase 1: Foundation**
  - `[ ]` Task 1.1: [Task title]

---

## 5. Failure Log & Rejected Approaches
*Record failed attempts here to prevent "doom loops" (Rule 6/12).*

| Date | Task | Approach Attempted | Error/Failure Symptom | Root Cause & Lesson |
| :--- | :--- | :--- | :--- | :--- |
| [Date] | [Task] | [Approach] | [Error Message] | [Root Cause] |

---

## 6. Rules of Thumb
*   *Convention 1:* [e.g., "Always use async/await for DB calls"]
```
