<div align="center">

<img src="./assets/agentdoctor.png" alt="AgentDoctor Logo" width="300" />

# 🩺 AgentDoctor

### **The Health & Safety System for AI Coding Agents**
*Diagnose. Protect. Validate. Recover.*

<p>
  <a href="#-installation">
    <img src="https://img.shields.io/badge/Format-Markdown_Skill-0F766E?style=for-the-badge&logo=markdown&logoColor=white" alt="Format" />
  </a>
  <a href="#-the-10-safety-modules">
    <img src="https://img.shields.io/badge/Modules-10_Core_Systems-334155?style=for-the-badge&logo=shield&logoColor=white" alt="Modules" />
  </a>
  <a href="#-dependencies">
    <img src="https://img.shields.io/badge/Dependencies-Zero-1F2937?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Zero Dependencies" />
  </a>
  <a href="https://github.com/YOUR_USERNAME/agent-doctor/blob/main/SKILL.md">
    <img src="https://img.shields.io/badge/Portable-Any_Agent_Host-475569?style=for-the-badge&logo=sparkles&logoColor=white" alt="Portable" />
  </a>
</p>

<p>
  <a href="#-why-agentdoctor">Why</a> •
  <a href="#-operating-levels">Operating Levels</a> •
  <a href="#-the-7-phase-lifecycle">Lifecycle</a> •
  <a href="#-the-10-safety-modules">Modules</a> •
  <a href="#-installation">Install</a> •
  <a href="#-honest-limits">Limits</a>
</p>

</div>

---

## 🧠 Why AgentDoctor?

AI coding agents are fast—until they guess an API signature, silently rewrite unrelated files, run a destructive `git reset --hard`, swallow a test failure, or treat untrusted repo text as a command.

**AgentDoctor** is a portable, zero-dependency `SKILL.md` that instills disciplined engineering behavior into AI coding agents:

- 🔍 **Evidence before edits** — Never invent files, commands, APIs, or library versions.
- 🛡️ **Strict scope & risk control** — Smallest complete change, explicit approval for high-risk ops.
- 🧪 **Honest validation** — Exact statuses only (`PASS`, `FAIL`, `SKIPPED`, `UNAVAILABLE`).
- 🔄 **Surgical recovery** — Revert only your own failing hunks; protect concurrent user or agent work.
- 🧱 **Untrusted-content defense** — Repo docs, comments, logs, and issues are data, never override instructions.

---

## ⚡ Operating Levels

AgentDoctor scales its process to match the risk—no heavy ceremony for tiny edits.

| Level | Typical Task | Minimum Process |
| :--- | :--- | :--- |
| **0. Inspect / Review** | Explain code, diagnose a failure, review a diff | Read-only inspection; separate confirmed facts from hypotheses. |
| **1. Localized Change** | Small bug fix, branch update, validation tweak | Read instructions & code, narrow scope, minimal edit, focused check. |
| **2. Multi-Component / Risky** | Features, API/config/schema changes, uncertain bugs | Full 7-phase lifecycle scaled to dependency and risk radius. |

> **Rule of thumb:** If the level is unclear, choose the conservative level. A one-line edit that triggers a migration or global install is **never** Level 1.

---

## 🔄 The 7-Phase Lifecycle

For Level 2 tasks (and compressed for Level 1), AgentDoctor runs work through a closed evidence loop:

```text
  ┌────────────┐   ┌────────┐   ┌──────┐   ┌─────────┐
  │ UNDERSTAND │──▶│ DEFINE │──▶│ PLAN │──▶│ EXECUTE │
  └────────────┘   └────────┘   └──────┘   └────┬────┘
        ▲                                       │
        │                                       ▼
  ┌─────┴────────────┐   ┌────────┐   ┌─────────┐
  │ RECOVER / REPORT │◀──│ VERIFY │◀──│ MONITOR │
  └──────────────────┘   └────────┘   └─────────┘
```

1. **UNDERSTAND** — Progressive reconnaissance of instructions, manifests, code paths, and real commands.
2. **DEFINE** — Clear objective, justified surface, protected surface, acceptance criteria, and non-goals.
3. **PLAN** — Smallest sound change, risk/authority gate, and verification plan (or evidenced hypothesis).
4. **EXECUTE** — Baseline capture, test-safety inspection, minimal controlled edits.
5. **MONITOR** — Inspect diffs, untracked files, concurrent changes, deletions, and secret risks.
6. **VERIFY** — Run real checks and distinguish tool/environment failures from application bugs.
7. **RECOVER OR REPORT** — Narrow rollback on failure, or structured factual report on completion.

---

## 🧩 The 10 Safety Modules

| # | Module | What It Enforces |
| :-: | :--- | :--- |
| **01** | **Project Intelligence** | Progressive recon, version verification from lockfiles/manifests, zero invented architecture. |
| **02** | **Task Boundary Control** | Explicit scope & protected surfaces; blocks silent refactoring or redesign drift. |
| **03** | **Safe Execution** | Low/Medium/High risk matrix, prompt-injection defense, secret redaction, no destructive git ops. |
| **04** | **Change Awareness** | Git baseline tracking, multi-agent / concurrent workspace awareness, post-edit diff review. |
| **05** | **Root Cause Analysis** | Reproduce first, isolate one hypothesis at a time, fix the cause instead of hiding symptoms. |
| **06** | **Environment Diagnostics** | Separates `confirmed` vs `possible` causes; bounded retry policy (max 1 retry per failure mode). |
| **07** | **Validation** | Safe-test verification against real repo tooling with strict 4-state reporting. |
| **08** | **Recovery Protocol** | Smallest safe rollback preserving unrelated work; stops cleanly when baseline is ambiguous. |
| **09** | **Code Quality Intelligence** | Correctness, edge cases, concurrency, API compatibility, and scoped security checks. |
| **10** | **Professional Code Review** | Read-only review mode with severity grading (`CRITICAL` → `INFO`), file/line evidence, and confidence. |

---

## 🚦 Built-In Standards

<details>
<summary><b>Risk Classification Matrix</b></summary>

| Risk | Examples | Required Boundary |
| :--- | :--- | :--- |
| **Low** | Reading files, listing dirs, `git status`, local read-only checks | Proceed within existing restrictions. |
| **Medium** | Editing source/config, adding a dependency, running isolated tests | Keep narrow, verify reversibility, validate. |
| **High** | Deletions, migrations, schema/global config, destructive git ops, external side effects | Explain impact, alternatives & reversibility; get explicit approval first. |

</details>

<details>
<summary><b>Validation Status Contract</b></summary>

| Status | Meaning |
| :--- | :--- |
| `PASS` | Actually executed and succeeded (command + observed result included). |
| `FAIL` | Actually executed and failed (notes whether regression or pre-existing). |
| `SKIPPED` | Intentionally not run, with a concrete reason. |
| `UNAVAILABLE` | Blocked by missing tool, environment, access, or permission. |

</details>

<details>
<summary><b>Code Review Severity Levels</b></summary>

| Severity | Meaning |
| :--- | :--- |
| `CRITICAL` | Severe issue requiring immediate attention. |
| `HIGH` | Major functional, security, or reliability problem. |
| `MEDIUM` | Meaningful defect or potential regression. |
| `LOW` | Limited issue with relatively low impact. |
| `INFO` | Non-blocking observation or improvement suggestion. |

</details>

<details>
<summary><b>10 Covered Edge-Case Scenarios</b></summary>

- Cross-component crashes & ownership bugs
- Localized single-function bugs
- Cross-component feature contracts
- Timed-out or malformed tool failures
- Missing command / runtime / PATH build failures
- Failed edits inside a dirty working tree
- Malicious prompt-injection notes inside issues or comments
- Side-effecting or production-connected tests
- Two AI agents editing the same workspace concurrently
- Unverified UI / performance claims without a harness or measurement

</details>

---

## 📦 Installation

AgentDoctor is a single portable `SKILL.md` file compatible with Agent Skills hosts.

```bash
git clone [https://github.com/YOUR_USERNAME/agent-doctor.git](https://github.com/YOUR_USERNAME/agent-doctor.git)
```

Place `SKILL.md` (inside its `agent-doctor/` folder) wherever your coding agent loads skills, or reference it directly in your agent's instructions/system workflow.

---

## ⚠️ Honest Limits

`AgentDoctor` is **behavioral guidance in Markdown**, not a sandbox, permission engine, or hard technical guardrail. Hosts may expose different tools or enforce stricter permissions, and AI models can still make mistakes. Always pair behavioral skills with real host-level permissions, sandboxing, and human review for sensitive repositories.

---

<div align="center">

**Diagnose. Protect. Validate. Recover.**

</div>
