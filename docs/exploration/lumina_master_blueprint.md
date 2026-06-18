# Lumina OS Master Blueprint

This document contains an exhaustive, unified technical blueprint for **Lumina OS**, an autonomous "human-on-the-loop" OS orchestrator. This architecture synthesizes principles and logic extracted from donor repositories into a cohesive system design.

---

## 1. The Upfront Conversation & Planning Interface (Lumina Gatekeeper)

**Objective**: Intercept initial user queries, retrieve contextual background, build an execution plan, and explicitly secure human approval before taking autonomous action.

* **Donor Mapping**:
  * `honcho` (Honcho CLI context): Initial user intent gathering.
  * `Hermes-Agent`: Planning abstractions and CLI prompts (`/tmp/hermes-agent/hermes_cli/`, `/tmp/hermes-agent/agent/conversation_compression.py`).
* **Mechanism**:
    1. **Intent Parsing**: An upfront conversational loop parses the user query (e.g., "What are we researching? What is the strategy?").
    2. **Context Assembly**: Lumina queries the Dialectic memory (Honcho) to fetch stable user preferences, project constraints, and previous session contexts.
    3. **Plan Generation**: An LLM generates a high-level Task Directed Acyclic Graph (DAG) using the gathered context.
    4. **Human Gate**: The system halts and presents the DAG to the user via a terminal/UI prompt. Execution is strictly blocked until a single user approval signature is received.

## 2. The Hybrid DAG Execution Engine

**Objective**: Execute the generated macro-plan dynamically, evaluating the real-world outcome of each task before unlocking dependent steps.

* **Donor Mapping**:
  * `Hermes-Agent`: DAG state management, task dependency tracking, and context boundaries (`/tmp/hermes-agent/agent/context_engine.py`).
  * `dexter-free`: Multi-agent Planning/Action/Validation loops.
* **Mechanism**:
    1. Lumina maintains the state of the approved macro-plan (DAG).
    2. For Task $N$:
        * Execute the task's assigned Action.
        * Pass the output into a specific **Validation Layer** (powered by an LLM or deterministic checker).
    3. Only upon explicit validation success does Lumina mark Task $N$ as complete.
    4. The engine then dynamically unwraps and initiates Task $N+1$. If Task $N$ fails, the engine retries or escalates back to the Human Gatekeeper.

## 3. Dialectic & Reasoning Memory Infrastructure

**Objective**: Provide reasoning-first, persistent memory that understands changing facts, preferences, and contexts over time.

* **Donor Mapping**:
  * `honcho`: Memory backend (`/app/src/deriver/`, `/app/src/dialectic/`, `/app/src/dreamer/`).
  * `Hermes-Agent`: Integration patterns (`/app/docs/v3/guides/integrations/hermes.mdx`).
* **Mechanism**:
    Lumina uses Honcho's multi-pass reasoning infrastructure, going beyond vector search:
  * **Deriver**: Listens to the Lumina execution loop and extracts discrete observations about goals and preferences in the background.
  * **Summary**: Maintains a rolling compressed state of the active terminal session.
  * **Dialectic**: During the upfront Planning Phase, Lumina queries the Dialectic engine. Instead of returning raw vectors, Dialectic *synthesizes* an answer based on derived observations.
  * **Dream Layer**: Background tasks reconcile conflicting facts and consolidate long-term knowledge.

## 4. Financial Deep Research Skills

**Objective**: Enable autonomous querying, analysis, and verification of quantitative market data.

* **Donor Mapping**:
  * `dexter-free`: Action/Validation mechanics for financial tools (`dexter/tools.py` equivalent logic).
* **Mechanism**:
    1. **Decomposition**: Lumina breaks complex financial queries down into sub-queries.
    2. **Execution**: Calls external tools (e.g., Yahoo Finance or structured datastores).
    3. **Data Sufficiency Validation**: An LLM validation node explicitly checks if the returned data payload sufficiently answers the specific sub-query before returning it to the main context. If insufficient, it iteratively adjusts parameters and re-queries.

## 5. Environment & System Tools

**Objective**: Provide decoupled, pure environment-interaction primitives for the OS orchestrator.

* **Donor Mapping**:
  * `OpenJarvis`, `OpenBrainAI` (Concepts): Clean tool abstraction.
* **Mechanism**:
    Lumina strips away heavy UI wrappers to provide raw, modular Python primitives:
  * **Shell Execution**: Stateful bash session tools with timeout and output parsing.
  * **File I/O**: File reading, targeted diff-merging, and regex replacement.
  * **Code Parsing**: Abstract Syntax Tree (AST) tools for navigating and modifying codebases.

---

## Unified Data Flow Map

```mermaid
graph TD
    A[User Command] --> B[Lumina Gatekeeper]
    B -->|Query| C[Honcho Dialectic]
    C -->|User Profile & Context| B
    B --> D[Planning Phase]
    D --> E[LLM Generates Task DAG]
    E --> F{Gatekeeper Block: User Approval?}
    F -->|No| B
    F -->|Yes| G[Hybrid Execution Loop]

    subgraph "Hybrid Execution Loop"
        G --> H[Dequeue Task N]
        H --> I[Tool Call]
        I --> J[Environment Execution: Shell/File/Finance]
        J --> K[Dexter-style Verification]
        K -->|Insufficient Data| I
        K -->|Success| L[Honcho Deriver: Write Observations]
        L --> M[Unlock Task N+1]
        M --> G
    end

    G -->|All Tasks Complete| N[Post-Turn Reflection]
    N --> O[Honcho Dream Layer: Reconcile Memory]
```

1. **User Command** flows to **Lumina Gatekeeper**.
2. Gatekeeper triggers **Honcho Memory Injection** (Dialectic).
3. Lumina enters the **Planning Phase**, generating a DAG.
4. Gatekeeper blocks for **User Approval**.
5. Approved DAG enters **Hybrid Execution**.
6. Execution triggers **Tool Calls**.
7. Output is verified via **Dexter Financial/System Verification**.
8. Observations are passed to **Honcho Deriver**.
9. Session conclusion triggers **Honcho Post-Turn Dialectic Dream/Reflection**.

---

## Proposed Directory Structure

The components extracted from the donor repositories will be synthesized into the following clean layout for `lumina-core/`:

```text
lumina-core/
├── core/
│   ├── gatekeeper/      # Conversational intent parsing and human-on-the-loop blocking logic
│   ├── engine/          # Hybrid DAG execution and dynamic dependency tracking
│   └── validation/      # Tool outcome verification and sufficiency checkers
├── memory/              # Integration clients for Honcho (Deriver, Dialectic, Dreamer APIs)
├── tools/               # Pure Python primitives (Decoupled, no UI)
│   ├── os/              # System shell, file I/O, AST parsing
│   └── finance/         # Deep research, quantitative querying APIs
└── prompts/             # System instructions and few-shot examples for DAG generation
```
