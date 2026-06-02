# AI Engineer Kit

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Claude Code](https://img.shields.io/badge/AI-Claude_Code-orange.svg)

A comprehensive framework designed to improve the reliability, simplicity, and efficiency of AI coding agents, specifically optimized for **Claude Code**. This kit provides a structured set of rules, a persistent memory system, and a suite of specialized engineering commands.

---

## 📁 Directory Structure

```
ai-engineer-kit/
├── CLAUDE.md                             ← lean hub, ~20 lines, loaded every session
├── .claude/
│   ├── rules/
│   │   ├── instructions.md               ← the 12 rules (auto-loaded)
│   │   ├── memory.md                     ← memory read/write protocol (auto-loaded)
│   │   └── create_memory.md              ← bootstrap: creates MEMORY.md if missing
│   └── commands/
│       ├── ai-technical-lead.md
│       ├── backend-systems-architect.md
│       ├── clean-architecture-rebuild.md
│       ├── codebase-audit.md
│       ├── full-startup-engineer.md
│       ├── ml-scientist-develop.md
│       ├── ml-scientist-experiment.md
│       ├── ml-scientist-export.md
│       ├── multi-agent-team.md
│       ├── performance-optimization.md
│       ├── production-debugging.md
│       ├── production-security-audit.md
│       ├── senior-devops-engineer.md
│       └── senior-frontend-engineer.md
├── .gitignore                            ← includes CLAUDE.local.md
├── LICENSE
└── README.md                             ← this file
```

---

## 🚀 Installation

### Option A: Claude Code Plugin (Global)
From within Claude Code, add the marketplace and install the plugin to make the kit available across all projects:
```bash
/plugin marketplace add shreyaskamathkm/ai-skills
/plugin install ai-engineer-kit@ai-engineer-kit
```

### Option B: Manual Setup (Per-Project)
To use this kit in a specific project, copy the core files to your project root:

1. Copy the `CLAUDE.md` file.
2. Copy the `.claude/` directory.

Claude will automatically bootstrap `MEMORY.md` and `ARCHITECTURE.mmd` on your first session using `@.claude/rules/create_memory.md`.

### Option C: Quick Start (curl)
For a new project, run the following to pull the latest core configuration:

```bash
# Download CLAUDE.md
curl -L https://raw.githubusercontent.com/shreyaskamathkm/ai-skills/main/CLAUDE.md -o CLAUDE.md

# Download the .claude rules and commands (requires svn or manual download)
# Note: GitHub doesn't support direct directory download via curl. 
# It is recommended to clone the repo or use the plugin.
```

---

## 🧠 Core Systems

### 1. The Rules System (`.claude/rules/`)
*   **instructions.md**: The foundational 12 rules for AI development (Simplicity First, Surgical Changes, Fail Loud, etc.).
*   **memory.md**: The protocol for how Claude should interact with the persistent memory file.
*   **create_memory.md**: A bootstrap template used by Claude to initialize `MEMORY.md` if it is missing.

### 2. The Memory System (`MEMORY.md`)
Claude maintains a persistent notebook of project context, tech stack invariants, architectural decisions, and a failure log. This file is automatically initialized on your first session and ensures continuity across subsequent sessions.

### 3. The Command System (`.claude/commands/`)
Specialized roles and workflows available as slash commands (e.g., `/ai-technical-lead`). Each command inherits the foundational 12 rules.

---

## 🛠 Available Commands

| Command | Type | Description |
| :--- | :--- | :--- |
| `/ai-technical-lead` | Role | Senior tech lead decision framework |
| `/backend-systems-architect` | Role | Backend architecture decisions |
| `/clean-architecture-rebuild` | Workflow | Architecture rebuild process |
| `/codebase-audit` | Workflow | Audit existing codebase |
| `/full-startup-engineer` | Role | Full-stack startup engineering mode |
| `/ml-scientist-develop` | Role | ML development workflow |
| `/ml-scientist-experiment` | Role | ML experimentation workflow |
| `/ml-scientist-export` | Role | ML model export workflow |
| `/multi-agent-team` | Role | Multi-agent coordination mode |
| `/performance-optimization` | Workflow | Performance audit and fix |
| `/production-debugging` | Workflow | Production incident debugging |
| `/production-security-audit` | Workflow | Security audit process |
| `/senior-devops-engineer` | Role | DevOps engineering mode |
| `/senior-frontend-engineer` | Role | Frontend engineering mode |

---

## 📝 Customization

- **CLAUDE.md**: Update the `Workflow` and `Gotchas` sections with project-specific commands and common pitfalls.
- **CLAUDE.local.md**: Create this file (gitignored) for personal notes, local environment paths, or private project details.

---

## 💡 Rule Application Guide

The following examples demonstrate the core principles of the 12-Rule framework in practice.

### 1. Think Before Coding (Rules 1 & 8)
- **Anti-Pattern**: Silently assuming export formats, scopes, or file locations.
- **Fix**: Surface assumptions explicitly. Ask for clarification on scope, format, and volume before writing a single line of code.

### 2. Simplicity First (Rules 2 & 5)
- **Anti-Pattern**: Using complex design patterns (like Strategy or Factory) for a single-use calculation.
- **Fix**: Write the minimum amount of code that solves the problem. Refactor for flexibility only when a second or third requirement actually emerges.

### 3. Surgical Changes (Rule 3 & 11)
- **Anti-Pattern**: "Drive-by" refactoring where you improve unrelated validation logic or formatting while fixing a bug.
- **Fix**: Touch only the lines required for the task. Match the surrounding style exactly, even if you disagree with it.

### 4. Goal-Driven Execution (Rules 4, 9 & 12)
- **Anti-Pattern**: Fixing a bug without first reproducing it with a failing test.
- **Fix**: Define clear success criteria. Write a failing test → implement the fix → verify the test passes.

### 5. Fail Loud (Rule 12)
- **Anti-Pattern**: Silently catching exceptions during database migrations or critical processes.
- **Fix**: Ensure failures are explicit and stop execution. Never "pass" on a failure that compromises system integrity.

---

## 🙏 Acknowledgments & Inspiration
...
This project is heavily inspired by:
*   [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — The original 4-rule framework.
*   [Karpathy's Claude.md Coding Guide](https://youmind.com/landing/x-viral-articles/karpathy-claude-md-coding-guide) — Insights into LLM coding pitfalls.
