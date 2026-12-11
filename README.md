# Hi, I’m JeanneBM 👋

**DevSecOps Engineer · AI Agent Engineering** · Azure · Kubernetes\
Wrocław, Poland · open to remote work

6+ years across Linux administration, DevOps and DevSecOps. I build AI agents for infrastructure operations and secure delivery. I test them against deterministic baselines and publish the result, even when the rules win.

**The model proposes. Deterministic policy authorizes. Execution is verified.**

## Projects

### [code-bloat-review](https://github.com/JeanneBM/code-bloat-review)
`Python` `GitHub Actions`\
GitHub Action, published on Marketplace, that flags code too complex for what it does: YES / PARTLY / NO verdict and a 0–100 score. [Marketplace](https://github.com/marketplace/actions/code-bloat-review)

### [Azure Kubernetes Agentic Ops & Evaluation](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval)
`Python` `FastAPI` `AKS` `Azure OpenAI` `Azure Workload Identity`\
Two agents diagnose and fix an AKS fault under policy. Rules baseline 35/35 vs LLM-assisted 31/35. [Evaluation](https://github.com/JeanneBM/azure-kubernetes-agentic-ops-eval/tree/v0.2.0)

### [Regulatory RAG Assistant v3](https://github.com/JeanneBM/regulatory-rag-assistant-v3)
`Python` `Azure OpenAI` `Azure AI Search` `Azure Container Apps` `Bicep`\
Cited answers over the EU AI Act, DORA, NIST AI RMF and the GPAI Code of Practice. Exception linking found 8/8 expected exceptions vs 0/8 without it. Earlier: [v2](https://github.com/JeanneBM/regulatory-rag-assistant-v2), [v1](https://github.com/JeanneBM/regulatory-rag-assistant)

### [LangGraph CI Repair Agent](https://github.com/JeanneBM/langgraph-ci-repair-agent)
`Python` `LangGraph` `LangChain` `Azure OpenAI`\
Proposes CI fixes, checks them against policy and tests them in isolation. A patch is exported only after human approval. Repaired 5 real CI failures and escalated the 6th, as expected.

### [AKS Readiness Diagnostic Agent](https://github.com/JeanneBM/aks-readiness-diagnostic-agent)
`Python` `kubectl` `kind` `AKS` `Azure OpenAI`\
Read-only AKS diagnosis: rules 56/60, guarded cascade 55/60, raw LLM 48/60. Bounded remediation passed a live AKS run. [Study](https://github.com/JeanneBM/aks-readiness-diagnostic-agent/blob/main/eval/2026-12-02-phase4/REPORT.md)

### [DevOps Platform Lab — Local](https://github.com/JeanneBM/devops-platform-lab-local)
`Kubernetes (kind)` `Docker` `Kustomize` `Flask` `Java 21` `Jenkins` `GitHub Actions`\
Reproducible Kubernetes lab with Python and Java services, deployed and tested by CI. Tested images are published to GHCR.

### [DevOps Platform Lab — Azure](https://github.com/JeanneBM/devops-platform-lab-azure)
`Terraform` `AKS` `ACR` `Helm` `Jenkins` `Prometheus` `Grafana` `Loki`\
Ephemeral Azure DevOps lab with Jenkins recovery and observability.

### [Agent Red-Team Harness](https://github.com/JeanneBM/agent-redteam-harness)
`Python` `GitHub Actions` `OWASP LLM Top 10` `MITRE ATLAS`\
Attack tests for LLM agents. Fails CI when the attack success rate is above its threshold.

### [Azure Foundry RAG Assistant](https://github.com/JeanneBM/azure-foundry-rag-assistant)
`Python` `Microsoft Foundry SDK` `Azure AI Search` `MCP`\
Document Q&A with checked citations and abstention.

### [Agent Monitor v2](https://github.com/JeanneBM/observability-monitor-agent-v2)
`Python` `Azure OpenAI` `Docker` `Kubernetes (kind)`\
Read-only monitoring of AI-agent telemetry for policy violations.

### [Foundry Story Coder](https://github.com/JeanneBM/foundry-story-coder)
`Python` `Microsoft Foundry` `Codex` `GitHub Actions` `Docker`\
User story → tested code and a draft PR.

### [Agent Policy Guard](https://github.com/JeanneBM/agent-policy-guard)
`Python` `Pydantic` `YAML`\
Reusable deterministic authorization for agent actions.

### [Dual Agent Code Workbench](https://github.com/JeanneBM/dual-agent-code-workbench)
`Python` `Streamlit` `OpenAI API` `Anthropic API` `SQLite`\
GPT and Claude review each other's code changes, and a human decides.

## Skills

- **AI engineering:** Python, LangChain, LangGraph, RAG, Azure OpenAI, Microsoft Foundry and evaluation against baselines. I use GPT, Claude and Grok daily.
- **Cloud and platforms:** Azure, AKS, Kubernetes, Terraform, Helm, Linux and Docker.
- **Secure delivery:** GitHub Actions, Azure DevOps, Jenkins, GitLab CI, SonarQube, Argo CD, secrets and certificates, workload identities and policy enforcement.

## Connect

[LinkedIn](https://www.linkedin.com/in/joanna-bojko-486561224/) · [GitLab](https://gitlab.com/JeanneBM) · [Microsoft Learn](https://learn.microsoft.com/en-us/users/joannabojko-5711/) · [Credly](https://www.credly.com/users/joannabojko/badges)
