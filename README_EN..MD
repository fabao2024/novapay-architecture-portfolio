# NovaPay — AWS Architecture Review & FinOps with AI Agents

**AWS architecture review and cost modeling conducted with AI agents.**

![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-FF9900)
![FinOps](https://img.shields.io/badge/FinOps-Cost%20Estimation-0078D4)
![AI Agents](https://img.shields.io/badge/AI%20Agents-Claude%20Code-D97757)
![Governance](https://img.shields.io/badge/Governance-Read%20Only-228B22)

**Author:** Fabio Pettian  
**Project role:** Cloud Architect  
**Environment:** AWS — US East (Ohio)  
**Methodology:** AI-Assisted Architecture Review, FinOps, and Human-in-the-Loop

---

## Overview

A hands-on project based on a fintech scenario, involving an architecture review of a payment platform deployed in my own AWS account. I conducted the review by orchestrating a team of specialized AI agents using Claude Code.

The objective was to transform an environment without structured documentation into a clear, traceable architecture that supports informed decision-making across security, availability, operating costs, and governance.

![NovaPay architecture highlighting the legacy server and identified risks](04_Diagrama_servidor_legado.png)

## The Challenge

The platform lacked formal architecture documentation, up-to-date diagrams, structured records of technical decisions, and a consolidated estimate of monthly operating costs.

The CTO, the stakeholder in this scenario, needed to understand:

- How the payment platform works.
- Which AWS services support its operations.
- What the main operational and security risks are.
- How much it costs to run the infrastructure.
- Which components should be prioritized for future modernization.

The challenge was to consolidate this information into an executive-level view backed by technical evidence, without modifying the AWS environment.

## What I Did

- Orchestrated a team of specialized AI agents in Claude Code, with responsibilities defined in `.claude/agents/` and persistent instructions in `CLAUDE.md`.
- Established a read-only discovery policy using a security hook to block unauthorized AWS commands.
- Validated the effectiveness of the protection mechanism through a controlled test.
- Directed the `cloud-architect` agent to discover AWS resources using CloudFormation information, service configurations, and `project=novapay` tags.
- Coordinated the development of an architecture diagram as code using Python `diagrams`, AWS icons, and an editable draw.io version.
- Directed the `cost-analyst` agent to develop a cost model based on the AWS Price List.
- Reviewed execution plans, approved activities, challenged conclusions, and validated the evidence presented by the agents.
- Translated technical findings into executive-level insights, connecting technology risks to their potential business impacts.

## Results

### Architecture Review

The review identified a **Single Point of Failure (SPOF)** involving a legacy EC2 instance responsible for processing merchant payouts.

The investigation examined infrastructure configurations, scheduling mechanisms, and the payment processing workflow.

### Key Risks Identified

| Risk | Potential Business Impact |
|---|---|
| Legacy server without redundancy — SPOF | A failure could interrupt merchant payout processing. |
| Outdated backups | Potential data loss and increased recovery time. |
| Administrative interfaces and SSH exposed to the internet | Increased attack surface and risk of unauthorized access. |
| Risk of duplicate payout processing | Potential financial inconsistencies and duplicate payments. |
| Exposure of credentials and sensitive configurations | Risk of compromised components and unauthorized access. |

The risks were highlighted in red in the architecture diagram to facilitate identification and prioritization.

### FinOps — AWS Cost Model

The cost model was developed using AWS Price List unit prices for the US East (Ohio) region, identified usage, and documented assumptions.

| Component | Estimated Monthly Cost |
|---|---:|
| Amazon CloudWatch alarms | USD 0.80 |
| Legacy server EBS storage | USD 0.64 |
| Amazon EC2 instance | USD 0.11 |
| Public IPv4 address | USD 0.066 |
| Other components and services (estimated remainder) | USD 0.624 |
| **Estimated total at full pricing** | **USD 2.24** |
| **Estimated total after applicable free-tier allowances** | **USD 1.32** |

The analysis showed that the largest cost drivers were not the EC2 instance's compute usage, but monitoring alarms and persistent storage.

Together, these two components account for approximately **64% of the estimated monthly cost at full pricing**.

These figures are estimates for the environment analyzed, not a guarantee of future AWS charges.

### Deliverables

| Deliverable | Purpose |
|---|---|
| `CLAUDE.md` | Agent instructions, context, and governance rules. |
| `.claude/agents/` | Definitions of specialized AI agents. |
| Security hook | Protection against unauthorized AWS commands. |
| `diagram.py` | Architecture documented as code. |
| `novapay.drawio` | Editable architecture diagram. |
| `novapay.png` | Visual representation of the architecture and risks. |
| `architecture/PRICES.md` | Cost model and AWS pricing references. |
| `architecture/ARCHITECTURE.md` | Executive and technical architecture documentation. |

These artifacts were produced in the original working repository. This portfolio presents anonymized evidence of the project's execution.

## Project Evidence

### 1. Planning and Human Approval

Review of the agent's execution plan before authorizing activities.

![Agent planning](01_Plano_do_agente_e_go.png)

### 2. Agent Governance and Configuration

Version-controlled instructions and operating rules in GitHub.

![Agent governance](02_GitHub_Agentes_CLAUDE_Hook.png)

### 3. Security Control Validation

Controlled test demonstrating that the security hook blocked an unauthorized AWS command.

![Security hook blocking a change](03_Hook_bloqueando_mudanca.png)

### 4. Architecture as Code and Risk Assessment

Architecture diagram with critical components and the legacy server highlighted in red.

![Architecture diagram](04_Diagrama_servidor_legado.png)

### 5. FinOps and Cost Modeling

Monthly cost estimate based on AWS unit prices.

![AWS cost model](05_architecture_PRICES.png)

### 6. Executive Architecture Documentation

Structured documentation for communicating findings to stakeholders.

![Executive architecture documentation](06_architecture_ARCHITECTURE_e_commits.png)

## Methodology

The project followed a Human-in-the-Loop approach, maintaining human oversight of key decisions.

1. **Governance:** define agent responsibilities, instructions, and restrictions.
2. **Planning:** develop execution plans and review them with human oversight.
3. **Discovery:** discover AWS resources in read-only mode.
4. **Architecture:** build the architecture diagram as code.
5. **Risk Assessment:** identify and classify technical and operational risks.
6. **FinOps:** model costs using official AWS pricing references.
7. **Validation:** review evidence and validate findings.
8. **Executive Communication:** consolidate insights to support business decisions.

## Security and Governance

Security was considered from the outset, following defense-in-depth principles:

- Principle of least privilege.
- Read-only infrastructure discovery.
- Security hook to block unauthorized operations.
- Human approval of execution plans.
- Validation of conclusions generated by AI agents.
- Anonymization of evidence intended for public release.

Infrastructure remediation was outside the scope of this architecture review.

## Key Learnings

- **AI Agent Orchestration:** specialized agents, clear responsibilities, and human oversight provide a structured approach to complex architecture tasks.
- **Security by Design:** written instructions are important but should be complemented by technical controls that restrict unauthorized actions.
- **Architecture as Code:** version-controlled diagrams improve traceability, maintainability, and the ability to evolve documentation.
- **FinOps:** the most technically critical component is not necessarily the largest cost driver.
- **Executive Communication:** the value of an architecture review lies in translating technical risks into business impacts.
- **Applied AI in Architecture:** AI agents extend discovery and documentation capabilities, while the architect remains accountable for decisions and the quality of the results.

## Technologies and Competencies

| Category | Technologies and Practices |
|---|---|
| Cloud Computing | Amazon Web Services — AWS |
| Infrastructure as Code | AWS CloudFormation |
| Compute | Amazon EC2, AWS Lambda |
| Networking & Delivery | Amazon CloudFront, Amazon VPC, Amazon API Gateway |
| Database & Storage | Amazon DynamoDB, Amazon S3, Amazon EBS |
| Monitoring & Scheduling | Amazon CloudWatch, Amazon EventBridge |
| FinOps | AWS Price List, Cost Estimation |
| Architecture as Code | Python diagrams, Graphviz, draw.io |
| Artificial Intelligence | Claude Code, AI Agents, Agent Orchestration |
| Governance | Read-Only Discovery, Security Hooks, Human-in-the-Loop |
| Version Control | Git, GitHub |

## About the Author

**Fabio Pettian**

Portfolio project focused on Solution Architecture, Cloud Architecture, FinOps, governance, and the application of AI agents to solution architecture activities.

[GitHub — fabao2024](https://github.com/fabao2024)

---

Hands-on project developed during the **AI Agents Bootcamp — The Cloud Bootcamp**, applying concepts in solution architecture, artificial intelligence, security, and cloud cost management.
