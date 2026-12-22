# OPS-18 · Platform Engineering e Internal Developer Platform (IDP)

> **Resumo:** à medida que cresce o número de sistemas e times, cada equipe reinventa pipeline, banco, monitoramento e segurança. **Platform Engineering** cria uma **plataforma interna tratada como produto**, que oferece "caminhos pavimentados" (golden paths) de **autoatendimento**: o dev pede um serviço novo e já recebe repositório, pipeline, observabilidade e segurança prontos. O objetivo é reduzir **carga cognitiva** e acelerar entregas sem sacrificar padrões.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-03, OPS-10 e GES-05).

## Glossário

| Termo | Em português claro |
|---|---|
| **Platform Engineering** | Disciplina de construir e operar uma plataforma interna para desenvolvedores |
| **IDP** | *Internal Developer Platform*: o conjunto de ferramentas, templates e automações de autoatendimento |
| **Golden path / paved road** | O caminho recomendado, **fácil e pronto**, para fazer algo comum (criar serviço, publicar) |
| **Backstage** | Portal de desenvolvedor de código aberto (originado no Spotify) |
| **Catálogo de software** | Inventário vivo: quais sistemas existem, quem é dono, de que dependem |
| **Scaffolder / software template** | Gerador de projetos a partir de modelo |
| **DevEx** | *Developer Experience*: a qualidade da experiência de quem desenvolve |
| **Carga cognitiva** | Quanta coisa o dev precisa **saber de cabeça** para entregar |
| **Platform team** | Time cujo "cliente" são os outros times de desenvolvimento |
| **Self-service** | Pedir e receber algo sem abrir chamado e esperar outra equipe |

## 1. DevOps × SRE × Platform Engineering

| | Foco | Pergunta |
|---|---|---|
| **DevOps** | Cultura: quem constrói também opera, com automação | "Como entregamos com segurança e frequência?" |
| **SRE** | Confiabilidade com SLOs e orçamento de erro | "Como mantemos o sistema dentro da meta?" (OPS-10, OPS-13) |
| **Platform Engineering** | **Produto interno** que torna o caminho certo o caminho fácil | "Como cada time faz o comum sem reinventar?" |

Não competem: a plataforma **implementa em produto** o que DevOps e SRE recomendam.

**Analogia da cozinha de rede de restaurantes:** cada unidade poderia comprar fogão, definir receita-base e escrever manual de higiene sozinha. A **central** fornece cozinha padronizada e receitas-base. O chef da unidade foca no prato.

## 2. Plataforma como produto

Tratar a plataforma como produto muda tudo:

| Prática de produto | Em plataforma |
|---|---|
| **Clientes** | Devs e times internos (entreviste-os!) |
| **Roadmap** | Priorizado pelas dores reais, não pelo que é "legal" |
| **Adoção voluntária** | Se ninguém usa, falhou. O caminho é atraente, não obrigatório |
| **Documentação e suporte** | Como em qualquer produto |
| **Métricas** | Adoção, satisfação, tempo para o primeiro deploy |

## 3. Team Topologies: o time de plataforma

Do livro *Team Topologies* (verifique a edição atual):

| Tipo de time | Papel |
|---|---|
| **Stream-aligned** | Entrega valor de negócio direto (ex.: time de PCP) |
| **Platform** | Oferece serviços internos que **reduzem a carga** dos stream-aligned |
| **Enabling** | Ensina e apoia (ex.: especialista em segurança que acompanha por um tempo) |
| **Complicated-subsystem** | Cuida de parte muito especializada (ex.: motor de geometria 3D) |

| Modo de interação | Quando |
|---|---|
| **Colaboração** | Descobrir algo novo juntos (temporário) |
| **X-as-a-Service** | Plataforma estável, consumida sem conversa (o objetivo) |
| **Facilitação** | Enabling ajuda a adotar |

## 4. Golden paths (caminhos pavimentados)

Um golden path é **a forma mais fácil de fazer a coisa certa**. Exemplo "criar um serviço novo":

```mermaid
flowchart LR
    A[Dev escolhe<br/>template no portal] --> B[Repositório criado<br/>com código-base]
    B --> C[Pipeline CI/CD<br/>pronto]
    C --> D[Observabilidade<br/>e logs ligados]
    D --> E[Segurança: SBOM,<br/>varredura, políticas]
    E --> F[Registrado no<br/>catálogo]
    F --> G[Primeiro deploy<br/>em homologação]
```

Boas características:
- **Opcional e atraente:** quem sair do caminho pode, mas assume o custo (suporte, segurança).
- **Opinativo:** poucas escolhas (uma linguagem principal, um padrão de logs).
- **Evolui** com feedback.

| Golden path típico | O que entrega |
|---|---|
| Novo serviço web/API | Repositório, Dockerfile, pipeline, logs estruturados, health checks |
| Novo banco | Instância provisionada, backup e credenciais por segredo |
| Novo ambiente de preview | Ambiente temporário por PR (ver OPS-19) |
| Job agendado | Template com alertas e retry |

## 5. Backstage (conceito e custo)

**O que é:** um **portal de desenvolvedor** com plugins. Pontos principais:

| Recurso | Para quê |
|---|---|
| **Software Catalog** | Inventário de sistemas, donos, dependências, links (pipeline, painel, runbook) |
| **Software Templates (scaffolder)** | Cria projetos a partir de modelos (golden paths) |
| **TechDocs** | Documentação "docs como código", publicada no portal |
| **Plugins** | Integrações (CI, Kubernetes, incidentes, custos) |

### Exemplo de `catalog-info.yaml` (fica no repositório de cada sistema)

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: pcp-api                      # nome único do componente
  description: API do planejamento e controle da produção
  annotations:
    github.com/project-slug: empresa/pcp-api   # liga ao repositório
    backstage.io/techdocs-ref: dir:.            # docs ficam no próprio repo
  tags: [producao, tier-1]
spec:
  type: service
  lifecycle: production              # experimental | production | deprecated
  owner: time-pcp                    # DONO claro (ownership)
  system: fluxo-producao             # agrupa componentes do mesmo sistema
  dependsOn:
    - resource:banco-pcp             # dependência declarada
  providesApis:
    - api-pcp-v1
```

**Custo de operar (seja honesto):** Backstage é um **framework** que você monta, hospeda e atualiza (TypeScript/React). Exige gente dedicada. Em empresas pequenas, pode custar mais do que entrega.

### Alternativas (conceito; avalie na documentação atual)

| Opção | Ideia |
|---|---|
| **Backstage** | Flexível e aberto, mas exige engenharia |
| **Port / Cortex / OpsLevel** | Portais prontos (SaaS), menos esforço, custo recorrente e menos flexibilidade |
| **README + planilha + repositório de templates** | Plataforma "pobre" que já resolve muito em time pequeno |

## 6. Self-service: o que automatizar primeiro

| Prioridade | Autoatendimento | Ganho |
|---|---|---|
| 1 | Criar repositório + pipeline a partir de template | Remove dias de configuração |
| 2 | Criar ambiente de homologação | Remove fila de infraestrutura |
| 3 | Provisionar banco/fila com backup configurado | Evita configuração insegura |
| 4 | Catálogo com dono e runbook | Reduz "quem cuida disso?" |
| 5 | Ambiente efêmero por PR (OPS-19) | Revisão mais rica |

Regra: automatize o que gera **fila** e **erro repetido**.

## 7. DevEx: medir a experiência de desenvolver

| Métrica | O que mostra |
|---|---|
| **Tempo de onboarding** (primeiro commit em produção) | Fricção para novos devs |
| **Tempo de build e de pipeline** | Espera improdutiva |
| **Lead time** e **frequência de deploy** (DORA) | Fluxo de entrega |
| **Carga cognitiva percebida** (pesquisa curta trimestral) | Confusão e excesso de ferramentas |
| **Tempo "preso" esperando outra equipe** | Gargalos |
| **Satisfação (NPS interno)** | Percepção real |

Referências conceituais para estudar: framework **SPACE** e o **DevEx framework** (fluxo, carga cognitiva, ciclo de feedback). Use poucas métricas e **nunca** para ranquear pessoas.

## 8. Quando NÃO montar uma plataforma

| Situação | Melhor caminho |
|---|---|
| 1 a 2 times, poucos sistemas | **PaaS** ou templates simples |
| Ninguém dedicado à plataforma | Não monte; use produto pronto |
| Dores ainda não conhecidas | Entreviste antes; construa depois |
| Plataforma "porque o Spotify tem" | Resista |

### Plataforma mínima viável (5 itens)

1. **Repositório de templates** (um serviço padrão com Dockerfile e pipeline).
2. **Pipeline padrão** reutilizável (build, teste, varredura, SBOM, deploy).
3. **Logs estruturados e painel padrão** (OPS-10).
4. **Catálogo simples** (planilha ou arquivo no repositório) com **dono** de cada sistema.
5. **Runbook de 1 página** por sistema crítico.

## 9. Medir sucesso da plataforma

| Indicador | Meta saudável |
|---|---|
| **Adoção voluntária** do golden path | Crescente sem imposição |
| **Tempo até o primeiro deploy** de um serviço novo | Cai de dias para horas |
| **Satisfação dos devs** | Estável ou subindo |
| **Chamados ao time de plataforma** | Cai (self-service funciona) |
| **Incidentes por configuração** | Cai |

## 10. Anti-padrões

| Anti-padrão | Sintoma | Correção |
|---|---|---|
| **Torre de marfim** | Plataforma construída sem ouvir os devs | Entrevistas e roadmap compartilhado |
| **Obrigatoriedade sem valor** | Todos forçados a usar algo ruim | Torne o caminho **melhor**, não só mandatório |
| **Plataforma gigante cedo demais** | Meses sem entrega visível | Comece pelo item mais doloroso |
| **Ticket-ops disfarçado** | "Self-service" que exige abrir chamado | Automatize de ponta a ponta |
| **Esquecer a manutenção** | Plataforma desatualiza e vira legado | Orçamento fixo para evoluir |

## 11. Plano de 90 dias (empresa pequena)

| Período | Entregas |
|---|---|
| **Dias 1-30** | Entrevistar devs e operação; listar as 5 maiores dores; escolher **uma** (ex.: criar serviço novo) |
| **Dias 31-60** | Template de serviço + pipeline padrão + painel padrão; usar em **um** sistema real |
| **Dias 61-90** | Catálogo simples com donos; métricas de tempo até o primeiro deploy; pesquisa de satisfação; decidir se avança para um portal (Backstage ou SaaS) |

## Erros comuns

- Começar pela ferramenta (portal) antes das dores.
- Medir a plataforma por quantidade de funcionalidades, não pela **adoção**.
- Esquecer que o time de plataforma também precisa de **produto, suporte e documentação**.
- Copiar a plataforma de uma gigante de tecnologia.

## Exercícios

1. Entreviste 2 colegas e liste as 5 maiores fricções do dia a dia de desenvolvimento.
2. Desenhe o golden path para "criar um novo módulo no monolito" em 6 passos.
3. Escreva o `catalog-info.yaml` de um sistema seu (inclua owner e dependências).
4. Defina 3 métricas de DevEx e como você as coletaria.
5. Argumente, para uma diretoria, por que **não** montar Backstage agora (e qual plataforma mínima montar).

## Para memorizar

- Plataforma = produto interno de autoatendimento; o cliente é o dev.
- Golden path: o caminho certo precisa ser o mais fácil, e opcional.
- Backstage é poderoso e **caro de operar**; comece pela plataforma mínima.
- Meça adoção, tempo até o primeiro deploy e satisfação.

## Aplicação ao cenário industrial (hipótese)

- Com 4 a 6 sistemas (comercial, engenharia, PCP, logística, app mobile), o ganho está em **padronizar**: um template de serviço, um pipeline e um painel padrão evitam que cada sistema nasça diferente.
- O **catálogo com dono** responde "quem cuida do PCP?" e "do que a expedição depende?", útil também no chão de fábrica durante incidentes (OPS-10).
- Para um time pequeno, a **plataforma mínima viável** (seção 8) é suficiente; Backstage fica para quando houver mais times.
- Ambientes de homologação por pedido de engenharia ou por PR ajudam validar integração comercial↔engenharia sem tocar produção (OPS-19).
- Hipótese a validar: quantos times e devs existem hoje? Se forem menos de 10, evite portal.

Próximo: OPS-19 · GitOps (Argo CD) e ambientes efêmeros
