# Lumina OS System Integration Blueprint

This document contains a comprehensive architectural audit of the repository, mapping its existing mechanics to propose a modular blueprint integrating advanced autonomous capabilities into the system core.

---

## 1. Current Architecture Trace

The existing codebase, built on `FastAPI` and `SQLAlchemy`, implements a stateful agent memory and orchestration framework.

**Entry Points:**

* `/src/routers/messages.py`, `/src/routers/sessions.py`, `/src/routers/peers.py` handle inbound HTTP requests.
* Data represents the state of `Workspaces`, `Sessions`, `Peers`, and `Messages`.

**Execution Pipelines:**

* **Synchronous Routes:** Basic CRUD operations return standard schema models (e.g., creating a session or sending a message).
* **Background Enqueuing:** The `enqueue_deletion` and related functions in `/src/deriver/enqueue.py` queue asynchronous background tasks via RabbitMQ (or simple queues) to prevent blocking the web server.

**Data Flow (User Request):**

1. **Ingestion**: A user sends a message via `POST /workspaces/{id}/messages`.
2. **Persistence**: Message is written to PostgreSQL via `crud.message`.
3. **Background Telemetry/Derivation**: The `Deriver` (in `/src/deriver/deriver.py`) consumes the queue, pulling the message to extract "Representations" (observations about the user/system).

**Rigid vs. Modular Components:**

* *Rigid*: The database schema (`models.py`) and standard CRUD patterns are highly coupled to SQLAlchemy.
* *Modular*: The LLM interaction layers (`honcho_llm_call`) and the `DialecticAgent` in `/src/dialectic/core.py` decouple the prompt structure from the execution logic, allowing adaptive memory scaling.

## 2. Modular Integration Design

To support advanced autonomous OS capabilities (Lumina OS), we propose integrating new orchestrator modules into the existing directory layout without breaking the FastAPI core.

**Proposed Directory Structure Update:**

```text
/app/src/
├── orchestrator/          # [NEW] The Lumina OS Hybrid Execution Engine
│   ├── gatekeeper/        # Conversation handlers for probing context and plan approval
│   ├── engine/            # The DAG/Hybrid Execution loop (Planning -> Action -> Validation)
│   ├── registry/          # Dynamic registry for decoupled autonomous skills
│   └── plugins/           # Isolated implementations of specific skills
│       ├── system/        # Shell, File I/O, Code parsing skills
│       └── finance/       # External deep data research skills
├── dialectic/             # [EXISTING] Post-Turn Dialectic & Reflection
├── deriver/               # [EXISTING] Background Observation Extraction
├── routers/               # [EXISTING] API Entrypoints
│   └── orchestrator.py    # [NEW] FastApi endpoints to trigger the orchestrator
└── schemas/               # [EXISTING] Data models
```

* **Plugin Architecture**: The `registry/` folder provides a Python decorator `@lumina_skill` that automatically binds isolated tools into the orchestrator prompt schema, separating business logic from tool logic.

## 3. The Core Loop Specification

The execution flow of Lumina OS implements a rigorous Human-on-the-Loop constraint combined with dynamic self-validation.

```mermaid
sequenceDiagram
    participant User
    participant Gatekeeper
    participant DialecticMemory
    participant HybridEngine
    participant SkillRegistry
    participant Deriver

    User->>Gatekeeper: Vague Command ("Research X")
    Gatekeeper->>DialecticMemory: Query Context (Preferences/History)
    DialecticMemory-->>Gatekeeper: Return User Context

    loop Clarification
        Gatekeeper->>User: Probe Context ("What is the specific scope for X?")
        User-->>Gatekeeper: Provide boundaries
    end

    Gatekeeper->>HybridEngine: Generate Macro Plan (DAG)
    HybridEngine-->>Gatekeeper: Present DAG

    Gatekeeper->>User: Request Signature (Approve Plan?)
    User-->>Gatekeeper: Signature (Approved)

    loop Step N Execution
        HybridEngine->>SkillRegistry: Execute Action (e.g., Financial Data Fetch)
        SkillRegistry-->>HybridEngine: Return Raw Trace / Data
        HybridEngine->>HybridEngine: Self-Validation (Check Data Sufficiency/Schema)

        alt Validation Fails
            HybridEngine->>SkillRegistry: Retry with adjusted parameters
        else Validation Succeeds
            HybridEngine->>HybridEngine: Unlock Step N+1
        end
    end

    HybridEngine->>Deriver: Send Session Traces/Errors
    Deriver->>DialecticMemory: Post-Turn Reflection (Commit fixed mistakes/new preferences)
    HybridEngine-->>User: Final Output
```

### Explanation of Loop Dynamics

1. **Clarification Loop**: If the initial user intent is too broad, the Gatekeeper uses LLM reasoning to ask targeted questions, refusing to plan until constraints are established.
2. **Plan Signature**: The LLM outputs a DAG JSON object. The system halts, requiring the User to provide an explicit boolean approval via the CLI or UI.
3. **Self-Validation**: During execution, when a tool (e.g., `fetch_finance_data`) returns, the engine runs a dedicated LLM check: "Does this payload actually satisfy the goal of Step N?" If not, it loops internally before continuing.
4. **Failure Reflection**: If the engine completely fails a step after retries, the error traces are pushed to the Honcho `Deriver`/`Dialectic` engines. Background processing extracts what went wrong and modifies the persistent memory so future Gatekeeper interactions avoid the same failure.
