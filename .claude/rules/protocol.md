# Memory Protocol

## Initialization
- If MEMORY.md is missing, bootstrap it using `@.claude/rules/create_memory.md`.
- Read MEMORY.md completely before touching any code or files.

## When to Update
- After every significant checkpoint
- After any architectural decision
- When a conflicting pattern is found and resolved (Rule 7)
- When approaching token budget limits (Rule 6)
- At the end of every session

## When to Update ARCHITECTURE.mmd
- When a new component, service, or data pipeline stage is added
- When a component is removed or renamed
- When data flow between components changes
- On any decision logged in Section 3 (Core Invariant Decisions) of MEMORY.md

## What Each Section Means
1. **Project Context & Purpose** — what this project is and who it serves
2. **Tech Stack & Invariants** — languages, frameworks, hard constraints
3. **Core Invariant Decisions** — architectural calls with dates and rationale
4. **Current State & Active Tasks** — live task list, updated as work progresses
5. **Failure Log** — failed approaches, doom loops, root causes (Rule 12)
6. **Rules of Thumb** — conventions distilled from real mistakes
