Google released Agent Development Kit for Java 2.0 on December 16. The main change is a graph workflow API that lets Java teams combine LLM agents, ordinary Java functions, tools and nested workflows in an explicit execution graph instead of leaving every transition to model-driven delegation.

The release targets Java 17 and later. BaseAgent now extends BaseNode, while a Workflow is also a node. That common model lets a service place deterministic code before, after or between probabilistic agent calls and reuse a complete workflow inside a larger graph.

Typed ports are one of the practical additions. A node can declare inputs and outputs with Java classes, records or Jackson TypeReference values. ADK checks graph structure and port assignability when the workflow is built, so an incompatible edge can fail during startup or testing instead of after an agent has already handled a production request.

This matters for enterprise workflows where policy, money or availability cannot depend on free-form model routing. A support pipeline can normalize an incoming ticket in Java, send it through a classifier node, route urgent incidents to an on-call path and send other cases to specialist agents. The model still makes the classification, but the allowed routes and downstream actions remain visible in code.

ADK 2.0 also adds explicit fan-out and fan-in. Several checks can run concurrently and meet at a JoinNode barrier before the next step. A team could perform fraud, inventory and credit checks in parallel, then pass the collected results to a risk assessment node. Nested workflows and bounded loops let the same graph repeat a review without creating an unbounded autonomous cycle.

Resilience is configured per node with NodeConfig. Developers can set retries and timeouts for flaky model or tool calls. The graph can also pause with FunctionNodes.requestInput, persist its state and resume after a human response. Google positions this for approval checkpoints where execution must stop before a sensitive action.

ClassifierNode provides structured routing backed by LlmClassifier. It supports multi-choice and binary questions, including probability thresholds. This avoids parsing an unrestricted text response merely to select the next branch, but the threshold still needs evaluation against realistic data. A number that works for a demo is not automatically a safe incident or fraud policy.

The release keeps the existing App and Runner execution model, so graph workflows do not require a separate runtime. Google also points to Spring Boot and Spring AI samples, MCP and A2A interoperability, Gemini context caching and a development UI that can visualize workflow topology.

Teams should not treat a visible graph as proof that an agent system is deterministic. Model nodes can still vary, tools can have side effects and retries can repeat calls. Every side-effecting node needs an idempotency strategy, while pause and resume paths need tests for expired approvals, changed business data and duplicate messages.

Fan-out introduces another operational question: what happens when one branch succeeds and another fails. The application should define whether successful branches are read-only, compensatable or safe to repeat. Timeouts and retries belong at the node where failure semantics are understood, not as one blanket policy around the whole graph.

A useful evaluation starts with a workflow that already has a clear state machine. Model each business rule as a Java function node, keep the LLM only where classification or generation is genuinely useful and declare typed records at the boundaries. Then test invalid graph connections, branch failures, retry exhaustion, human rejection and process restart during a paused run.

Observability should follow the graph rather than only the final answer. Record node names, attempts, duration, routing decisions and approval state, while keeping prompts and sensitive tool data out of logs unless policy permits them. The Dev UI is helpful for local inspection, but production traces and metrics still need stable identifiers.

Migration from ADK for Java 1.0 does not require replacing every hierarchical agent. Sequential, parallel, loop and dynamic delegation patterns still fit open-ended tasks. Graph workflows are the stronger choice when a service needs explicit branches, typed handoffs, synchronization and review gates that developers can reason about in code.

Google's announcement includes workflow samples for support classification and order processing, plus links to the Java 2.0 documentation. The engineering value is not that graphs make agents safe by themselves. It is that they give Java teams a concrete place to enforce policies, validate data flow and test failure behavior around model calls.

https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/
