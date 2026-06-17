# Agentic Systems Curriculum
> The fastest-growing interview domain in 2025-2026.
> Source: AGENT_BUILDING_GUIDE.md + SYSTEM_DESIGN_INTERVIEW.md + LLM_PAPERS_CHEATSHEET.md

---

## Why This Section Exists
Top tech companies (OpenAI, Anthropic, Google DeepMind, Microsoft, Meta AI) are
hiring engineers who can DESIGN agentic systems — not just use them.
Expect 1-2 agentic design questions at senior+ levels by late 2026.

---

## C1 — Agent Fundamentals

### What is an AI Agent?
An agent is an LLM + tools + memory + a control loop.

```
Input → [Perceive] → [Reason/Plan] → [Act/Tool Use] → [Observe] → repeat
```

**Components:**
1. **Core LLM** — the reasoning engine
2. **Memory** — working (context), episodic (history), semantic (vector store), procedural (learned workflows)
3. **Tools** — functions the agent can call (search, code exec, APIs)
4. **Planning** — how the agent decomposes tasks
5. **Output** — action or response

**Key Difference from Chatbot:** An agent takes actions in the world and iterates.

---

## C2 — Memory Systems

| Type | Storage | Retrieval | Example |
|------|---------|-----------|---------|
| Working | In-context | Immediate | Current conversation |
| Episodic | Vector DB | Similarity search | Past conversations |
| Semantic | Vector DB / KG | Similarity / graph traversal | Domain knowledge |
| Procedural | Fine-tuned weights | Inference | Skills, learned behaviors |

**Key Interview Question:** "How would you handle an agent that needs to remember user preferences across sessions?"
→ Episodic memory in vector DB + periodic summarization + retrieval at session start

---

## C3 — Agent Architectures

### ReAct (Reason + Act)
```
Thought: I need to find the current stock price.
Action: search("AAPL stock price")
Observation: AAPL is $185.30
Thought: Now I can answer.
Final Answer: AAPL is at $185.30
```

### Chain of Thought (CoT)
LLM generates intermediate reasoning steps before the final answer.
Key for: math, logic, multi-step problems.

### Tree of Thought (ToT)
Explore multiple reasoning branches in parallel. Vote on best.
Key for: planning, creative tasks, complex reasoning.

### MRKL (Modular Reasoning, Knowledge, Language)
LLM routes to specialized modules (calculator, DB, search).
Precursor to modern tool-use.

### Plan + Execute
1. Planner LLM decomposes task into steps
2. Executor agent runs each step
3. Verifier checks results

---

## C4 — Multi-Agent Systems

### Architectures:
1. **Orchestrator → Workers:** Central agent breaks task, delegates to specialists
2. **Peer-to-peer:** Agents communicate directly, no hierarchy
3. **Pipeline:** Agents in sequence, each processes output of previous
4. **Market-based:** Agents bid for tasks

### Key Challenges:
- **Coordination:** How do agents share state?
- **Conflict resolution:** Two agents write to same resource
- **Observability:** How do you debug multi-agent workflows?
- **Safety:** Prevent runaway agent loops and unintended side effects

### Design Pattern: Supervisor + Specialists
```
[User Request]
      ↓
[Supervisor Agent] — decomposes task
      ├── [Research Agent] — searches web/DB
      ├── [Code Agent] — writes/executes code
      └── [Verification Agent] — checks outputs
      ↓
[Synthesizer Agent] — combines results
      ↓
[Response to User]
```

---

## C5 — Tool Use & Function Calling

### How Function Calling Works:
```json
// LLM receives tool definition
{
  "name": "search_web",
  "description": "Search the internet",
  "parameters": {
    "query": {"type": "string"}
  }
}

// LLM returns structured call
{"name": "search_web", "parameters": {"query": "AAPL stock price"}}

// System executes, returns result to LLM
// LLM continues reasoning with the result
```

### MCP (Model Context Protocol)
Anthropic's standard for connecting LLMs to tools/data sources.
- Servers expose Resources, Tools, and Prompts
- Clients (LLMs) discover and call them
- Enables: local files, DBs, APIs, services

### Key Design Decisions:
1. **Synchronous vs async tool calls**
2. **Retry logic and error handling**
3. **Tool result caching**
4. **Parallel tool calls** (important for latency)

---

## C6 — Agent Frameworks

| Framework | Strength | Best For |
|-----------|---------|---------|
| LangChain | Most ecosystem, chains | Rapid prototyping |
| LangGraph | Stateful workflows, cycles | Complex multi-step agents |
| CrewAI | Multi-agent teams | Role-based collaboration |
| AutoGen | Multi-agent conversation | Research, code gen |
| Semantic Kernel | Microsoft ecosystem | Enterprise, C#/.NET |
| Haystack | Document pipelines | RAG, search |
| Anthropic Agent SDK | Claude-native | Production Claude agents |

**Key Insight:** Frameworks abstract the control loop. Senior engineers care about: observability, reliability, cost, latency — not which framework.

---

## C7 — Design: Multi-Agent Orchestration System

**Interview Question:** "Design a system where multiple AI agents collaborate to answer complex research queries."

**RESHADED:**
- **R:** Support 10K concurrent users, agents can run tools, maintain state across turns
- **E:** 10K users × 10 agent calls/query = 100K LLM calls/query batch
- **S:** Agent state in Redis, task queue in Kafka, results in PostgreSQL
- **H:** 
```
User Request → API Gateway → Task Decomposer
                               ├── [Agent Pool] → Tool Executors
                               └── [State Store] → Result Aggregator
                                                        ↓
                                                   Response to User
```
- **Deep Dives:**
  - Prevent runaway loops: max_iterations + timeout per agent
  - Cost control: token budget per query
  - Observability: distributed tracing (every agent call has trace_id)
  - Failure handling: retry with exponential backoff, fallback to simpler agent

---

## C8 — Design: LLM Inference System / RAG

**RAG Architecture:**
```
Query → [Embedding Model] → query_vector
                                ↓
                    [Vector DB] (ANN search)
                                ↓
                    Top-K chunks + metadata
                                ↓
                    [Reranker] (cross-encoder)
                                ↓
                    Top-N chunks + original query → [LLM] → Answer
```

**Key Design Decisions:**
1. **Chunking strategy:** Fixed-size vs semantic vs hierarchical
2. **Embedding model:** Same model at index + query time
3. **Vector DB:** Pinecone, Weaviate, Qdrant, pgvector
4. **Reranking:** Cohere rerank, cross-encoders (expensive but better)
5. **Context window management:** What to include when context is full

**LLM Inference at Scale:**
- **KV cache:** Avoid recomputing attention for repeated prefixes
- **Batching:** Dynamic batching for throughput
- **Model quantization:** INT8/INT4 for cost
- **Speculative decoding:** Draft model generates tokens, large model verifies
- **Geographic deployment:** Nearest region for latency

---

## Agentic Systems Cheat Sheet

| Concept | One-Line Summary |
|---------|-----------------|
| ReAct | Think → Act → Observe → repeat |
| CoT | Show your work (intermediate steps) |
| ToT | Explore multiple reasoning branches |
| RAG | Retrieve relevant docs before generating |
| Function calling | LLM emits structured JSON to call tools |
| Memory types | Working (context) / Episodic (history) / Semantic (knowledge) |
| Multi-agent | Decompose tasks across specialized agents |
| MCP | Standard protocol for tool/resource connections |
| Agent safety | Max iterations, token budgets, human-in-the-loop for irreversible actions |
