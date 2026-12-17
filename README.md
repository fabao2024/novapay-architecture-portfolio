[Português (BR)](README.md) | [English (US)](README_EN..md)

[README.md](https://github.com/user-attachments/files/36446359/README.md)

# NovaPay — AWS Architecture Review & FinOps with AI Agents

**Revisão de arquitetura e modelagem de custos na AWS conduzidas com agentes de inteligência artificial.**

![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-FF9900)
![FinOps](https://img.shields.io/badge/FinOps-Cost%20Estimation-0078D4)
![AI Agents](https://img.shields.io/badge/AI%20Agents-Claude%20Code-D97757)
![Governance](https://img.shields.io/badge/Governance-Read%20Only-228B22)

**Autor:** Fabio Pettian  
**Papel no projeto:** Cloud Architect  
**Ambiente:** AWS — US East (Ohio)  
**Metodologia:** AI-Assisted Architecture Review, FinOps e Human-in-the-Loop

---

## Visão geral

Projeto prático baseado em um cenário de fintech, envolvendo a revisão de arquitetura de uma plataforma de pagamentos implantada em minha própria conta AWS, conduzida por meio da orquestração de um time de agentes de inteligência artificial utilizando Claude Code.

O objetivo foi transformar um ambiente sem documentação estruturada em uma arquitetura compreensível, rastreável e orientada à tomada de decisões, integrando segurança, disponibilidade, custos operacionais e governança.

![Arquitetura NovaPay com destaque para o servidor legado e os riscos identificados](04_Diagrama_servidor_legado.png)

## O problema

A plataforma não possuía documentação formal de arquitetura, diagramas atualizados, registro estruturado de decisões técnicas ou uma estimativa consolidada dos custos operacionais mensais.

A CTO, stakeholder deste cenário, precisava compreender:

- Como a plataforma de pagamentos funciona.
- Quais serviços AWS sustentam a operação.
- Quais são os principais riscos operacionais e de segurança.
- Quanto custa manter a infraestrutura.
- Quais componentes precisam ser priorizados em uma futura modernização.

O desafio consistia em consolidar essas informações em uma visão executiva, fundamentada em evidências técnicas, sem modificar o ambiente AWS.

## O que eu fiz

- Orquestrei um time de agentes especializados no Claude Code, com responsabilidades definidas em `.claude/agents/` e instruções persistentes no arquivo `CLAUDE.md`.
- Estabeleci uma política de descoberta somente leitura, utilizando um hook de segurança para bloquear comandos AWS não autorizados.
- Validei o funcionamento do mecanismo de proteção por meio de um teste controlado.
- Conduzi o agente `cloud-architect` na descoberta dos recursos AWS, utilizando informações do CloudFormation, configurações dos serviços e tags `project=novapay`.
- Coordenei a construção do diagrama de arquitetura como código, utilizando Python `diagrams`, ícones AWS e uma versão editável em draw.io.
- Conduzi o agente `cost-analyst` na elaboração de um modelo de custos baseado na AWS Price List.
- Revisei os planos de execução, aprovei atividades, questionei conclusões e validei as evidências apresentadas pelos agentes.
- Transformei os resultados técnicos em informações executivas, relacionando riscos tecnológicos aos possíveis impactos para o negócio.

## Resultados

### Architecture Review

A revisão identificou um ponto único de falha — **Single Point of Failure (SPOF)** — relacionado a um servidor EC2 legado responsável pelo processamento dos repasses financeiros aos lojistas.

A investigação considerou configurações da infraestrutura, mecanismos de agendamento e o fluxo de processamento dos pagamentos.

### Principais riscos identificados

| Risco | Impacto potencial para o negócio |
|---|---|
| Servidor legado sem redundância — SPOF | Uma falha pode interromper o processamento dos repasses financeiros aos lojistas. |
| Ausência de backups atualizados | Possibilidade de perda de dados e aumento do tempo necessário para recuperação da operação. |
| Interfaces administrativas e SSH expostos à internet | Aumento da superfície de ataque e do risco de acesso não autorizado. |
| Risco de processamento duplicado de repasses | Possibilidade de inconsistências financeiras e pagamentos duplicados. |
| Exposição de credenciais e configurações sensíveis | Risco de comprometimento de componentes e acessos indevidos. |

Os riscos foram destacados visualmente em vermelho no diagrama de arquitetura, facilitando sua identificação e priorização.

### FinOps — Modelo de custos AWS

O modelo financeiro foi elaborado utilizando preços unitários da AWS Price List, considerando a região US East (Ohio), o consumo identificado e as hipóteses documentadas.

| Componente | Custo mensal estimado |
|---|---:|
| Alarmes Amazon CloudWatch | US$ 0,80 |
| Armazenamento EBS do servidor legado | US$ 0,64 |
| Instância Amazon EC2 | US$ 0,11 |
| Endereço IPv4 público | US$ 0,066 |
| Demais componentes e serviços (diferença estimada) | US$ 0,624 |
| **Total estimado a preço cheio** | **US$ 2,24** |
| **Total estimado considerando cotas gratuitas aplicáveis** | **US$ 1,32** |

O levantamento demonstrou que o maior custo individual não estava no processamento da instância EC2, mas nos alarmes de monitoramento e no armazenamento persistente.

Esses dois componentes representam aproximadamente **64% do custo mensal estimado a preço cheio**.

Os valores representam uma estimativa do ambiente analisado, não uma garantia de faturamento futuro.

### Entregáveis

| Entregável | Finalidade |
|---|---|
| `CLAUDE.md` | Instruções, contexto e regras de governança dos agentes. |
| `.claude/agents/` | Definição dos agentes especializados. |
| Hook de segurança | Proteção contra comandos AWS não autorizados. |
| `diagram.py` | Arquitetura documentada como código. |
| `novapay.drawio` | Diagrama de arquitetura editável. |
| `novapay.png` | Representação visual da arquitetura e dos riscos. |
| `architecture/PRICES.md` | Modelo de custos e referências de preços AWS. |
| `architecture/ARCHITECTURE.md` | Documentação executiva e técnica da solução. |

Os artefatos foram produzidos no repositório de trabalho original. Este portfólio apresenta as evidências anonimizadas da execução.

## Evidências do projeto

### 1. Planejamento e aprovação humana

Revisão do plano de execução do agente antes da autorização das atividades.

![Planejamento do agente](01_Plano_do_agente_e_go.png)

### 2. Governança e configuração dos agentes

Versionamento das instruções e regras de trabalho no GitHub.

![Governança dos agentes](02_GitHub_Agentes_CLAUDE_Hook.png)

### 3. Validação do mecanismo de segurança

Teste controlado demonstrando o bloqueio de um comando AWS não autorizado pelo hook de segurança.

![Hook bloqueando alteração](03_Hook_bloqueando_mudanca.png)

### 4. Architecture as Code e análise de riscos

Diagrama de arquitetura com os componentes críticos e o servidor legado destacados em vermelho.

![Diagrama de arquitetura](04_Diagrama_servidor_legado.png)

### 5. FinOps e modelo de custos

Estimativa de custos mensais fundamentada em preços unitários da AWS.

![Modelo de custos AWS](05_architecture_PRICES.png)

### 6. Documentação executiva de arquitetura

Documentação estruturada para comunicação dos resultados aos stakeholders.

![Documentação executiva](06_architecture_ARCHITECTURE_e_commits.png)

## Metodologia de trabalho

O projeto utilizou uma abordagem Human-in-the-Loop, mantendo a supervisão humana sobre as decisões relevantes.

1. **Governance:** definição de responsabilidades, instruções e restrições dos agentes.
2. **Planning:** elaboração e revisão humana dos planos de execução.
3. **Discovery:** descoberta dos recursos AWS em modo somente leitura.
4. **Architecture:** construção do diagrama como código.
5. **Risk Assessment:** identificação e classificação dos riscos técnicos e operacionais.
6. **FinOps:** modelagem dos custos utilizando referências oficiais da AWS.
7. **Validation:** revisão das evidências e validação dos resultados.
8. **Executive Communication:** consolidação das informações para apoiar decisões de negócio.

## Segurança e governança

A segurança foi considerada desde o início do projeto, utilizando princípios de defesa em profundidade:

- Princípio do menor privilégio.
- Descoberta de infraestrutura somente leitura.
- Hook de proteção contra operações não autorizadas.
- Aprovação humana dos planos de execução.
- Validação das conclusões produzidas pelos agentes.
- Anonimização das evidências destinadas à publicação.

Nenhuma alteração corretiva na infraestrutura fazia parte do escopo desta revisão.

## Principais aprendizados

- **Orquestração de agentes de IA:** a especialização dos agentes, associada a responsabilidades claras e supervisão humana, permite estruturar atividades complexas de arquitetura.
- **Segurança por design:** instruções escritas são importantes, mas devem ser complementadas por controles técnicos que restrinjam ações não autorizadas.
- **Architecture as Code:** diagramas versionados permitem maior rastreabilidade, manutenção e evolução da documentação.
- **FinOps:** o componente tecnicamente mais crítico nem sempre é aquele que representa o maior custo financeiro.
- **Comunicação executiva:** o valor de uma revisão de arquitetura está na capacidade de traduzir riscos técnicos em impactos para o negócio.
- **Inteligência artificial aplicada à arquitetura:** agentes de IA ampliam a capacidade de investigação e documentação, enquanto o arquiteto permanece responsável pelas decisões e pela qualidade dos resultados.

## Tecnologias e competências

| Categoria | Tecnologias e práticas |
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

## Sobre o autor

**Fabio Pettian** - Linkedin - https://www.linkedin.com/in/fabiopettian-ai/

Projeto de portfólio com foco em Solution Architecture, Cloud Architecture, FinOps, governança e aplicação de agentes de inteligência artificial em atividades de arquitetura de soluções.

[GitHub — fabao2024](https://github.com/fabao2024)

---

Projeto desenvolvido durante o **AI Agents Bootcamp — The Cloud Bootcamp**, aplicando conceitos de arquitetura de soluções, inteligência artificial, segurança e gestão de custos em nuvem.
