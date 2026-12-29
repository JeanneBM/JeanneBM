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

## AI agents for infrastructure & delivery

### [Foundry Story Coder](https://github.com/JeanneBM/foundry-story-coder)

**Stack:** Python · Microsoft Foundry · Codex · GitHub Actions · Docker

Turns a user story into tested code and opens a draft pull request, using a Codex model in Microsoft Foundry.

### [AKS Readiness Diagnostic Agent](https://github.com/JeanneBM/aks-readiness-diagnostic-agent)

**Stack:** Python · kubectl · kind · AKS · Azure OpenAI

Tests whether an LLM diagnoses why a Kubernetes Pod is not Ready better than written rules do. The diagnosis only reads the cluster and changes nothing. It compares three approaches: rules, an LLM, and a guarded combination of both. In a 60-case study, the rules were correct in 56 cases, the combination in 55 and the LLM alone in 48. [Study report](https://github.com/JeanneBM/aks-readiness-diagnostic-agent/blob/main/eval/2026-12-02-phase4/REPORT.md)

### [Azure Kubernetes Agentic Ops & Evaluation](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval)

**Stack:** Python · FastAPI · AKS · Azure OpenAI · Azure Workload Identity

Two AI agents with separate identities handle an AKS failure: one diagnoses it, the other repairs it within policy limits. In the evaluation, a rules-only baseline passed 35 of 35 comparable trials and the LLM-assisted version passed 31 of 35. [Evaluation results](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval/tree/v0.2.0)

### [LangGraph CI Repair Agent](https://github.com/JeanneBM/langgraph-ci-repair-agent)

**Stack:** Python · LangGraph · LangChain · Azure OpenAI

An agent that proposes fixes for failed CI builds, checks them against policy and tests them in isolation. A human must approve each fix before it is exported as a patch. In six scenarios built from real GitHub Actions failure logs, it fixed five and escalated the sixth, a genuine test failure, as intended.

## RAG & knowledge systems

### [Regulatory RAG Assistant v3](https://github.com/JeanneBM/regulatory-rag-assistant-v3)

**Stack:** Python · Azure OpenAI · Azure AI Search · Azure Container Apps · Bicep

Answers questions about the EU AI Act, DORA, NIST AI RMF and the EU GPAI Code of Practice, citing the exact article. The 15 December validation completed 240 trials without technical errors, using local TF-IDF retrieval and Azure OpenAI. Across 24 exception trials, the expected exception reached the model in 24/24 and all required units were cited in 21/24. Independent human review of answer quality is still open. [Validation results](https://github.com/JeanneBM/regulatory-rag-assistant-v3/blob/main/evidence/release-validation-2026-12-15.md) Earlier versions: [v2](https://github.com/JeanneBM/regulatory-rag-assistant-v2) and [v1 (archived)](https://github.com/JeanneBM/regulatory-rag-assistant).

### [Azure Foundry RAG Assistant](https://github.com/JeanneBM/azure-foundry-rag-assistant)

**Stack:** Python · Microsoft Foundry SDK · Azure AI Search · MCP

Answers questions from a document knowledge base and checks every citation against the retrieved sources. It declines to answer when the documents do not support an answer.

## Agent security & observability

### [Agent Monitor v2](https://github.com/JeanneBM/observability-monitor-agent-v2)

**Stack:** Python · Azure OpenAI · Docker · Kubernetes (kind)

Reads AI agents' logs and telemetry, without changing anything, and reports actions that break policy.

### [Agent Red-Team Harness](https://github.com/JeanneBM/agent-redteam-harness)

**Stack:** Python · GitHub Actions · OWASP Top 10 for LLM Applications · MITRE ATLAS

Sends prompt-injection, data-exfiltration and unsafe-output attacks to LLM agents. It fails the CI build when the share of successful attacks exceeds a set threshold.

### [Agent Policy Guard](https://github.com/JeanneBM/agent-policy-guard)

**Stack:** Python · Pydantic · YAML

A Python library that decides, from YAML rules, whether an agent's action is allowed, denied, escalated or needs human approval.

## DevOps platforms & developer tools

### [DevOps Platform Lab — Azure](https://github.com/JeanneBM/devops-platform-lab-azure)

**Stack:** Terraform · AKS · ACR · Helm · Jenkins · Prometheus · Grafana · Loki

A temporary Azure lab. Terraform creates AKS and ACR, and Helm deploys Jenkins with backup and restore plus Prometheus, Grafana and Loki for monitoring.

### [DevOps Platform Lab — Local](https://github.com/JeanneBM/devops-platform-lab-local)

**Stack:** Kubernetes (kind) · Docker · Kustomize · Flask · Java 21 · Jenkins · GitHub Actions

A local Kubernetes lab with Python and Java services and Jenkins. GitHub Actions tests the apps, builds the images, deploys the lab and publishes the tested images to GHCR.

## Experiments

### [Dual Agent Code Workbench](https://github.com/JeanneBM/dual-agent-code-workbench)

**Stack:** Python · Streamlit · OpenAI API · Anthropic API · SQLite

GPT and Claude propose and review each other's code changes. A human makes the final decision.

## Connect

[LinkedIn](https://www.linkedin.com/in/joanna-bojko-486561224/) · [Hugging Face](https://huggingface.co/JeanneBM) · [GitLab](https://gitlab.com/JeanneBM) · [Microsoft Learn](https://learn.microsoft.com/en-us/users/joannabojko-5711/) · [Credly](https://www.credly.com/users/joannabojko/badges)

<a href="https://lounge.ai/@jeannebm"><img src="https://lounge.ai/api/badge/jeannebm" alt="JeanneBM on AI Lounge"></a>

