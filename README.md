# Internal Engineering Support Assistant — Advanced Architecture & Fallbacks

## Use Case (Extended from Day 8)
An internal engineering assistant that answers policy and runbook questions using company documentation (**RAG**) and executes read-only ticket lookups via standardized tool interfaces (**MCP**), hardened with explicit failure-mode fallbacks, horizontal scaling controls, and live **Eval**-driven rollback gates.

## Advanced Architecture Diagram (With Failure Modes, Scaling & Eval Gates)

```mermaid
flowchart LR
    subgraph Your_System_Boundary ["Your System Boundary (Internal Control)"]
        UI[1. Web Chat UI] -->|"User Query (HTTPS)"| ORCH[2. Orchestrator / Agent Router]

        %% Scaling Consideration: Connection Pooling + Semantic Cache
        ORCH -->|"1st Check: Cache Lookup\n(Mitigates LLM & VDB Bottleneck)"| CACHE[(3. Redis Semantic Cache\n& Rate Limiter)]
        CACHE -->|"Cache Hit (Low Latency)"| ORCH

        %% RAG Flow + Failure Point 1
        ORCH -->|"Cache Miss: Vector Search"| VDB[(4. Vector Database - RAG)]
        VDB -->|"Top-K Runbook Chunks"| ORCH
        VDB -.->|"Failure 1: VDB Timeout / Empty\nFallback: Keyword BM25 search\nor escalate to human support"| FB1[Fallback: Lexical Search / Escalate]

        %% MCP Flow + Failure Point 2
        ORCH -->|"Tool Call (MCP Client)"| MCP[5. MCP Server - Ticket Tools]
        MCP -->|"Structured Ticket Output"| ORCH
        MCP -.->|"Failure 2: MCP / API 5xx Error\nFallback: Circuit breaker trips;\nreturn cached status + retry link"| FB2[Fallback: Circuit Breaker & Cached View]

        %% Response & Eval Gate
        ORCH -->|"Grounded Response"| UI
        ORCH -.->|"Async Trace Log\n(Query, Context, Latency, Score)"| EVAL[(6. Eval Collector & Live Monitor)]
        EVAL -->|"Eval Trigger: Faithfulness < 0.85\nor Hallucination Spike -> Alert + Kill-Switch"| ROLLBACK[7. Auto-Rollback & Alerting\nRoutes to Safe Single-Shot Baseline]
    end

    subgraph Third_Party_Boundary ["Third-Party / External Services"]
        ORCH -->|"Prompt + Context"| LLM[8. Primary External LLM API]
        LLM -->|"Completion / Tool Choice"| ORCH
        LLM -.->|"Failure 3: LLM Rate Limit / Outage\nFallback: Route to secondary model\nor return top runbook links directly"| FB3[Fallback: Secondary Model / Direct Docs]

        MCP -->|"Authenticated Read"| JIRA[9. External Issue Tracker API]
        JIRA -->|"Ticket JSON"| MCP
    end
```

## Architecture Additions Breakdown
* **3+ Identified Failure Points with Explicit Fallbacks:**
  1. **Vector Database Timeout / Empty Retrieval:** Falls back to lexical BM25 keyword search; if still empty, refuses to guess and escalates to the on-call human support channel.
  2. **MCP Server / External Issue Tracker 5xx Error:** Trips a circuit breaker after 2 failed retries and serves the last cached ticket snapshot with a direct link to the tracker.
  3. **Primary LLM API Rate Limit (429) or Outage:** Automatically fails over to a secondary backup model endpoint; if both fail, returns the raw top-3 retrieved runbook excerpts directly to the user.
* **Scaling Consideration:** The **External LLM API** (followed by Vector DB embedding/query concurrency) bottlenecks first under peak incident traffic due to token-per-minute (TPM) rate limits and multi-second inference latency. Introducing a **Redis Semantic Cache** in front of the Orchestrator absorbs repeated incident queries, cutting redundant LLM calls and latency spikes.
* **Eval Integration (Alert & Rollback):** The **Eval Collector** asynchronously scores sampled production traces for groundedness/faithfulness and tracks P95 latency. If rolling faithfulness drops below **0.85** or tool-call error rate exceeds **5%** over a 10-minute window, it fires a PagerDuty alert and flips a feature flag to **auto-rollback** the multi-step agent to a constrained single-shot retrieval baseline.

## Most Critical Failure Point & Mitigation
The most critical failure point is **Primary LLM API degradation or hallucination under silent retrieval failure**, because an ungrounded or unavailable answer during a live production incident can mislead engineers into taking destructive recovery actions. To mitigate this, the system enforces a strict **graceful-degradation chain**: if the primary LLM times out or fails faithfulness checks, traffic automatically fails over to a secondary model or degrades into deterministic search-only mode (returning verified runbook links without generation), while the live Eval monitor triggers an immediate kill-switch rollback to the safe baseline whenever faithfulness falls below 0.85.
