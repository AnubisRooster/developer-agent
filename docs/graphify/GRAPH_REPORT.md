# Graph Report - developer-agent  (2026-12-28)

## Corpus Check
- 54 files · ~55,364 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: .example 1, (none) 1, .jsonl 1)

## Summary
- 480 nodes · 892 edges · 36 communities (14 shown, 22 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 80 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- AgentEvent
- get_secrets()
- integrations
- WorkflowEngine
- test_webhooks.py
- models.py
- graphify_pipeline.py
- orchestrator.py
- ToolRegistry
- SlackIntegration
- .add_message()
- confluence.py
- GmailIntegration
- main.py
- GitHubIntegration
- _build_orchestrator()
- LLMClient
- build_failed.yaml
- jira_created.yaml
- pr_opened.yaml
- ActionPlan
- cli()
- JenkinsIntegration
- RedactingFilter
- .register_tool()
- TestToolCallPattern

## God Nodes (most connected - your core abstractions)
1. `get_secrets()` - 32 edges
2. `AgentEvent` - 23 edges
3. `_build_orchestrator()` - 22 edges
4. `EventBus` - 16 edges
5. `WorkflowEngine` - 15 edges
6. `Orchestrator` - 13 edges
7. `GmailIntegration` - 13 edges
8. `ConversationMemory` - 12 edges
9. `GitHubIntegration` - 12 edges
10. `EventSource` - 11 edges

## Surprising Connections (you probably didn't know these)
- `TestConversationMemory` --uses--> `ConversationMemory`  [INFERRED]
  tests/test_agent.py → agent/memory.py
- `_agent_summarize()` --uses--> `LLMClient`  [INFERRED]
  main.py → agent/orchestrator.py
- `Orchestrator` --uses--> `ToolOutput`  [INFERRED]
  agent/orchestrator.py → database/models.py
- `_build_orchestrator()` --uses--> `Orchestrator`  [INFERRED]
  main.py → agent/orchestrator.py
- `TestOrchestrator` --uses--> `Orchestrator`  [INFERRED]
  tests/test_agent.py → agent/orchestrator.py

## Import Cycles
- None detected.

## Communities (36 total, 22 thin omitted)

### Community 0 - "AgentEvent"
Cohesion: 0.07
Nodes (12): EventBus, AgentEvent, EventSource, verify_webhook_signature(), TestAgentEvent, TestEventBus, TestVerifyWebhookSignature, github_webhook() (+4 more)

### Community 1 - "get_secrets()"
Cohesion: 0.06
Nodes (5): AppSecrets, get_secrets(), redact(), TestAppSecrets, TestRedact

### Community 2 - "integrations"
Cohesion: 0.06
Nodes (32): agent, log_file, log_level, name, version, enabled, database, url (+24 more)

### Community 3 - "WorkflowEngine"
Cohesion: 0.11
Nodes (9): TestLoadWorkflow, TestWorkflowAction, TestWorkflowEngine, _is_coroutine(), WorkflowEngine, load_all_workflows(), load_workflow(), WorkflowAction (+1 more)

### Community 4 - "test_webhooks.py"
Cohesion: 0.08
Nodes (8): _chat_loop(), _print_banner(), start_chat(), TestCLIChat, client(), TestGitHubWebhook, TestHealthEndpoint, TestSlackWebhook

### Community 5 - "models.py"
Cohesion: 0.14
Nodes (12): Base, CachedSummary, Event, get_engine(), get_session(), ToolOutput, WorkflowRun, db_session() (+4 more)

### Community 7 - "orchestrator.py"
Cohesion: 0.20
Nodes (3): ConversationMemory, Orchestrator, Planner

### Community 13 - "main.py"
Cohesion: 0.26
Nodes (4): chat(), run(), _setup_workflow_engine(), webhook_server()

### Community 15 - "_build_orchestrator()"
Cohesion: 0.24
Nodes (3): JiraIntegration, _agent_summarize(), _build_orchestrator()

### Community 17 - "build_failed.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 18 - "jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 19 - "pr_opened.yaml"
Cohesion: 0.18
Nodes (10): actions, args, description, on_failure, tool, channel, description, enabled (+2 more)

### Community 20 - "ActionPlan"
Cohesion: 0.29
Nodes (3): ActionPlan, PlanStep, TestPlanModels

### Community 24 - "RedactingFilter"
Cohesion: 0.38
Nodes (3): _setup_logging(), RedactingFilter, TestRedactingFilter

## Knowledge Gaps
- **22 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `get_secrets()` connect `get_secrets()` to `AgentEvent`, `test_webhooks.py`, `models.py`, `graphify_pipeline.py`, `orchestrator.py`, `SlackIntegration`, `confluence.py`, `GmailIntegration`, `main.py`, `GitHubIntegration`, `_build_orchestrator()`, `LLMClient`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `AgentEvent` (e.g. with `EventBus` and `TestAgentEvent`) actually correct?**
  _`AgentEvent` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Should `AgentEvent` be split into smaller, more focused modules?**
  _Cohesion score 0.07138535995160314 - nodes in this community are weakly interconnected._
- **Why does `_build_orchestrator()` connect `_build_orchestrator()` to `get_secrets()`, `test_webhooks.py`, `orchestrator.py`, `SlackIntegration`, `confluence.py`, `GmailIntegration`, `main.py`, `GitHubIntegration`, `cli()`, `.__init__()`, `JenkinsIntegration`, `.register_tool()`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `_build_orchestrator()` (e.g. with `Orchestrator` and `.register_tool()`) actually correct?**
  _`_build_orchestrator()` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `get_secrets()` be split into smaller, more focused modules?**
  _Cohesion score 0.06280193236714976 - nodes in this community are weakly interconnected._
- **Why does `WorkflowEngine` connect `WorkflowEngine` to `AgentEvent`, `models.py`, `main.py`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._