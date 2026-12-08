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
