# H-MAODS Product Whitepaper (v1.1 — Consumer & Tiered-Compute Edition)

**Full Name:** Human-Steerable Multi-Agent Orchestration & Deliberation System  
**One-Liner:** Heavyweight multi-model verification under the hood, dead-simple chat on the surface—a consumer-facing AI assistant with dynamic compute unlocking and "tenth-man" dissent protection.

---

## 1. The Problem: Why Single-Model Chat Isn't Enough for Everyday High-Stakes Tasks

Most everyday users rely on a single model for everything, which creates three practical problems:
1. **Confident Hallucinations & Stale Info:** A single model can sound completely convincing while giving outdated travel/shopping advice, broken scripts, or factual blind spots.
2. **Manual Multi-Model Comparison Is Tedious:** Checking two or three models yourself means juggling tabs, copying/pasting prompts, and manually spotting contradictions.
3. **Uncontrolled Compute vs. Consumer Pricing:** Running full multi-model deliberation on every prompt burns too many tokens and adds latency—making flat-rate consumer pricing unsustainable if over-triggered.

**H-MAODS approach:** Keep multi-model independence, cross-examination, external verification, and sandbox testing running behind a clean, low-friction interface—and tie compute depth dynamically to task complexity and user tiers.

---

## 2. Core Value Propositions (Consumer-Facing)

1. **Isolated Multi-Model Deliberation & Cross-Review**  
   Multiple distinct models (e.g., across OpenAI, Anthropic, Google, xAI, or local/open-weights models) analyze the prompt independently first—preventing early anchoring or herd behavior—before critiquing each other's reasoning and assumptions.
2. **"Tenth-Man" Dissent Protection**  
   Majority agreement does not automatically win. Objections are graded by severity (e.g., P0 factual/logic/security flaws vs. P2 stylistic nitpicks). A single well-grounded P0/P1 objection triggers targeted verification and surfaces minority warnings instead of burying them.
3. **External Evidence & Sandbox Execution First**  
   Instead of relying purely on model-to-model debate, claims can be checked against primary/independent sources (filtering out syndicated/copy-paste articles), and code or data tasks can be run and tested in a sandbox before presenting results.
4. **Proactive Follow-Up Suggestions (Opt-In)**  
   Beyond answering the prompt, the system can flag overlooked edge cases, risks, or improvements—with estimated upside, cost, and risk—so the user decides whether to expand scope.
5. **Always-On Human Steering & Rollback**  
   Users can jump in mid-run ("soft interrupts") to redirect or challenge assumptions, roll back to earlier checkpoints, and require explicit approval for high-impact or destructive actions.

---

## 3. Business & Routing Model: Tiered Compute Unlocking

Rather than running heavy multi-model pipelines on trivial prompts, compute scales dynamically based on detected task risk/complexity, manual override, and plan tier:

| Compute Tier | Typical Triggers | Backend Pipeline | Target Tier / Access |
| :--- | :--- | :--- | :--- |
| **L1 — Lightweight / Fast** | Casual chat, quick edits, simple Q&A, basic translation | Single fast/cost-effective model, low latency (~80% of daily traffic) | **Free / Base Plan** (high daily allowance) |
| **L2 — Standard Dual-Check** | Research summaries, everyday coding, general fact-checking, trip/buying comparisons | 2 diverse models independent pass + cross-critique + basic web source check | **Pro Subscription** (monthly compute credits + top-ups) |
| **L3 — Deep Deliberation** | Complex engineering, high-stakes analysis, historical/technical deep dives, multi-step media editing | 3–4 models independent pass + forced dissent checks + sandbox test/iteration + audit trail | **Ultra / Pay-As-You-Go Credits** (can also be unlocked on demand) |

* **Auto + Turbo Override:** Defaults to automatic routing within the user's tier/budget, with a one-click **"Deep Check / Turbo"** toggle when a user wants maximum scrutiny on a specific task.

---

## 4. System Architecture (9 Core Modules)

1. **User Control Center:** Mid-task interruption ("soft interrupt"), goal/constraint updates, vetoes, and human-in-the-loop approvals for sensitive actions.
2. **Model Router & Compute Manager:** Multi-provider routing, complexity/risk classification, credit/budget enforcement, and circuit breakers.
3. **Independent Analysis & Collaboration:** Context-isolated initial responses; dynamic task participation rather than rigid permanent roles.
4. **Cross-Review & Dissent Engine:** Structured critique, severity grading (P0–P2), and preserved dissent logs.
5. **External Evidence & Verification:** Source-independence checks, sandbox code execution/testing, and targeted media/output checks.
6. **Iterative Refinement Loop:** Targeted fixes, regression checks, version snapshots, and explicit stopping/escalation rules when unresolved.
7. **Proactive Expansion Advisor:** Surfaces adjacent risks or enhancements with cost/risk trade-offs without silently altering user goals.
8. **Versioning & Audit Log:** Blackboard-style structured logs tracking prompts, independent drafts, objections, evidence links, edits, and rollbacks.
9. **Permissions, Security & Sandbox:** Tool scoping, isolated execution sandboxes, secret management, prompt-injection isolation, and emergency stop.

---

## 5. Suggested Build Roadmap

* **Phase 1 (MVP):** Multi-provider API wrapper + isolated first pass + cross-critique & minority dissent flag + mid-run user steering + basic credit counter.
* **Phase 2 (Verification & Rollback):** Web/source verification + sandboxed code runner + checkpoint snapshots & rollback.
* **Phase 3 (Adaptive Routing & Polish):** L1/L2/L3 auto-routing, structured cards instead of raw debate walls, and proactive suggestion cards.

---

## Looking for Collaborators & Engineering Feedback

This repository currently hosts the v1.1 design specification. If you are an AI engineer or full-stack builder interested in multi-agent orchestration (LangGraph, AutoGen, custom state machines) and want to collaborate on turning this into a lightweight consumer MVP, feel free to open an **Issue** or reach out!
