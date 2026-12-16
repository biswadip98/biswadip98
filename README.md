<div align="center">

<img src="./ai-devops-banner.gif" alt="Biswadip Bhattacharjee — AI DevOps Engineer and Agentic DevOps Engineer" width="100%" />

[![Portfolio](https://img.shields.io/badge/Portfolio-biswadip.online-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.biswadip.online/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-2563EB?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/biswadipbhattacharjee/)
[![Pipeline Medic](https://img.shields.io/badge/Featured_Project-Pipeline_Medic-6D28D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/biswadip98/pipeline-medic)

**AI agents for software delivery, production reliability and secure cloud operations.**

**Open to AI DevOps Engineer and Agentic DevOps Engineer opportunities**

</div>

## About me

I'm **Biswadip Bhattacharjee**, an AI DevOps Engineer with a foundation in production DevOps and cloud infrastructure. I have 2.5+ years of DevOps experience, working with AWS, Kubernetes, CI/CD, GitOps, DevSecOps and observability.

I'm extending that experience into **agentic DevOps**: AI agents that inspect operational evidence, retrieve relevant knowledge, propose remediation and act only within explicit security and approval boundaries.

- Building AI-assisted CI/CD failure diagnosis and runbook retrieval.
- Connecting AI agents to operational tooling using MCP and controlled tool calling.
- Exploring production-oriented agent deployment, memory, evaluation and observability with Amazon Bedrock AgentCore.
- Designing secure, reviewable remediation workflows with a human in control.

## Featured project — Pipeline Medic

[**Pipeline Medic → Explore the repository**](https://github.com/biswadip98/pipeline-medic)

**An agentic DevOps project focused on controlled CI/CD failure analysis and remediation.**

| Capability | Engineering approach |
| :--- | :--- |
| Failure analysis | Analyze failed pipeline evidence and identify probable causes |
| Controlled tool access | Read-only model tools; separate application execution layer |
| Fix proposals | Generate a proposed change for review rather than blindly modifying code |
| Approval gates | Bind approval to an authorized role, proposal and expiry |
| Secure execution | Scoped Git operations, restricted paths and proposal integrity checks |
| Verification | Review changes and validate through CI and security tests |

### Conceptual agentic remediation flow

```mermaid
flowchart TD
    A["Failed CI/CD workflow"] --> B["Collect operational evidence"]
    B --> C["AI agent: diagnose and propose"]
    K["Read-only tools and runbook context"] --> C
    C --> D["Validate proposed remediation"]
    D --> E{"Authorized human approval?"}
    E -->|No| F["Stop / revise proposal"]
    E -->|Yes| G["Controlled execution"]
    G --> H["Pull request and CI verification"]
    H --> I["Audit trail and feedback"]
```

[Source code](https://github.com/biswadip98/pipeline-medic) · [CI workflows](https://github.com/biswadip98/pipeline-medic/actions) · [Security model](https://github.com/biswadip98/pipeline-medic/security)

## Production engineering impact

Selected professional experience outcomes reported in my resume. These are not benchmarks for Pipeline Medic.

| **~45%** faster builds | **~5 min** rollback time | **99.9%** uptime |
| :---: | :---: | :---: |
| GitHub Actions + Docker | Argo CD + Helm | Production microservices |
| **~30%** fewer identified vulnerabilities | **~35%** less troubleshooting effort | **~15%** lower AWS cost |
| CI/CD security scanning | Prometheus, Grafana, Loki | Autoscaling and traffic routing |

## AI DevOps engineering stack

**Agentic AI & intelligent automation**

![Amazon Bedrock AgentCore](https://img.shields.io/badge/Amazon_Bedrock-AgentCore-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Tool_Integration-6D28D9?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Runbook_Retrieval-0D9488?style=flat-square)
![LLM](https://img.shields.io/badge/LLM_APIs-Tool_Calling-2563EB?style=flat-square)
![Agent Memory](https://img.shields.io/badge/Agent-Memory-475569?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-Coding_Assistance-B45309?style=flat-square)
![Guardrails](https://img.shields.io/badge/Guardrails-Human_Approval-15803D?style=flat-square)
![RBAC](https://img.shields.io/badge/RBAC%20%2F%20OAuth-Scoped_Access-334155?style=flat-square)

**Cloud and infrastructure as code**

![Cloud and IaC](https://skillicons.dev/icons?i=aws,terraform,ansible,linux&theme=dark)

AWS EC2 · EKS · VPC · IAM · S3 · ALB · Secrets Manager · CloudWatch

**Containers, GitOps and software delivery**

![Delivery and GitOps](https://skillicons.dev/icons?i=docker,kubernetes,githubactions,git&theme=dark)

Argo CD · Helm · HPA · Envoy Gateway · Kubernetes Gateway API · ChatOps

**Observability, security and automation**

![Observability and automation](https://skillicons.dev/icons?i=prometheus,grafana,python,bash&theme=dark)

Loki · Promtail · DORA metrics · SonarQube · OWASP ZAP · Trivy · RCA

## AI DevOps in practice

| Engineering project | What it demonstrates |
| :--- | :--- |
| [Pipeline Medic](https://github.com/biswadip98/pipeline-medic) | Agentic CI/CD diagnosis and controlled remediation |
| [AI Agent Practice](https://github.com/biswadip98/simple-ai-agent-practice) | Hands-on AI agent experimentation |
| [DEVBOARD](https://github.com/biswadip98/DEVBOARD-3-tire-app) | CI/CD for a three-tier application |
| [Shoplite](https://github.com/biswadip98/shoplite) | Application engineering |
| [Portfolio website](https://github.com/biswadip98/my-portfolio-website) | Personal engineering portfolio |

### Current engineering direction

- AI-assisted Kubernetes incident triage using read-only MCP tools.
- Retrieval-grounded diagnosis from team runbooks and operational knowledge.
- Safer agent execution with explicit privileges, policy enforcement and audit trails.
- Agent reliability, evaluation, memory and observability.
- Production-grade GitOps and cloud-native software delivery.

## Contribution activity

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/biswadip98/biswadip98/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/biswadip98/biswadip98/output/snake.svg"/>
  <img alt="Animated GitHub contribution snake" src="https://raw.githubusercontent.com/biswadip98/biswadip98/output/snake-dark.svg" width="100%"/>
</picture>
</p>

---

<div align="center">

**Build intelligent systems. Keep humans in control.**

AI DevOps Engineer · Agentic DevOps Engineer

[Portfolio](https://www.biswadip.online/) · [LinkedIn](https://www.linkedin.com/in/biswadipbhattacharjee/) · [GitHub](https://github.com/biswadip98)

</div>
