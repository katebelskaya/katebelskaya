# Katsiaryna Belskaya

Lead AI/ML Engineer. I take agentic AI to production for enterprise teams in lending, pharma, banking and healthcare.

I work forward deployed, inside each client's own systems. What I care about most starts after the demo: a release gate built on cases that experts verified, agents that propose a change and wait for a reviewer before it reaches a system of record, and traces that show what every call cost.

## Areas

- Agents: LangGraph, Google ADK, LlamaIndex, LangChain, multi-agent systems with a checker step, Model Context Protocol (MCP) servers and gateways, human approval before an agent writes, agentic workflows in SAP, Salesforce and ServiceNow, voice agents
- Evaluation: release gates on expert-verified cases, field-level accuracy and hallucination rates, error bounds counted per document package rather than per field, regression gates in CI, tracing and cost per call with OpenTelemetry and LangSmith
- Retrieval and context: RAG over vector databases, hybrid search, GraphRAG on knowledge graphs, document understanding with LayoutLMv3, context engineering
- Governance and security: per-agent identity, guardrails, prompt-injection red-teaming, coding agents under central policy, audit trails, risk-scaled human review, 21 CFR Part 11 records
- Models: Gemini, Claude and OpenAI; fine-tuning Llama and Mistral with LoRA, DPO, RLHF and GRPO; serving on vLLM
- Machine learning: recommender systems and A/B tests, forecasting, computer vision on edge devices and CUDA GPUs, NLP, statistics
- Platforms: Google Cloud with Gemini Enterprise Agent Platform (formerly Vertex AI), AWS with Bedrock, Azure with Microsoft Foundry, Palantir Foundry and AIP, Databricks, Snowflake, Kubernetes, Docker, Kafka, FastAPI, MLflow, Kubeflow
- Languages: Python, TypeScript, SQL, Go, Java, C++, C#, Rust

## Open source

Tools for engineers who ship agents, built on public specs and open data. Each one runs end to end with a single command, `make demo`, and no API keys.

- [mcp-server-testkit](https://github.com/katebelskaya/mcp-server-testkit): 19 conformance and robustness checks for MCP servers, as a CLI, a pytest plugin and a GitHub Action
- [agent-otel](https://github.com/katebelskaya/agent-otel): OpenTelemetry tracing and per-call cost for six agent SDKs in Python and TypeScript, at 34 microseconds per model call
- [agent-injection-lab](https://github.com/katebelskaya/agent-injection-lab): indirect prompt injection on five agent runtimes; four stacked defenses cut attack success from 100% to 5% on its reference grid
- [live-captions](https://github.com/katebelskaya/live-captions): real-time Polish and English captions on a laptop CPU for Deaf and hard-of-hearing audiences, a second behind speech
- [polish-llm-bench](https://github.com/katebelskaya/polish-llm-bench): a Polish-language LLM benchmark across Vertex AI, Bedrock, Azure OpenAI and vLLM, with cost and latency next to quality

## Contact

My articles on agents in production are at [katebelskaya.com](https://katebelskaya.com/). To talk about a project, email belskajakatsiaryna@gmail.com or message me on [LinkedIn](https://www.linkedin.com/in/katsiaryna-belskaya/).
