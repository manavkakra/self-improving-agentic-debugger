# Project Report: Self-Improving Agentic Debugger

## 1. Abstract

The **Self-Improving Agentic Debugger** is a novel execution-driven AI agent designed to autonomously resolve exceptions in Python and C++ applications. Unlike traditional stateless Large Language Model (LLM) code assistants that rely exclusively on static analysis, this system incorporates an evolutionary memory layer and a strict Event-Driven Finite State Machine (FSM). By executing unprivileged code inside isolated Docker sandboxes, interpreting runtime errors, and indexing successful multi-step patches into a Vector RAG Cache (ChromaDB), the debugger significantly improves subsequent runs. Empirical benchmarking demonstrates an 88.89% overall system convergence rate and a 16.5x improvement in token expenditure efficiency on cached recurring exceptions.

## 2. Introduction & Motivation

As LLMs become ubiquitous in software development, their inherent limitation as stateless, single-turn code generators is a persistent bottleneck. Traditional tools suggest code edits but possess no memory of prior runtime failures, and they cannot definitively prove whether their suggestion works without user intervention.

This project introduces an execution-driven agent that addresses three core research questions:
- **Debugging by Execution:** Can an agent converge on correct code purely through isolated trial, runtime error trace evaluation, and iterative patching?
- **Evolutionary Memory:** Does semantic retrieval over past successful debugging trajectories reduce multi-turn reasoning overhead for recurring bugs?
- **Ablation Under Bounds:** Which exception profiles benefit most from a vector memory layer versus raw model inference?

The resulting system operates in a closed agentic loop: it runs code, forms hypotheses about failures, attempts fixes, and repeats the cycle until the exception is resolved.

## 3. System Architecture

The architecture separates the Control Plane from the Compute Plane to guarantee host isolation, prevent side-effects, and enable horizontal scaling.

- **Control Plane (Agent Core):** Orchestrates an Event-Driven Finite State Machine (FSM). It transitions across states deterministically (e.g., `READY` → `OBSERVED` → `EVALUATED`), eliminating the fragility of generic LLM prompt chains and preventing loop deadlocks.
- **Compute Plane (Isolation Sandbox):** Implements a unified factory runner for Python and C++. All code execution occurs inside transient, unprivileged Docker containers (`python:3.11-slim`) with disabled networking and hard memory bounds (128MB).
- **Memory Plane (Evolutionary Memory):** Utilizes a Vector RAG Core via ChromaDB. It indexes successful trajectory patches into a vector space. If a similar error occurs in the future, the system fetches the historical patch to guide the LLM's inference layer.

## 4. Implementation Details

The system integrates multiple subsystems to facilitate a seamless debugging pipeline:

### 4.1 Async Web Gateway
An asynchronous job-polling interface built with **FastAPI** and **Uvicorn**. Multi-tenant payloads are mapped to unique filesystem workspaces and processed via background worker pools, returning immediate `202 Accepted` tracking tokens to prevent blocking under load.

### 4.2 Telemetry & Metrics Tracking
A dedicated tracer layer (`agent/telemetry.py`) profiles execution metrics for every job. It measures the code mutation magnitude (how structurally different the patched code is from the original) and calculates a Token Expenditure Efficiency Score to evaluate resource optimization.

### 4.3 Trajectory Curation & Fine-Tuning Pipeline
Successful debugging sessions are compiled into a ShareGPT JSONL format dataset. A parameter-efficient training (PEFT) harness runs Low-Rank Adaptation (LoRA) fine-tuning on base models (e.g., `Qwen2.5-Coder-1.5B`). Features like `bfloat16`/`fp16` precision and gradient checkpointing make the training viable on consumer hardware.

## 5. Evaluation & Benchmarking

The evaluation suite (`evaluate.py`) schedules parallel evaluation runs against a benchmark test suite of 18 scripts. The system demonstrates strong autonomous debugging capabilities:

- **Overall System Convergence Rate:** 88.89%
- **Average Latency:**
  - Python: 3,705 ms
  - C++ (Compile + Run): 62,187 ms

### 5.1 RAG Cache Impact
Implementing the ChromaDB vector cache yielded substantial optimizations for recurring exceptions:
- **Average Retry Loop Allocation:** Dropped from 1.25 cycles (Misses) to 1.00 cycle (Hits).
- **Token Expenditure Efficiency Score:** Increased from 0.04 to 0.66 (a 16.5x improvement).

## 6. Scope & Limitations

The system is a research-focused MLOps artifact intended to study agentic optimization behavior under strict constraints. Currently, its capabilities are bounded by the following limitations:

- **Multi-File Architectural Defects:** The agent focuses on single-file execution and is not designed to refactor interconnected, multi-file codebases.
- **Complex Distributed Deadlocks:** It cannot resolve concurrency issues or network timeouts resulting from complex distributed architectures, as containers run in isolated, network-disabled states.
- **Semantic Logic Bugs:** It is optimized for structural syntax errors, name crashes, type inconsistencies, and boundary exceptions. Deep algorithmic flaws where the code executes successfully but the semantic output is incorrect are outside the current scope.

## 7. Conclusion

The Self-Improving Agentic Debugger successfully demonstrates that combining sandboxed execution with an evolutionary vector memory significantly enhances the autonomous debugging capabilities of LLMs. By offloading recurring exception reasoning to a retrieval-augmented cache, the system not only improves its reliability but drastically reduces token expenditure. The project validates the transition from stateless code assistants to fully autonomous, state-aware code correction systems.
