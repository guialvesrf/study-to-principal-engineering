# Comparativo: matriz curricular × trilha de estudo

> **Resumo:** a matriz tem **70 itens** em 5 blocos. Antes desta rodada, a trilha cobria **10 itens com estudo próprio**, **39 de forma parcial** (visão geral ou só citados) e **21 não cobria**. Foram criados **31 estudos novos** para fechar as lacunas, mantendo a separação por área (SIS, COD, OPS, GES) e a ordem linear do `00-LEIA-ME-trilha.md`.

**Como esta análise foi feita:** comparei cada item da matriz com o que cada estudo da trilha ensina e com uma busca por palavras-chave nos arquivos. Termos que só apareciam citados (ex.: "Kubernetes" numa tabela) contam como **parcial**, não como cobertos.

**Legenda da coluna "Antes":** ✅ coberto com estudo próprio · 🟡 parcial (visão geral ou só citado) · ❌ não cobria.

**Observação sobre a coluna "Onde estudar":** os IDs em **negrito** são estudos criados nesta rodada.

## Bloco 1 · Fundamentos de Arquitetura, DDD e Segurança

### Domain-Driven Design

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 1 | Modelagem estratégica e tática de domínios complexos | ✅ | COD-01, COD-02 |
| 2 | Bounded Contexts, Agregados e Eventos de Domínio | ✅ | COD-01, COD-02 |
| 3 | Integração de DDD com Arquitetura Hexagonal | 🟡 | **COD-06** (e COD-03) |
| 4 | Estudo de caso prático com Event Storming | 🟡 | **COD-06** |

### Fundamentos de Arquitetura, Trade-offs, C4 e Evolutionary Architecture

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 5 | Atributos de qualidade e trade-offs (ATAM) | 🟡 | SIS-01, SIS-02, **SIS-12** |
| 6 | Clean Architecture e Hexagonal na prática | ✅ | COD-03, COD-04, **COD-05** |
| 7 | Documentação visual: Modelo C4 e Structurizr | 🟡 | SIS-09, **SIS-13** |
| 8 | ADRs e RFCs | ✅ | SIS-03 (ADR), GES-02 (RFC/design doc) |

### Qualidade de Software

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 9 | Pirâmide de Testes, TDD e BDD | ❌ | **COD-08** |
| 10 | Testes de contrato e integração (Pact, Testcontainers) | ❌ | **COD-09** |
| 11 | Testes de arquitetura automatizados (ArchUnit) | 🟡 | **COD-10**, **SIS-14** |
| 12 | Análise estática e dívida técnica (SonarQube) | ❌ | **COD-10**, GES-03 |

### Security Architecture e Threat Modeling

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 13 | Threat Modeling e STRIDE | 🟡 | SIS-10, **SIS-24** |
| 14 | Trust Boundaries e Zero Trust | 🟡 | **SIS-24** |
| 15 | OAuth2 e OIDC (Keycloak) | 🟡 | SIS-10, **SIS-25** |
| 16 | Proteção de dados sensíveis e Secrets (Vault) | 🟡 | **SIS-25**, **SIS-26** |

## Bloco 2 · Cloud Native, Software Delivery e Observabilidade

### Clean Architecture e Containers

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 17 | Aplicações resilientes com Clean Architecture | ✅ | COD-04 |
| 18 | Trade-offs entre Clean, Hexagonal e Onion | 🟡 | **COD-05** |
| 19 | Docker e Docker Compose; imagens otimizadas e seguras | 🟡 | **OPS-04** |

### Cloud Native e Kubernetes

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 20 | Ecossistema Cloud Native e 12-Factor App | ❌ | **OPS-05** |
| 21 | Kubernetes e Helm (deploy, roteamento, estado) | 🟡 | **OPS-06** |
| 22 | Resiliência e auto-scaling (HPA, probes); decisão sobre EKS | 🟡 | **OPS-07** |

### CI/CD, IaC e Software Delivery

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 23 | Pipelines modernos e métricas DORA | 🟡 | OPS-03, **OPS-09** |
| 24 | IaC avançada com Terraform | 🟡 | OPS-03, **OPS-08** |
| 25 | Blue-Green, Canary e Feature Flags | ✅ (visão geral) | OPS-03, **OPS-09** (aprofunda) |
| 26 | DevSecOps com Trivy e CodeQL | ❌ | **OPS-09** |

### Observabilidade e Reliability Engineering

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 27 | Instrumentação e OpenTelemetry | 🟡 | OPS-10, **OPS-11** |
| 28 | Tracing distribuído (Jaeger/Tempo) | 🟡 | **OPS-12** |
| 29 | Dashboards e métricas (Prometheus/Grafana) | 🟡 | **OPS-13** |
| 30 | SLIs, SLOs e Error Budgets | ✅ | SIS-02, OPS-10, **OPS-13** (aprofunda) |

## Bloco 3 · Distribuição da Aplicação: APIs, Serverless e Observabilidade

### Observability (Logs, Metrics, Traces, APM, SLI/SLO)

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 31 | Telemetria com stack aberta (OTel, Loki, Prometheus) | 🟡 | OPS-10, **OPS-11**, **OPS-13** |
| 32 | Monitoramento de experiência do usuário (APM) | ❌ | **OPS-13** |
| 33 | Troubleshooting com métricas, logs e traces correlacionados | ❌ | **OPS-12** |
| 34 | Alertas por Burn Rate e custos de amostragem | ❌ | **OPS-13**, **OPS-11** |

### API Architecture, Gateway e Governança

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 35 | API-First (OpenAPI/AsyncAPI) | 🟡 | **SIS-17** |
| 36 | API Gateway, rate limiting e roteamento (Kong/AWS) | ❌ | **SIS-18** |
| 37 | BFF e padrões de integração | 🟡 | SIS-07, **SIS-18** |
| 38 | Governança, versionamento e OWASP API Top 10 | ❌ | **SIS-18** |

### Desenvolvimento Serverless

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 39 | Arquitetura orientada a eventos com AWS Lambda | 🟡 | **SIS-21** |
| 40 | Orquestração com AWS Step Functions | ❌ | **SIS-21** |
| 41 | Mensageria em nuvem (SQS, SNS, EventBridge) | 🟡 | **SIS-21** |
| 42 | DynamoDB e IaC para Serverless | ❌ | **SIS-21** |

## Bloco 4 · Sistemas Distribuídos e Microsserviços

### Distributed Systems & Microservices

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 43 | Decomposição de monólitos e Strangler Fig | 🟡 | SIS-05, **SIS-15**, **SIS-16** |
| 44 | Comunicação síncrona e assíncrona (REST, gRPC, Kafka) | 🟡 | SIS-07, **SIS-16**, **SIS-19** |
| 45 | "Database per service" e testes de contrato (Pact) | 🟡 | **SIS-16**, **COD-09** |
| 46 | Timeouts, Retries, Circuit Breaker e Bulkhead | 🟡 | SIS-07, **SIS-16** |

### Event-Driven Architecture

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 47 | EDA com Kafka e RabbitMQ | 🟡 | **SIS-19** |
| 48 | Saga (orquestração e coreografia) | 🟡 | SIS-07, **SIS-20** |
| 49 | Outbox, CDC (Debezium) e Idempotência | 🟡 | SIS-07, **SIS-19**, **SIS-20** |
| 50 | CQRS, Event Sourcing e DLQ | 🟡 | **SIS-19**, **SIS-20** |

### Data Architecture para Sistemas Distribuídos

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 51 | Polyglot Persistence | ✅ | SIS-06, **SIS-22** (aprofunda) |
| 52 | Escalabilidade horizontal e CAP/PACELC | 🟡 | SIS-06, **SIS-22** |
| 53 | Colunares (Cassandra), Grafos (Neo4j) e Cache (Redis) | 🟡 | **SIS-22** |
| 54 | Data Mesh e Lakehouse | ❌ | **SIS-23** |

## Bloco 5 · Governança, Plataforma e Segurança da Arquitetura

### Security Architecture, Privacy by Design e Supply Chain

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 55 | Privacy by Design, LGPD e minimização de dados | 🟡 | SIS-10, **SIS-26** |
| 56 | Software Supply Chain e SBOM | ❌ | **OPS-16** |
| 57 | Policy as Code (OPA) | ❌ | **OPS-17** |
| 58 | Ameaças em sistemas com IA (OWASP LLM) | ❌ | **SIS-27** |

### Platform Engineering e GitOps

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 59 | Engenharia de Plataforma e IDPs | ❌ | **OPS-18** |
| 60 | Golden Paths (Backstage) | ❌ | **OPS-18** |
| 61 | GitOps (Argo CD) | ❌ | **OPS-19** |
| 62 | DevEx e infraestrutura efêmera | ❌ | **OPS-18**, **OPS-19** |

### Architecture Governance, Evolutionary Architecture e Fitness Functions

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 63 | Governança arquitetural e decisão em larga escala | 🟡 | GES-05, **GES-06** |
| 64 | Fitness Functions automatizadas | 🟡 | SIS-01, SIS-11, **SIS-14** |
| 65 | Dívida técnica e revisões estratégicas (ARB) | 🟡 | GES-03, **GES-06** |
| 66 | Roadmaps de modernização de sistemas legados | ❌ | **SIS-15**, **GES-06** |

### Bloco Executivo para Arquitetos

| # | Item da matriz | Antes | Onde estudar |
|---|---|---|---|
| 67 | Liderança técnica e influência estratégica | ✅ | GES-01, GES-05, **GES-08** |
| 68 | Comunicação de decisões técnicas para o negócio | ✅ | GES-02, **GES-08** |
| 69 | Negociação e Business Cases em projetos de TI | 🟡 | GES-03, **GES-07** |
| 70 | Apresentações executivas de alto impacto | 🟡 | GES-02, **GES-08** |

## Resumo numérico (antes desta rodada)

| Situação | Itens |
|---|---|
| ✅ Coberto com estudo próprio | 10 |
| 🟡 Parcial (visão geral ou só citado) | 39 |
| ❌ Não cobria | 21 |
| **Total da matriz** | **70** |

## O que a trilha tem **a mais** que a matriz

A matriz foca em arquitetura avançada e plataforma. A trilha mantém, por causa do seu objetivo (decidir sobre os sistemas internos e crescer como Staff/Principal):

| Tema | Estudo |
|---|---|
| Como levantar e medir as -ilities | SIS-02 |
| Escolha de banco de dados do zero | SIS-06 |
| Arquivos grandes e armazenamento (CAD 2D/3D) | SIS-08 |
| Servidores, cloud e custos (FinOps) | OPS-01, OPS-02 |
| Backup e disaster recovery | OPS-14 |
| Rede e edge para o chão de fábrica | OPS-15 |
| Carreira Staff/Principal | GES-01 |
| Requisitos e discovery | GES-04 |
| Caso aplicado ao fluxo da Comber | SIS-28 |

## Pontos de atenção (honestidade sobre o que a trilha entrega)

1. **Teoria + exemplos, não laboratório.** Cada estudo ensina conceito, decisão e exemplos de código/config. Itens de ferramenta (Kubernetes, Terraform, Keycloak, Vault, Argo CD, Backstage, Kafka, Pact, SonarQube) só se consolidam com **prática em laboratório**. Sugestão: depois de cada fase, monte um mini-lab com dados fictícios.
2. **Ferramentas mudam rápido.** Versões, nomes e preços (cloud, Kong, Backstage etc.) precisam ser conferidos na documentação oficial. Os estudos sinalizam isso.
3. **Cobertura em profundidade é desigual de propósito.** A matriz está em nível de **arquiteto**: o objetivo é decidir e defender, não operar cada ferramenta no dia a dia.
4. **Não li o conteúdo dos arquivos escritos pelos agentes linha a linha.** Conferi estrutura e referências; vale você apontar trechos confusos para eu simplificar.
5. **Alguns itens da matriz pressupõem time e escala maiores** (Data Mesh, Platform Engineering, ARB). Cada estudo traz um "modelo leve" para empresas pequenas.
