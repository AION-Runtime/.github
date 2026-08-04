# AION-Runtime
### The AI Operating System & World Model Runtime for Long-Horizon Autonomous Agents

*"From minutes to days — agents that remember, reason, and scale."*

**Document type:** Primary technical & strategic reference
**Audience:** Research collaborators, engineering contributors, investors, academic labs
**Status:** Pre-alpha / architecture and roadmap definition

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [The Problem](#2-the-problem)
3. [Technical Architecture](#3-technical-architecture)
4. [Repository Structure & Responsibilities](#4-repository-structure--responsibilities)
5. [Competitive Analysis](#5-competitive-analysis)
6. [Research Grounding](#6-research-grounding)
7. [System-Level Design Requirements](#7-system-level-design-requirements)
8. [24-Month Roadmap](#8-24-month-roadmap)
9. [Validation Plan](#9-validation-plan)
10. [Risks & Pitfalls to Avoid](#10-risks--pitfalls-to-avoid)
11. [Go-to-Market & Community Strategy](#11-go-to-market--community-strategy)
12. [Contributor Checklist](#12-contributor-checklist)
13. [Appendix A — References](#appendix-a--references)
14. [Appendix B — Glossary & Abbreviations](#appendix-b--glossary--abbreviations)

---

## 1. Executive Summary

AION-Runtime is a **systems-level runtime for autonomous AI agents** — not an agent framework, not a prompt library, but an **Agent Operating System (AOS)**: a kernel-like layer that sits between the agent's reasoning loop and the underlying hardware, providing the primitives that long-horizon autonomy actually requires.

Today's agents perform well on tasks under 30 minutes and collapse on tasks spanning hours or days. This is not a model problem — it is an **architecture problem**. Three root causes recur across every failure mode documented in 2026 agent research: context saturation, uncontrolled compute cost, and decision drift. AION addresses all three as **system properties**, not as prompting tricks:

| Failure mode | System-level answer |
|---|---|
| Context saturation → the agent forgets | **World Model** (LIFT IR): a persistent, versioned knowledge graph replacing the text context window |
| Exploding GPU cost → the agent is economically unviable beyond a few hours | **NEURAX**: an analytical cost compiler that predicts FLOPs/VRAM/latency/€ *before* every action |
| Decision drift → the agent contradicts its own earlier work | **Consistency Checker**: a system-level guard that verifies every proposed action against full history before allowing execution |

AION reuses two mature, already-built Rust components — **LIFT** (a unified IR for AI/quantum computation) and **NEURAX** (an analytical cost compiler) — repurposed as the World Model substrate and the cost-aware scheduler, respectively. This gives the project an unusually short path from architecture document to working prototype: approximately 80% of the core logic already exists and needs integration, not invention.

The market context is favorable: the AI Operating System category is estimated at $12.85B in 2025, projected to reach $107.6B by 2033 (30.5% CAGR), and multiple well-funded startups (Sycamore — $65M seed, Conduct — $60M Series A) are pursuing adjacent problems without AION's specific combination of a persistent structured IR, an analytical cost compiler, and a system-level consistency guarantee, implemented natively in Rust.

This document is the single reference for understanding, contributing to, evaluating, or adopting AION-Runtime.

---

## 2. The Problem

### 2.1 Where agents break down

| Issue | Mechanism | Consequence |
|---|---|---|
| **Context saturation** | Agents rely on a finite text context window as their only memory. | The agent "forgets" what it did 2 hours ago and makes contradictory decisions. |
| **Exploding cost** | Every action triggers an LLM call on expensive GPU hardware, with no cost visibility ahead of execution. | An 8-hour workflow can cost €500–1,000 in compute — with no warning. |
| **Decision drift** | Without persistent, queryable state, the agent has no mechanism to check a new decision against its own history. | The agent undoes its own earlier work or produces internally inconsistent output. |

### 2.2 Why existing approaches don't solve this

| Approach | Why it falls short |
|---|---|
| Longer prompts / bigger context windows | Physical ceiling (today, practically ~128K–1M tokens); pushes the problem back, doesn't remove it. |
| RAG (retrieval-augmented generation) | Good for fact lookup, not for reasoning over a complete causal history of actions and decisions. |
| Vector-store memory | Stores facts as embeddings, not causal relations or evolving world state. |
| Recursive / reflective agents | Multiply cost and error surface rather than reducing them. |

### 2.3 Real-world cost of the gap

| Sector | Estimated global annual loss | Root cause |
|---|---|---|
| Financial services | €15–20B | Manual due diligence, missed time-sensitive opportunities |
| R&D / pharma | €8–12B | Slow literature review and experimental iteration |
| Complex customer support | €5–10B | High resolution time, escalations |
| Legal & compliance | €4–8B | Slow contract analysis, human error at scale |

Enterprises are willing to pay significantly for agents that can operate unsupervised for hours — but only once the three failure modes above are solved at the systems level.

---

## 3. Technical Architecture

### 3.1 High-level architecture

```mermaid
flowchart TB
    User[User / Task Request] --> Agent[Agent Orchestrator]

    subgraph AION["AION Core (Stateful Runtime)"]
        WM[World Model<br/>LIFT IR — persistent knowledge graph]
        Sched[Scheduler<br/>NEURAX — cost-aware planning]
        Mem[Tiered Memory Manager<br/>L0 VRAM / L1 RAM / L2 Disk]
        Check[Consistency Checker<br/>drift detection + rollback]
    end

    Agent <--> WM
    Agent --> Sched
    Agent --> Check
    Agent --> Mem

    Sched -->|selected plan| Agent
    Agent -->|execute| Tool[LLM inference / Tools / DB]
    Tool -->|result| WM

    Mem -->|persist / restore| Disk[(Disk / Cold Storage)]

    subgraph Distributed["Distributed Runtime (Kubernetes)"]
        Helm[aion-helm orchestrator]
    end

    AION -.deployed via.-> Distributed
```

### 3.2 Core concepts

| Concept | Description | Backing technology |
|---|---|---|
| **World Model** | A persistent, graph-based representation of everything the agent has observed, done, and decided. Nodes: entities, actions, observations. Edges: relations. Versioned and queryable. | `aion-lift` (built on the LIFT IR) |
| **Cost-Aware Scheduler** | Predicts FLOPs, VRAM, latency, and monetary cost for every *candidate* action before execution, and selects the most cost-effective viable plan. | `aion-neurax` (analytical compiler, not a learned model) |
| **Tiered Memory Manager** | Hierarchical cache (L0 GPU VRAM → L1 CPU RAM → L2 Disk) with promotion/demotion policies, keeping the World Model alive indefinitely without saturating VRAM. | `aion-memory` (LMCache adapter) |
| **Consistency Checker** | Compares every proposed action against the World Model's full history before allowing execution; rejects contradictions and supports rollback to the last coherent state. | `aion-core` |
| **Distributed Runtime** | A Kubernetes-native orchestrator providing durable execution, crash recovery, and multi-agent, multi-cluster deployment. | `aion-helm` |

### 3.3 Execution flow (sequence)

```mermaid
sequenceDiagram
    participant User
    participant Agent as Agent (aion-core)
    participant WM as World Model (LIFT)
    participant Sched as Scheduler (NEURAX)
    participant Mem as Memory (LMCache)
    participant Runtime
    participant GPU as GPU / vLLM

    User->>Agent: "Analyze this 500-page contract"
    Agent->>WM: load_state()
    WM->>Mem: load_from_cache(key)
    Mem-->>WM: prior state (or empty)
    WM-->>Agent: initial state

    loop until task complete
        Agent->>Sched: plan_next_action(world_state)
        Sched->>Sched: NEURAX predicts cost per candidate action
        Sched-->>Agent: ranked plan
        Agent->>Agent: select lowest-cost viable action
        Agent->>Runtime: execute(action)
        Runtime->>GPU: inference call
        GPU-->>Runtime: result
        Runtime-->>Agent: result
        Agent->>WM: update_state(result)
        WM->>Mem: persist_state()
        Agent->>User: progress update
    end

    Agent->>User: final synthesis, risks, recommendations
```

### 3.4 What changes structurally

| Aspect | Before (stateless agents) | After (AION) |
|---|---|---|
| State | Ephemeral, lost each step | Persistent, versioned (World Model) |
| Memory | Bounded text context | Structured knowledge graph, effectively unbounded |
| Planning | Ad hoc, per-step LLM decision | Compiled, cost-annotated (NEURAX) |
| Coherence | Unverified | Verified before every action (Consistency Checker) |
| Cost | Opaque until the bill arrives | Predicted and optimized ahead of execution |
| Failure recovery | Restart from zero | Rollback to last coherent state |

---

## 4. Repository Structure & Responsibilities

```mermaid
flowchart TD
    subgraph Org["AION-Runtime Organization"]
        GH[".github — governance, profile"]
        DOCS["docs — architecture, ADRs"]

        subgraph Core["Foundational Libraries"]
            LIFT["aion-lift — IR & World Model"]
            NEURAX["aion-neurax — cost compiler"]
            MEMORY["aion-memory — tiered cache"]
        end

        subgraph RT["Runtime & Orchestration"]
            CORE["aion-core — agent loop, scheduler, checker"]
            HELM["aion-helm — Kubernetes charts"]
        end

        subgraph Comm["Validation & Adoption"]
            EX["aion-examples — reference agents"]
            BENCH["aion-benchmarks — performance suite"]
        end
    end

    LIFT --> CORE
    NEURAX --> CORE
    MEMORY --> CORE
    CORE --> HELM
    CORE --> EX
    CORE -.-> BENCH
```

| Repository | Role | Depends on | Consumed by |
|---|---|---|---|
| **`.github`** | Organization profile, contribution guide, code of conduct, issue/PR templates. | — | All visitors and contributors |
| **`docs`** | Architecture Decision Records (ADRs), specifications, user guides, API docs. | Fed by decisions in all other repos | Developers, researchers, users |
| **`aion-lift`** | Defines the World Model format: node types (Entity, Action, Observation), edge/relation types, binary serialization. 100% Rust, minimal dependencies. | None (foundation layer) | `aion-core`, `aion-memory`, `aion-neurax` |
| **`aion-neurax`** | Analytical cost compiler. Predicts FLOPs, VRAM, latency, and € cost of a candidate action from hardware profiles and action type — no learned model, pure analytical formulas. | `aion-lift` (reads action IR) | `aion-core` scheduler |
| **`aion-memory`** | Manages the L0 (VRAM) / L1 (RAM) / L2 (Disk) tiered cache via an LMCache adapter (or local fallback), with promotion/demotion policies. | `aion-lift` (serializes World Model) | `aion-core` runtime |
| **`aion-core`** | The orchestrator: agent loop, Scheduler (invokes NEURAX), Consistency Checker, action executor, HTTP API (Actix-web). | `aion-lift`, `aion-neurax`, `aion-memory` | End users, `aion-helm`, `aion-examples` |
| **`aion-helm`** | Kubernetes Helm charts for deploying `aion-core` and its dependencies at cluster scale, with multi-agent, multi-cluster support. | Docker images built from other repos | Platform / MLOps teams |
| **`aion-examples`** | Runnable reference agents (due diligence, RAG, scientific research) demonstrating real use cases. | `aion-core` | New adopters, researchers |
| **`aion-benchmarks`** | Performance suite comparing AION against LangGraph, AutoGen, and other frameworks on long-horizon tasks. | `aion-core` | Researchers, contributors, evaluators |

### 4.1 Reusing existing work: LIFT and NEURAX

AION's fastest path to a working prototype comes from **repurposing** two already-mature Rust projects rather than building from scratch:

- **NEURAX** was built as an analytical compiler predicting the FLOPs/VRAM/latency cost of a neural network architecture in under 50ms, without running it. In AION, the same cost formulas are applied to *agent actions* instead of static model architectures — an LLM call, a tool invocation, or a database query all become "candidate architectures" NEURAX can cost out.
- **LIFT** was built as a unified intermediate representation spanning tensors, relations, and (originally) quantum/classical computation. In AION, its graph and serialization primitives become the **World Model**: the persistent structure that stores everything the agent knows, indexed and queryable, and serializable to the tiered memory backend.

This reuse is a genuine architectural advantage: the IR and the cost compiler are both already implemented, tested, and in Rust — the remaining work is the orchestration layer (`aion-core`) that connects them into an agent loop.

---

## 5. Competitive Analysis

### 5.1 Positioning: system vs. application layer

| Competitor category | Examples | Positioning | AION's differentiation |
|---|---|---|---|
| Agent scripting frameworks | LangGraph, AutoGen, CrewAI | Library-level workflow orchestration; no persistent structured memory, no cost-aware planning | AION is a runtime/OS layer beneath the agent, not a scripting library |
| Memory-only systems | Mem0, EverMemOS, Aeon | Solve persistence but not planning or orchestration | AION couples memory (LIFT) with planning (NEURAX) and verification (Consistency Checker) |
| Application-layer agent OS | Qualixar OS, AIOS (Alation) | Sit above existing frameworks; no true system kernel for agents | AION implements kernel-like primitives: memory as a managed resource, cost as a scheduling metric |
| Embodied / robotics agent OS | rosaOS, PhyAgentOS | Domain-specific to robotics | AION is domain-general (finance, R&D, support, code) |
| UI-centric "agent OS" | Microsoft Project Aion (leaked) | Front-end / Copilot layer, not a backend runtime | AION is the backend runtime that executes and persists agent state |

### 5.2 Feature comparison

| Capability | LangGraph / AutoGen | Mem0 / EverMemOS | AIOS / Qualixar OS | **AION** |
|---|---|---|---|---|
| Persistent structured memory | ❌ | ✅ (memory only) | Partial | ✅ (LIFT IR graph) |
| Cost-aware planning | ❌ | ❌ | ❌ | ✅ (NEURAX) |
| Consistency / drift verification | ❌ | ❌ | ❌ | ✅ (Consistency Checker) |
| Native Rust implementation | ❌ (Python/TS) | ❌ | ❌ | ✅ |
| Kubernetes-native orchestration | ❌ | ❌ | Partial | ✅ (`aion-helm`) |
| Tiered memory hierarchy (L0/L1/L2) | ❌ | ❌ | ❌ | ✅ (LMCache adapter) |
| Crash recovery / exact resume | ❌ | Partial | ❌ | ✅ (versioned snapshots) |

### 5.3 What a traditional OS does vs. what AION does

| Dimension | Traditional OS (Linux/Windows) | Agentic OS (AION) |
|---|---|---|
| Management unit | Processes, threads, files | Agents, contextual memory, tools |
| Scheduling basis | CPU time, I/O | Context, tool access, budget |
| Memory model | RAM + disk, deterministic | Structured, persistent, versioned World Model |
| State character | Deterministic, predictable | Probabilistic, goal-directed |
| Interaction pattern | Human → program | Agent ↔ agent, agent ↔ tools, agent ↔ human |

AION does not replace Linux or Kubernetes — it is a **coordination layer above them**, in the same relationship a language runtime (JVM) has to an OS, but specialized for the resource types agents actually consume: contextual memory, tool budget, and decision coherence.

---

## 6. Research Grounding

AION's architecture is not invented in a vacuum — each of its four pillars maps to an active, named research problem documented in 2026 publications. This section grounds the design in the literature and identifies where AION differs from prior work.

### 6.1 Memory as a system resource

| Reference | Contribution | Relation to AION |
|---|---|---|
| Aeon (2026) | Neuro-symbolic cognitive OS redefining memory as a managed OS resource ("Memory Palace") | Conceptual precedent; AION implements the equivalent as a concrete Rust IR (LIFT) rather than a theoretical framework |
| EverMemOS (ACL 2026) | Self-organizing memory OS with an "engram-inspired" lifecycle for computational memory | Inspiration for World Model lifecycle management; EverMemOS treats memory in isolation, without a coupled scheduler |
| Oracle Agent Memory (2026) | Frames agent memory as a systems problem requiring database-grade persistence, indexing, and contextual retrieval | Validates AION's decision to treat the World Model as a first-class, indexed store rather than an ad hoc cache |
| ClawVM (2026) | Harness-managed virtual memory for stateful tool-using LLM agents | Direct precedent for treating agent memory as paged, tiered, and durable — the same principle behind `aion-memory`'s L0/L1/L2 hierarchy |

### 6.2 Cost-aware planning

| Reference | Contribution | Relation to AION |
|---|---|---|
| CostBench (2026, ACL Anthology) | Benchmark showing a substantial gap in cost-aware planning; performance drops ~40% under dynamic conditions, even for frontier models | Motivates NEURAX: no current agent framework treats cost as a first-order planning signal |
| CATS — Cost-Augmented Monte Carlo Tree Search (2026) | Brings explicit cost-awareness into LLM-guided planning | Complementary planning-search technique that could sit atop NEURAX's cost predictions |
| INTENT (2026) | Lightweight inference-time framework for budget-aware tool use | Related but simulation-based (uses an LLM to *simulate* tool outcomes); NEURAX instead uses analytical, deterministic cost formulas, avoiding the extra inference cost of simulation |

### 6.3 Consistency and coherence

| Reference | Contribution | Relation to AION |
|---|---|---|
| Veritas (2026) | Structures and verifies LLM knowledge to generate logically coherent behavior trees, validated on 67 Minecraft long-horizon tasks and 116 AndroidWorld tasks | Direct precedent for the Consistency Checker's approach: verification against structured history, not just prompt-level self-critique |
| "Verify Before You Commit" (2026) | Enforces verification over internal belief states before action commitment | Same design principle as AION's pre-execution consistency gate |
| LHC benchmark (2026) | Audit-validated benchmark for long-horizon coherence in 8B-class agent models | Candidate evaluation benchmark for AION's Consistency Checker |

### 6.4 World models for agents

| Reference | Contribution | Relation to AION |
|---|---|---|
| R-WoM (2026) | Retrieval-augmented world model for computer-use agents; improves OSWorld performance by 25.3% | Validates the value of a persistent, queryable world representation over raw context |
| EvoAgent (2026) | Autonomous-evolving agent with a continual world model | Related direction; AION's World Model is explicit/graph-based rather than learned/latent |
| PAN (2025) | World model for long-horizon simulation | Precedent for long-horizon state representation, at the simulation rather than production-runtime level |

### 6.5 Agent operating systems

| Reference | Contribution | Relation to AION |
|---|---|---|
| Agent Operating Systems (AOS) paper (2026) | Introduces the theoretical framework: "a systems architecture that integrates an agentic control plane into existing operating systems" | Provides AION's conceptual vocabulary; AION is a concrete Rust implementation of this pattern |
| Agent libOS (2026) | Library-OS-inspired runtime substrate for LLM agents | Closest architectural cousin; implemented in Python, whereas AION is Rust-native and adds NEURAX-style cost planning, which Agent libOS does not include |
| AIOS (agiresearch, Rutgers) | Agent-centric OS abstraction layered above the OS kernel | Does not address long-horizon persistence or cost-aware scheduling — the two gaps AION targets directly |

**Honest framing:** none of the above papers claim to solve the *combination* AION targets (persistent structured IR + analytical cost compiler + system-level consistency guarantee, in a production Rust runtime). Each solves one dimension. AION's research contribution, if formalized as a publication, would be precisely this integration — and the empirical question of whether integrating them compounds their individual benefits or introduces new failure modes (e.g., consistency-checking overhead vs. planning latency) is itself worth measuring and reporting honestly, including negative results.

---

## 7. System-Level Design Requirements

To avoid becoming "an application-layer framework with better branding," AION must hold itself to kernel-grade rigor across five dimensions:

1. **Kernel-like architecture, not a runtime container.** The prevailing failure mode in "Agent OS" projects is treating the OS as a thin runtime wrapper around a single host process. AION's memory manager, scheduler, and consistency checker must be system services, not optional middleware the agent can bypass.

2. **Privilege separation for tool access.** Tool governance should be an OS primitive — a kernel-resident gateway interposing on every tool call in a privileged domain the agent cannot directly access — not an application-level policy the agent's own code enforces (and can therefore circumvent).

3. **Memory as a paged, tiered resource.** The World Model must be managed the way an OS manages RAM: with explicit residency policies, durability guarantees, and paging behavior — not "best-effort" storage that silently loses state on compaction or reset.

4. **Consistency as a permanent system service.** The Consistency Checker must run on every action, unconditionally — not as an optional module a downstream integrator can disable to save latency.

5. **Cost as a first-order scheduling metric**, on par with correctness — not a logged-but-ignored side channel. CostBench's finding that even frontier models see ~40% performance degradation under cost-aware conditions is a strong signal that this is an unsolved, and non-trivial, constraint.

---

## 8. 24-Month Roadmap

| Phase | Months | Objective | Key deliverables |
|---|---|---|---|
| **1 — Foundations** | 0–6 | Establish the World Model and cost-aware scheduler on top of existing LIFT/NEURAX code | `aion-lift` World Model spec; `aion-core` agent loop; prototype handling a 4-hour task |
| **2 — Persistence & Coherence** | 6–12 | Make state durable and verified | `aion-memory` L0/L1/L2 tiering via LMCache; Consistency Checker in production; resume-after-crash on 24-hour tasks |
| **3 — Scale-out** | 12–18 | Move from single-agent to fleet-scale | `aion-helm` Kubernetes orchestrator; multi-agent support; benchmarks on 24h+ workloads via `aion-benchmarks` |
| **4 — Industrialization** | 18–24 | Production-grade public surface | Stable public API; vLLM/SGLang integrations; complete documentation; first enterprise pilot adoptions |

**Immediate next steps (first 4 weeks), reusing existing code:**

| Week | Action | Output |
|---|---|---|
| 1 | Wire `lift-core` into a `WorldModel` struct in `aion-core`; test serialization round-trip | Working, persistent World Model |
| 2 | Wire `neurax-core` into a `Scheduler`; build the adapter that turns an "action" into a NEURAX-costable pseudo-model | Cost-ranked action selection |
| 3 | Implement the Consistency Checker using `lift-opt`'s graph-query capability against World Model history | Contradiction detection + rejection |
| 4 | Assemble the full agent loop (plan → check → execute → update → persist) and expose an HTTP API (Actix-web) | End-to-end prototype testable on a real task (e.g., contract analysis) |

---

## 9. Validation Plan

### 9.1 Benchmark strategy

- **Baseline comparison:** AION vs. LangGraph and AutoGen on identical long-horizon tasks (contract analysis, multi-day literature review, multi-turn customer support), measuring:
  - Task completion rate beyond the 2-hour mark
  - Total compute cost per completed task
  - Number of self-contradictory actions (measured via the Consistency Checker's own logs, cross-validated manually)
  - Recovery time and state fidelity after a forced interruption
- **Existing benchmarks to adopt:** CostBench (cost-aware planning), OSWorld 2.0 (long-horizon computer-use workflows), a long-horizon-coherence benchmark in the spirit of LHC.

### 9.2 Real-world pilot use cases

| Use case | Sector | Success metric |
|---|---|---|
| Contract / due-diligence analysis | Financial services, legal | Time-to-completion, cost per document, error rate vs. human baseline |
| Literature review automation | Pharma R&D | Coverage completeness, time-to-synthesis |
| Multi-turn complex support resolution | Enterprise customer support | Resolution time, escalation rate, cost per ticket |

### 9.3 What "success" looks like at each stage

- **Prototype (Month 6):** a single agent completes a 4-hour task with measurable cost savings vs. an uncontrolled baseline.
- **Phase 2 (Month 12):** an agent survives a forced pod restart mid-task and resumes without state loss.
- **Phase 3 (Month 18):** a fleet of agents on Kubernetes completes 24h+ workloads with published, reproducible benchmark numbers against LangGraph/AutoGen.
- **Phase 4 (Month 24):** at least one external, non-affiliated team has adopted AION for a production or research workload.

---

## 10. Risks & Pitfalls to Avoid

| Pitfall | Why it happens | Mitigation |
|---|---|---|
| Becoming an application-layer wrapper | Easiest path is a library on top of an existing framework | Enforce kernel-like separation: memory, scheduling, and consistency as system services, not optional imports |
| Ignoring auditability | Traceability is often bolted on late | Every decision versioned and queryable from day one (already inherent to the World Model design) |
| Treating cost as a metric, not a constraint | Cost dashboards without enforcement don't change agent behavior | NEURAX must gate action selection, not just report after the fact |
| Under-investing in security / tool governance | Security is often deprioritized under deadline pressure | Tool governance as a kernel-resident gate, not an agent-level convention |
| Treating memory as best-effort | Simplicity pressure favors ad hoc caching | Explicit paging/residency policy in `aion-memory`, tested under compaction and reset scenarios |
| Building in a silo (agent-centric, not system-centric) | Natural default when starting from a single-agent prototype | Design the World Model as shareable across agents from the outset, even if multi-agent support ships later |
| Overclaiming results | Temptation to market before benchmarks are reproducible | Publish benchmark methodology alongside results; report negative/mixed findings transparently |

---

## 11. Go-to-Market & Community Strategy

### 11.1 Pre-launch readiness

- A README that communicates, in under 30 seconds: the problem solved, why AION differs from a framework, how to try it, and current project maturity.
- A working "quick start" — a real agent persisting state across a multi-hour simulated task, runnable in under 5 minutes.
- A minimal, working demo (e.g., a hosted Space) that lets a visitor observe the World Model, cost prediction, and consistency check in action.

### 11.2 Distribution channels, in priority order

1. **Show HN** — factual, humble, technical title; a working demo is a prerequisite; avoid any AI-generated tone in the post itself.
2. **Product Hunt** — timed alongside the Show HN launch.
3. **Technical social (LinkedIn/X)** — a short technical thread explaining problem → architecture → benchmark, engaging relevant infra/ML accounts.
4. **Reddit** — r/MachineLearning, r/LocalLLaMA, r/rust, r/kubernetes, each respecting community norms and disclosing authorship transparently.

### 11.3 Research & community channels

- A technical report (10–15 pages) on arXiv, plus a submission to Papers with Code.
- Engagement with adjacent open-source communities (agiresearch/AIOS, SmythOS) and open-source foundations for institutional visibility.
- A public Discord/Slack, monthly office hours, and clearly labeled "good first issue" tickets to lower the contribution barrier.
- Conference targeting: AI Engineer World's Fair, MLcon, Arize:Observe, Databricks Data+AI Summit, QCon AI — as talks, posters, or workshop proposals.

### 11.4 Success indicators

| Indicator | 3-month target | 6-month target |
|---|---|---|
| GitHub stars | 200–500 | 1,000+ |
| Forks | 20–50 | 100+ |
| Discord/Slack members | 50–100 | 200+ |
| External articles/mentions | 3–5 | 10+ |
| First external contribution | — | ✅ |

---

## 12. Contributor Checklist

Before opening a PR or proposing a new module, confirm:

- [ ] Does this change preserve the World Model as the single source of truth for agent state? (No parallel, uncoordinated state stores.)
- [ ] Does this change go through the Consistency Checker before any action executes? (No bypass paths.)
- [ ] Is the cost of the new action type or tool integration registered with NEURAX, with a defined cost model? (No "free" actions that skip cost prediction.)
- [ ] Is state persisted through `aion-memory`'s tiering, not a bespoke cache?
- [ ] Does the change include a benchmark or test demonstrating behavior on a task exceeding 1 hour of simulated execution?
- [ ] Is the change documented as an ADR in `docs/adr/` if it affects architecture?
- [ ] Have you run the existing `aion-benchmarks` suite to confirm no regression vs. the LangGraph/AutoGen baselines?
- [ ] Does the PR description state, plainly, any limitation or known failure mode introduced — not just the benefit?

---

## Appendix A — References

**Memory systems**
- Aeon (2026) — Neuro-Symbolic Cognitive Operating System
- EverMemOS (ACL 2026) — Self-organizing memory OS
- Oracle Agent Memory (2026) — Agent memory as a systems problem
- MemWeaver (2026) — Unified temporally-grounded graph memory
- ClawVM (2026) — Harness-managed virtual memory for agents
- NeuSymMS (2026) — Production memory subsystem using CLIPS-style contradiction resolution

**Cost-aware planning**
- CostBench (2026, ACL Anthology) — Cost-aware multi-turn planning benchmark
- CATS — Cost-Augmented Monte Carlo Tree Search (2026)
- Calibrate-Then-Act / CTA (2026)
- INTENT (2026) — Budget-aware tool use planning
- CATP-LLM (2026) — Cost-aware tool planning with LLMs

**Consistency / coherence**
- Veritas (2026) — Verified coherent behavior trees
- "Verify Before You Commit" (2026)
- LHC benchmark (2026) — Long-horizon coherence evaluation

**World models**
- PAN (2025) — World model for long-horizon simulation
- R-WoM (2026) — Retrieval-augmented world model for computer-use agents
- EvoAgent (2026) — Continual world model agent
- Web Agents with World Models (2025)

**Agent operating systems**
- Agent Operating Systems / AOS framework paper (2026)
- Agent libOS (2026)
- AIOS (agiresearch, Rutgers, 2026)
- TopoClaw (2026) — Human-centric, topology-aware agent OS
- Cognitive OS Agents (2026)
- KAOS, Qualixar OS, rosaOS, PhyAgentOS, openKylin AgentOS, MiraOS, Sovereign-OS, BranchFS (2026 projects, various institutions)

*Note: several of the above are recent (2026) preprints or workshop papers; readers should verify current publication status and peer-review standing directly via arXiv/ACL Anthology before citing in formal academic submissions.*

---

## Appendix B — Glossary & Abbreviations

| Term | Meaning |
|---|---|
| **AOS** | Agent Operating System |
| **IR** | Intermediate Representation |
| **World Model** | AION's persistent, versioned knowledge graph representing everything an agent knows and has done |
| **LIFT** | The IR library repurposed as AION's World Model substrate |
| **NEURAX** | The analytical cost compiler repurposed as AION's cost-aware scheduler |
| **LMCache** | External tiered-caching system used as AION's memory backend |
| **L0/L1/L2** | Memory tiers: GPU VRAM / CPU RAM / Disk |
| **Consistency Checker** | AION's system service verifying each action against World Model history before execution |
| **Long-horizon agent** | An agent designed to operate coherently over hours-to-days-long tasks, as opposed to single-turn or short-session tasks |
| **FLOPs** | Floating-point operations, a standard compute-cost unit |
| **CAGR** | Compound Annual Growth Rate |

---
