# Trilha de estudo: de desenvolvedor a Staff/Principal Engineer

> **Resumo:** quatro áreas separadas, cada uma em sua pasta, com **65 estudos** numerados para seguir em ordem. A meta: ter **voz nas decisões** de arquitetura (o que usar, quando e por quê) e crescer pela **trilha técnica (IC)**, sem depender de cargo de gestão. A trilha cobre a matriz curricular completa (ver `00-MATRIZ-CURRICULAR-comparativo.md`).

## As quatro áreas

| Pasta | Prefixo | Estudos | Pergunta que responde | Exemplo |
|---|---|---|---|---|
| `01-arquitetura-de-sistemas/` | **SIS** | 28 | *Que sistemas e que partes, e por quê?* | Monolito × microsserviços, banco, APIs, eventos, segurança, dados |
| `02-arquitetura-de-codigo/` | **COD** | 10 | *Como organizo o código por dentro e garanto qualidade?* | DDD, Hexagonal, Clean, testes |
| `03-devops-infra-cloud/` | **OPS** | 19 | *Onde e como roda, e como mantenho no ar?* | Containers, Kubernetes, CI/CD, observabilidade, plataforma |
| `04-gestao-e-carreira-staff/` | **GES** | 8 | *Como decido, comunico e influencio?* | Design doc, business case, ARB, carreira Staff |

> **Separação importante:** arquitetura de **sistemas** decide as grandes peças e como se falam. Arquitetura de **código** organiza o interior de cada peça e garante qualidade. **DevOps/infra** faz tudo rodar e continuar rodando. **Gestão/carreira** é decidir com o negócio e influenciar sem ser gestor de pessoas.

> **Numeração:** o número do arquivo dentro de cada pasta segue a **ordem de leitura daquela área**. A ordem **entre áreas** é a das fases abaixo.

## Ordem linear sugerida

### Fase 1 · Fundamentos e decisão
1. `SIS-01` Características e trade-offs
2. `SIS-02` Levantar e medir as -ilities
3. `SIS-03` ADR (registro de decisões)
4. `SIS-12` ATAM: análise de trade-offs
5. `SIS-09` Diagramas: C4, Excalidraw, Mermaid
6. `SIS-13` C4 como código com Structurizr

### Fase 2 · Escolhas de sistemas
7. `SIS-04` Estilos arquiteturais
8. `SIS-05` Monolito ou distribuído: como decidir
9. `SIS-06` Escolher banco de dados
10. `SIS-07` Integração entre sistemas
11. `SIS-08` Dados, arquivos e armazenamento

### Fase 3 · Arquitetura de código
12. `COD-01` DDD estratégico
13. `COD-02` DDD tático
14. `COD-03` Arquitetura hexagonal
15. `COD-04` Clean Architecture
16. `COD-05` Onion e comparativo Clean × Hexagonal × Onion
17. `COD-06` DDD + Hexagonal e Event Storming (caso prático)
18. `COD-07` Quando usar e como debater decisões

### Fase 4 · Qualidade de software e arquitetura evolutiva
19. `COD-08` Pirâmide de testes, TDD e BDD
20. `COD-09` Testes de contrato e integração (Pact, Testcontainers)
21. `COD-10` Testes de arquitetura e análise estática (ArchUnit, SonarQube)
22. `SIS-14` Evolutionary Architecture e fitness functions

### Fase 5 · Segurança de arquitetura
23. `SIS-10` Segurança, LGPD e identidade (introdução)
24. `SIS-24` Threat modeling (STRIDE), trust boundaries e Zero Trust
25. `SIS-25` Identidade e segredos (OAuth2/OIDC, Keycloak, Vault)
26. `SIS-26` Privacy by Design e LGPD no projeto
27. `SIS-27` Segurança de sistemas com IA (OWASP LLM)

### Fase 6 · Containers, cloud native e entrega
28. `OPS-01` Servidores e computação
29. `OPS-02` Cloud: escolha e custos
30. `OPS-03` CI/CD, ambientes e IaC
31. `OPS-04` Containers com Docker e Compose
32. `OPS-05` Cloud Native e 12-Factor
33. `OPS-06` Kubernetes e Helm
34. `OPS-07` Resiliência, autoscaling (HPA, probes) e EKS
35. `OPS-08` Terraform avançado
36. `OPS-09` Deploy seguro e DevSecOps

### Fase 7 · Observabilidade e confiabilidade
37. `OPS-10` Observabilidade e confiabilidade
38. `OPS-11` OpenTelemetry e telemetria
39. `OPS-12` Tracing distribuído e troubleshooting
40. `OPS-13` Métricas, APM, SLO e burn rate
41. `OPS-14` Backup e disaster recovery
42. `OPS-15` Rede e edge (chão de fábrica)

### Fase 8 · Sistemas distribuídos, APIs e eventos
43. `SIS-15` Modernização de legado: Strangler Fig
44. `SIS-16` Microsserviços na prática
45. `SIS-17` API-First: OpenAPI e AsyncAPI
46. `SIS-18` API Gateway, BFF, governança e OWASP API Top 10
47. `SIS-19` Event-Driven Architecture: Kafka, RabbitMQ, DLQ
48. `SIS-20` Saga, Outbox/CDC, CQRS e Event Sourcing
49. `SIS-21` Serverless e eventos na AWS

### Fase 9 · Dados em escala
50. `SIS-22` Escalabilidade de dados e bancos especializados
51. `SIS-23` Data Mesh e Lakehouse

### Fase 10 · Plataforma, supply chain e governança técnica
52. `OPS-16` Supply chain de software e SBOM
53. `OPS-17` Policy as Code (OPA)
54. `OPS-18` Platform Engineering e IDP (Backstage)
55. `OPS-19` GitOps (Argo CD) e ambientes efêmeros

### Fase 11 · Decisão, negócio e carreira (bloco executivo)
56. `GES-01` Carreira Staff/Principal
57. `GES-02` Comunicação e design docs
58. `GES-03` Build × buy, TCO e dívida técnica
59. `GES-04` Levantamento de requisitos e discovery
60. `GES-05` Governança leve e liderança técnica
61. `GES-06` ARB e governança arquitetural em larga escala
62. `GES-07` Business case e negociação
63. `GES-08` Apresentações executivas e influência

### Fase 12 · Prática e fechamento
64. `SIS-11` Prototipar decisões técnicas
65. `SIS-28` **Caso aplicado: fluxo de sistemas da Comber** (junta tudo)

## Trilhas por objetivo

| Objetivo | Estudos, nesta ordem |
|---|---|
| **Decidir já: monolito × distribuído** (prazo curto) | `SIS-01` → `SIS-02` → `SIS-05` → `SIS-06` → `SIS-07` → `SIS-08` → `SIS-15` → `SIS-16` → `SIS-28` → `GES-04` |
| **Ter voz na reunião de arquitetura** | `SIS-01` → `SIS-03` → `SIS-12` → `COD-07` → `GES-02` → `GES-07` → `GES-08` |
| **Escolher infraestrutura** | `OPS-01` → `OPS-02` → `OPS-04` → `OPS-06` → `OPS-07` → `OPS-14` → `OPS-15` |
| **Segurança de arquitetura** | `SIS-10` → `SIS-24` → `SIS-25` → `SIS-26` → `OPS-09` → `OPS-16` |
| **Virar Staff/Principal** | Fases 1 a 12, com ADRs próprios a cada fase (ver `GES-01`) |

## Como estudar cada arquivo

1. Leia o **Resumo** e o **Glossário**.
2. Leia as seções, parando nas tabelas de decisão.
3. Faça os **Exercícios** por escrito (é aí que o conhecimento fixa).
4. Leia a seção **Aplicação ao cenário industrial** e anote o que vale validar na Comber.
5. Releia **Para memorizar** no dia seguinte.
6. Ao fim de cada fase, registre **uma decisão real** em ADR e, para as ferramentas, faça um **mini-lab** com dados fictícios.

## Meta de longo prazo (Staff/Principal)

| Competência | Onde estudar |
|---|---|
| Decidir com trade-offs e números | SIS-01, SIS-02, SIS-12, SIS-05 |
| Escolher tecnologia com critério | SIS-06, SIS-22, OPS-01, OPS-02, OPS-07 |
| Desenhar e comunicar | SIS-09, SIS-13, GES-02, GES-08 |
| Garantir qualidade no tempo | COD-08 a COD-10, SIS-14, OPS-13, GES-06 |
| Segurança e privacidade no design | SIS-24 a SIS-27, OPS-16, OPS-17 |
| Influenciar sem autoridade | GES-01, GES-05, GES-07, GES-08 |

## Observações

- Os exemplos são genéricos (fintech, medtech, indústria). O **SIS-28** aplica tudo ao fluxo da Comber como **hipótese a validar**, sem dados reais. Os estudos novos têm uma seção curta de aplicação ao cenário industrial.
- Preços, versões de ferramentas, edições de livros e listas como OWASP mudam: verifique fontes atuais antes de decidir.
- Questões jurídicas, fiscais, trabalhistas e de LGPD aparecem como visão geral. Valide com o setor responsável.
- `00-MATRIZ-CURRICULAR-comparativo.md` mostra, item a item, onde cada tópico da matriz é estudado.
