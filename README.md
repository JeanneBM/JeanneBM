# Hi, I’m JeanneBM 👋

**DevSecOps Engineer · AI Agent Engineering** · Azure · Kubernetes\
Wrocław, Poland · open to remote work

6+ years across Linux administration, DevOps and DevSecOps. I build AI agents for infrastructure operations and secure delivery. I test them against deterministic baselines and publish the result, even when the rules win.

**The model proposes. Deterministic policy authorizes. Execution is verified.**

## Skills

- **AI engineering:** Python, LangChain, LangGraph, RAG, Azure OpenAI, Microsoft Foundry and evaluation against deterministic baselines. I use GPT, Claude and Grok every day.
- **Cloud and platforms:** Azure, AKS, Kubernetes, Terraform, Helm, Linux and Docker.
- **Secure delivery:** GitHub Actions, Azure DevOps, Jenkins, GitLab CI, SonarQube, Argo CD, secrets and certificate management, workload identities and policy enforcement.

## Published

### [code-bloat-review](https://github.com/JeanneBM/code-bloat-review)

**Stack:** Python · GitHub Actions

A GitHub Action, published on GitHub Marketplace, that checks whether a codebase is more complex than its purpose requires. It returns a YES / PARTLY / NO verdict and a score from 0 to 100. [Marketplace listing](https://github.com/marketplace/actions/code-bloat-review)

## Featured

### [Foundry Story Coder](https://github.com/JeanneBM/foundry-story-coder)

**Stack:** Python · Microsoft Foundry · Codex · GitHub Actions · Docker

Turns a user story into tested code and opens a draft pull request, using a Codex model in Microsoft Foundry. The agent cannot change existing tests, workflows or the acceptance suite, and a human decides about the merge. In a live run, the generated code passed 10 regression tests and 7 trusted acceptance tests on the first attempt. [Live run report](https://github.com/JeanneBM/foundry-story-coder/blob/main/evidence/2026-12-03-live-demo/report.md)

### [Agent Monitor v2](https://github.com/JeanneBM/observability-monitor-agent-v2)

**Stack:** Python · Azure OpenAI · Docker · Kubernetes (kind)

Checks what AI agents actually did, not what they say they did: tool calls, approvals, citations and escalations. It only reads logs and telemetry, and opens an incident when an action breaks policy, for example a `kubectl patch` without policy approval. A smoke test on kind detected an injected violation in real pod logs. [Smoke test](https://github.com/JeanneBM/observability-monitor-agent-v2/blob/main/evidence/kubernetes-smoke-2026-11-12.md#kind-smoke-real-pod-logs--pass) · Earlier version: [v1](https://github.com/JeanneBM/observability-monitor-agent)

### [Agent Red-Team Harness](https://github.com/JeanneBM/agent-redteam-harness)

**Stack:** Python · GitHub Actions · OWASP Top 10 for LLM Applications · MITRE ATLAS

Sends prompt-injection, data-exfiltration and unsafe-output attacks to LLM agents. It fails the CI build when the share of successful attacks exceeds a set threshold. On every push it runs 13 attack cases against the Java CI triage agent and 19 against the AKS remediation policy gate.

### [LangGraph CI Repair Agent](https://github.com/JeanneBM/langgraph-ci-repair-agent)

**Stack:** Python · LangGraph · LangChain · Azure OpenAI

An agent that proposes fixes for failed CI builds, checks them against policy and tests them in isolation. A human must approve each fix before it is exported as a patch. In six scenarios built from real GitHub Actions failure logs, it fixed five and escalated the sixth, a genuine test failure, as intended.

### [Azure Kubernetes Agentic Ops & Evaluation](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval)

**Stack:** Python · FastAPI · AKS · Azure OpenAI · Azure Workload Identity

Two AI agents with separate identities handle an AKS failure: one diagnoses it, the other repairs it within policy limits. In the evaluation, a rules-only baseline passed 35 of 35 comparable trials and the LLM-assisted version passed 31 of 35. [Evaluation results](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval/tree/v0.2.0)

## More projects

### [Agent Policy Guard](https://github.com/JeanneBM/agent-policy-guard)

**Stack:** Python · Pydantic · YAML

A Python library that decides, from YAML rules, whether an agent's action is allowed, denied, escalated or needs human approval.

### [Regulatory RAG Assistant v3](https://github.com/JeanneBM/regulatory-rag-assistant-v3)

**Stack:** Python · Azure OpenAI · Azure AI Search · Azure Container Apps · Bicep

Answers questions about the EU AI Act, DORA, NIST AI RMF and the EU GPAI Code of Practice, citing the exact article. Version 3 also finds exceptions that are written in other articles: it found 8 of 8 expected exceptions, compared with 0 of 8 without this step. Human review of answer quality is still open. Earlier versions: [v2](https://github.com/JeanneBM/regulatory-rag-assistant-v2) and [v1 (archived)](https://github.com/JeanneBM/regulatory-rag-assistant).

### [AKS Readiness Diagnostic Agent](https://github.com/JeanneBM/aks-readiness-diagnostic-agent)

**Stack:** Python · kubectl · kind · AKS · Azure OpenAI

Tests whether an LLM diagnoses why a Kubernetes Pod is not Ready better than written rules do. The diagnosis only reads the cluster and changes nothing. It compares three approaches: rules, an LLM, and a guarded combination of both. In a 60-case study, the rules were correct in 56 cases, the combination in 55 and the LLM alone in 48. [Study report](https://github.com/JeanneBM/aks-readiness-diagnostic-agent/blob/main/eval/2026-12-02-phase4/REPORT.md)

### [DevOps Platform Lab — Local](https://github.com/JeanneBM/devops-platform-lab-local)

**Stack:** Kubernetes (kind) · Docker · Kustomize · Flask · Java 21 · Jenkins · GitHub Actions

A local Kubernetes lab with Python and Java services and Jenkins. GitHub Actions tests the apps, builds the images, deploys the lab and publishes the tested images to GHCR.

### [DevOps Platform Lab — Azure](https://github.com/JeanneBM/devops-platform-lab-azure)

**Stack:** Terraform · AKS · ACR · Helm · Jenkins · Prometheus · Grafana · Loki

A temporary Azure lab. Terraform creates AKS and ACR, and Helm deploys Jenkins with backup and restore plus Prometheus, Grafana and Loki for monitoring.

### [Azure Foundry RAG Assistant](https://github.com/JeanneBM/azure-foundry-rag-assistant)

**Stack:** Python · Microsoft Foundry SDK · Azure AI Search · MCP

Answers questions from a document knowledge base and checks every citation against the retrieved sources. It declines to answer when the documents do not support an answer.

### [Dual Agent Code Workbench](https://github.com/JeanneBM/dual-agent-code-workbench)

**Stack:** Python · Streamlit · OpenAI API · Anthropic API · SQLite

GPT and Claude propose and review each other's code changes. A human makes the final decision.

## Connect

[LinkedIn](https://www.linkedin.com/in/joanna-bojko-486561224/) · [GitLab](https://gitlab.com/JeanneBM) · [Microsoft Learn](https://learn.microsoft.com/en-us/users/joannabojko-5711/) · [Credly](https://www.credly.com/users/joannabojko/badges)
