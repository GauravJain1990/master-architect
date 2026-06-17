# MASTER INDEX — Interview Prep Graph

> Token-efficient index. Each session reads ONLY the files pointed to here.
> Format: `topic → [source_file] (section/lines) → related_topics`

---

## HOW TO USE THIS INDEX

When starting a session on topic X:
1. Look up X below
2. Read ONLY the listed source files (ignore everything else)
3. Load the session file at `prep/<section>/sessions/`
4. Track mastery in `prep/progress/tracker.md`

---

## SECTION A: DSA PATTERNS

### A1 — Arrays & Hashing
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Arrays & Hashing" section (problems 1-9)
- **Blind 75:** `FAANG-Coding-Interview-Questions/Blind-75.md` → Array section
- **Related:** A2-Two-Pointers, A3-Sliding-Window, A14-1D-DP
- **Session file:** `prep/dsa/sessions/S01_arrays_hashing.md`

### A2 — Two Pointers
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Two Pointers" section (problems 10-14)
- **Prereq:** A1
- **Related:** A3-Sliding-Window, A6-Linked-List
- **Session file:** `prep/dsa/sessions/S02_two_pointers.md`

### A3 — Sliding Window
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Sliding Window" section (problems 15-20)
- **Prereq:** A1, A2
- **Related:** A1-Arrays, A2-Two-Pointers
- **Session file:** `prep/dsa/sessions/S03_sliding_window.md`

### A4 — Stack
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Stack" section (problems 21-27)
- **Prereq:** A1
- **Related:** A9-Backtracking, A12-Graphs
- **Session file:** `prep/dsa/sessions/S04_stack.md`

### A5 — Binary Search
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Binary Search" section (problems 28-34)
- **Prereq:** A1
- **Related:** A10-Heap, A15-Greedy
- **Session file:** `prep/dsa/sessions/S05_binary_search.md`

### A6 — Linked List
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Linked List" section (problems 35-45)
- **Prereq:** A1, A2
- **Related:** A7-Trees
- **Session file:** `prep/dsa/sessions/S06_linked_list.md`

### A7 — Trees
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Trees" section (problems 46-60)
- **Prereq:** A6, A4
- **Related:** A8-Tries, A12-Graphs, A13-1D-DP
- **Session file:** `prep/dsa/sessions/S07_trees.md`

### A8 — Tries
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Tries" section (problems 61-63)
- **Prereq:** A7
- **Related:** A7-Trees
- **Session file:** `prep/dsa/sessions/S08_tries.md`

### A9 — Heap / Priority Queue
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Heap/Priority Queue" section (problems 64-70)
- **Prereq:** A7
- **Related:** A5-Binary-Search, A12-Graphs
- **Session file:** `prep/dsa/sessions/S09_heap.md`

### A10 — Backtracking
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Backtracking" section (problems 71-79)
- **Prereq:** A7
- **Related:** A12-Graphs, A14-1D-DP
- **Session file:** `prep/dsa/sessions/S10_backtracking.md`

### A11 — Graphs
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Graphs" section (problems 80-92)
- **Prereq:** A7, A9, A4
- **Related:** A12-Advanced-Graphs, A13-1D-DP
- **Session file:** `prep/dsa/sessions/S11_graphs.md`

### A12 — Advanced Graphs
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Advanced Graphs" section (problems 93-98)
- **Prereq:** A11
- **Related:** A11-Graphs
- **Session file:** `prep/dsa/sessions/S12_advanced_graphs.md`

### A13 — 1D Dynamic Programming
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "1-D Dynamic Programming" section (problems 99-110)
- **Prereq:** A7, A10
- **Related:** A14-2D-DP
- **Session file:** `prep/dsa/sessions/S13_dp_1d.md`

### A14 — 2D Dynamic Programming
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "2-D Dynamic Programming" section (problems 111-121)
- **Prereq:** A13
- **Related:** A13-1D-DP, A11-Graphs
- **Session file:** `prep/dsa/sessions/S14_dp_2d.md`

### A15 — Greedy
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Greedy" section (problems 122-129)
- **Prereq:** A5, A13
- **Related:** A16-Intervals
- **Session file:** `prep/dsa/sessions/S15_greedy.md`

### A16 — Intervals
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Intervals" section (problems 130-134)
- **Prereq:** A15
- **Related:** A15-Greedy
- **Session file:** `prep/dsa/sessions/S16_intervals.md`

### A17 — Math & Geometry
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Math & Geometry" section (problems 135-142)
- **Prereq:** A1
- **Session file:** `prep/dsa/sessions/S17_math_geometry.md`

### A18 — Bit Manipulation
- **Primary:** `FAANG-Coding-Interview-Questions/NeetCode-150.md` → "Bit Manipulation" section (problems 143-150)
- **Prereq:** A1
- **Session file:** `prep/dsa/sessions/S18_bit_manipulation.md`

---

## SECTION B: SYSTEM DESIGN

### B1 — SD Framework & Approach
- **Primary:** `system-design-101/data/guides/how-to-ace-system-design-interviews-like-a-boss.md`
- **Primary:** `system-design-101/data/guides/system-design-blueprint-the-ultimate-guide.md`
- **Primary:** `system-design-101/data/guides/a-cheat-sheet-for-system-designs.md`
- **Also:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md`
- **Session file:** `prep/system_design/sessions/SD01_framework.md`

### B2 — Scalability Fundamentals
- **Primary:** `system-design-101/data/guides/8-must-know-scalability-strategies.md`
- **Primary:** `system-design-101/data/guides/a-crash-course-on-architectural-scalability.md`
- **Also:** `system-design-101/data/guides/10-system-design-tradeoffs-you-cannot-ignore.md`
- **Session file:** `prep/system_design/sessions/SD02_scalability.md`

### B3 — Databases & Storage
- **Primary:** `system-design-101/data/guides/how-do-you-decide-which-type-of-database-to-use.md`
- **Primary:** `system-design-101/data/guides/7-must-know-strategies-to-scale-your-database.md`
- **Also:** `system-design-101/data/guides/a-crash-course-in-database-sharding.md`
- **Also:** `system-design-101/data/guides/top-6-database-models.md`
- **Session file:** `prep/system_design/sessions/SD03_databases.md`

### B4 — Caching
- **Primary:** `system-design-101/data/guides/learn-cache.md`
- **Primary:** `system-design-101/data/guides/things-to-consider-when-using-cache.md`
- **Also:** `system-design-101/data/guides/top-8-cache-eviction-strategies.md`
- **Also:** `system-design-101/data/guides/memcached-vs-redis.md`
- **Session file:** `prep/system_design/sessions/SD04_caching.md`

### B5 — Load Balancing & Proxies
- **Primary:** `system-design-101/data/guides/what-is-a-load-balancer.md`
- **Primary:** `system-design-101/data/guides/top-6-load-balancing-algorithms.md`
- **Also:** `system-design-101/data/guides/reverse-proxy-vs-api-gateway-vs-load-balancer.md`
- **Session file:** `prep/system_design/sessions/SD05_load_balancing.md`

### B6 — Message Queues & Kafka
- **Primary:** `system-design-101/data/guides/the-ultimate-kafka-101-you-cannot-miss.md`
- **Primary:** `system-design-101/data/guides/why-is-kafka-fast.md`
- **Also:** `system-design-101/data/guides/top-5-kafka-use-cases.md`
- **Also:** `system-design-101/data/guides/types-of-message-queue.md`
- **Session file:** `prep/system_design/sessions/SD06_messaging.md`

### B7 — CAP Theorem & Distributed Systems
- **Primary:** `system-design-101/data/guides/cap-theorem-one-of-the-most-misunderstood-terms.md`
- **Primary:** `system-design-101/data/guides/consistent-hashing.md`
- **Also:** `system-design-101/data/guides/top-7-most-used-distributed-system-patterns.md`
- **Session file:** `prep/system_design/sessions/SD07_distributed_systems.md`

### B8 — API Design
- **Primary:** `system-design-101/data/guides/8-tips-for-efficient-api-design.md`
- **Primary:** `system-design-101/data/guides/the-evolving-landscape-of-api-protocols-in-2023.md`
- **Also:** `system-design-101/data/guides/rest-api-vs-graphql.md`
- **Also:** `system-design-101/data/guides/how-does-grpc-work.md`
- **Session file:** `prep/system_design/sessions/SD08_api_design.md`

### B9 — Authentication & Security
- **Primary:** `system-design-101/data/guides/explaining-sessions-tokens-jwt-sso-and-oauth-in-one-diagram.md`
- **Primary:** `system-design-101/data/guides/oauth-2-explained-with-siple-terms.md`
- **Also:** `system-design-101/data/guides/jwt-101-key-to-stateless-authentication.md`
- **Session file:** `prep/system_design/sessions/SD09_auth_security.md`

### B10 — CDN & Networking
- **Primary:** `system-design-101/data/guides/a-beginner's-guide-to-cdn-content-delivery-network.md`
- **Primary:** `system-design-101/data/guides/what-is-cdn-content-delivery-network.md`
- **Session file:** `prep/system_design/sessions/SD10_cdn.md`

### B11 — Microservices
- **Primary:** `system-design-101/data/guides/9-best-practices-for-building-microservices.md`
- **Primary:** `system-design-101/data/guides/orchestration-vs-choreography-microservices.md`
- **Also:** `system-design-101/data/guides/what-does-a-typical-microservice-architecture-look-like.md`
- **Session file:** `prep/system_design/sessions/SD11_microservices.md`

### B12 — Design: URL Shortener / Rate Limiter / Unique ID
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → problems 1, 3
- **Also:** `system-design-101/data/guides/explaining-5-unique-id-generators-in-distributed-systems.md`
- **Session file:** `prep/system_design/sessions/SD12_classic_small.md`

### B13 — Design: Twitter / Instagram / Feed
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → problems 2, 10
- **Also:** `system-design-101/data/guides/twitter-architecture-2022-vs-2012.md`
- **Session file:** `prep/system_design/sessions/SD13_social_feed.md`

### B14 — Design: Chat (WhatsApp/Discord)
- **Primary:** `system-design-101/data/guides/how-do-we-design-a-chat-application-like-whatsapp-facebook-messenger-or-discord.md`
- **Also:** `system-design-101/data/guides/what-is-the-journey-of-a-slack-message.md`
- **Also:** `system-design-101/data/guides/how-discord-stores-trillions-of-messages.md`
- **Session file:** `prep/system_design/sessions/SD14_chat.md`

### B15 — Design: Video Streaming (Netflix/YouTube)
- **Primary:** `system-design-101/data/guides/netflixs-overall-architecture.md`
- **Also:** `system-design-101/data/guides/live-streaming-explained.md`
- **Also:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → problem 4
- **Session file:** `prep/system_design/sessions/SD15_video_streaming.md`

### B16 — Design: Payment Systems
- **Primary:** `system-design-101/data/guides/payment-system.md`
- **Primary:** `system-design-101/data/guides/10-principles-for-building-resilient-payment-systems-by-shopify.md`
- **Also:** `system-design-101/data/guides/reconciliation-in-payment.md`
- **Session file:** `prep/system_design/sessions/SD16_payments.md`

### B17 — Design: Distributed KV Store / Search
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → problem 9
- **Also:** `system-design-101/data/guides/how-do-we-learn-elasticsearch.md`
- **Session file:** `prep/system_design/sessions/SD17_kv_search.md`

### B18 — Design: Notification / Ride-sharing
- **Primary:** `system-design-101/data/guides/how-does-a-typical-push-notification-system-work.md`
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → problem 6
- **Session file:** `prep/system_design/sessions/SD18_notification_uber.md`

---

## SECTION C: AGENTIC SYSTEMS

### C1 — Agent Fundamentals
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "What is an AI Agent", "Key Components"
- **Also:** `system-design-101/data/guides/what-is-an-ai-agent.md`
- **Session file:** `prep/agentic/sessions/AG01_fundamentals.md`

### C2 — Memory & Context Systems
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Memory Systems" section
- **Session file:** `prep/agentic/sessions/AG02_memory.md`

### C3 — Agent Architectures (ReAct, CoT, ToT)
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Agent Architectures"
- **Session file:** `prep/agentic/sessions/AG03_architectures.md`

### C4 — Multi-Agent Systems
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Advanced Agent Techniques"
- **Session file:** `prep/agentic/sessions/AG04_multi_agent.md`

### C5 — Tool Use & Function Calling
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Building an AI Agent" section
- **Also:** `FAANG-Coding-Interview-Questions/LLM_PAPERS_CHEATSHEET.md`
- **Session file:** `prep/agentic/sessions/AG05_tool_use.md`

### C6 — Agent Frameworks (LangChain, CrewAI, AutoGen)
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Agent Frameworks Comparison"
- **Session file:** `prep/agentic/sessions/AG06_frameworks.md`

### C7 — Design: Multi-Agent Orchestration System
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → 2025-2026 AI questions
- **Primary:** `FAANG-Coding-Interview-Questions/AGENT_BUILDING_GUIDE.md` → "Deployment Strategies"
- **Session file:** `prep/agentic/sessions/AG07_design_multi_agent.md`

### C8 — Design: LLM Inference System / RAG
- **Primary:** `FAANG-Coding-Interview-Questions/SYSTEM_DESIGN_INTERVIEW.md` → "Low-latency Global ML Inference"
- **Also:** `FAANG-Coding-Interview-Questions/LLM_PAPERS_CHEATSHEET.md`
- **Session file:** `prep/agentic/sessions/AG08_llm_system.md`

---

## DEPENDENCY GRAPH (read before picking next topic)

```
Arrays/Hashing (A1)
  ├── Two Pointers (A2)
  │     └── Sliding Window (A3)
  ├── Stack (A4)
  └── Binary Search (A5)
        └── Heap (A9)

Linked List (A6) → Trees (A7)
  ├── Tries (A8)
  ├── Heap (A9)
  └── Backtracking (A10)
        └── Graphs (A11)
              └── Advanced Graphs (A12)

Trees (A7) + Backtracking (A10) → 1D DP (A13) → 2D DP (A14)
Binary Search (A5) + 1D DP (A13) → Greedy (A15) → Intervals (A16)

SD Framework (B1)
  └── Scalability (B2)
        ├── Databases (B3) → Caching (B4)
        ├── Load Balancing (B5)
        ├── Messaging (B6)
        └── Distributed Systems (B7)
              ├── API Design (B8)
              ├── Auth (B9)
              └── Microservices (B11)
                    └── Design Problems B12-B18

Agent Fundamentals (C1)
  ├── Memory (C2)
  ├── Architectures (C3) → Multi-Agent (C4)
  ├── Tool Use (C5)
  └── Frameworks (C6)
        └── Design Problems C7-C8
```
