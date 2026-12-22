# SIS-12 · ATAM: análise profunda de trade-offs arquiteturais

> **Resumo:** o ATAM (*Architecture Tradeoff Analysis Method*) é um método estruturado para **avaliar uma arquitetura contra os atributos de qualidade que importam**, achando **riscos, pontos de sensibilidade e trade-offs** antes de gastar meses construindo. É o "exame pré-operatório" da arquitetura. Este estudo ensina o método completo e uma versão leve de 1 dia que você consegue facilitar na sua empresa.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-01, SIS-02 e SIS-03.

## Glossário

| Termo | Em português claro |
|---|---|
| **ATAM** | Método de avaliação de arquitetura focado em qualidade e trade-offs (criado no SEI/Carnegie Mellon) |
| **Driver de negócio** | Objetivo do negócio que pressiona a arquitetura (ex.: "lançar em 6 meses") |
| **Cenário de qualidade** | Frase testável: estímulo + ambiente + resposta + medida (ver SIS-02) |
| **Utility tree** | Árvore que parte de "utilidade" e chega em cenários priorizados |
| **Abordagem arquitetural** | Decisão/padrão que tenta satisfazer um cenário (ex.: "fila + retry") |
| **Risco** | Decisão que pode causar problema no futuro |
| **Não-risco** | Decisão que foi analisada e é segura para o cenário |
| **Ponto de sensibilidade** | Parâmetro/decisão que afeta **uma** característica (ex.: tamanho do pool de conexões) |
| **Ponto de trade-off** | Decisão que afeta **duas ou mais** características em sentido oposto |

## 1. Para que serve (e quando usar)

**Analogia do exame pré-operatório:** antes da cirurgia, o médico não opera para "ver o que acontece". Pede exames, lista riscos e combina o plano. O ATAM faz isso com a arquitetura.

| Use quando | Não vale quando |
|---|---|
| Decisão cara e difícil de reverter (banco, estilo, nuvem) | Mudança pequena e reversível |
| Há desacordo no time sobre a arquitetura | Protótipo descartável |
| Sistema crítico (dinheiro, saúde, produção parada) | Ninguém do negócio pode participar |
| Antes de um grande investimento ou migração | A arquitetura ainda nem foi desenhada |

## 2. Os 9 passos do ATAM

O método clássico tem 9 passos, divididos em fases.

| # | Passo | O que se faz | Saída |
|---|---|---|---|
| 1 | **Apresentar o ATAM** | Explicar o método e as regras | Alinhamento |
| 2 | **Apresentar os drivers de negócio** | Negócio expõe objetivos, restrições, prazos | Lista de drivers |
| 3 | **Apresentar a arquitetura** | Arquiteto mostra visões (C4, SIS-09) e decisões | Diagramas e ADRs |
| 4 | **Identificar abordagens arquiteturais** | Listar padrões e táticas usados | Catálogo de abordagens |
| 5 | **Gerar a utility tree** | Característica → refinamento → cenários, com prioridade | Árvore priorizada |
| 6 | **Analisar as abordagens** | Para cada cenário alto, perguntar "como a arquitetura responde?" | Riscos, não-riscos, sensibilidades, trade-offs |
| 7 | **Brainstorm e priorização de cenários** | Stakeholders propõem mais cenários e votam | Cenários adicionais |
| 8 | **Analisar as abordagens (de novo)** | Repetir passo 6 com os cenários novos | Mais achados |
| 9 | **Apresentar os resultados** | Consolidar e devolver ao grupo | Relatório final |

> Fase 1 = passos 1 a 6 (arquiteto + líderes). Fase 2 = passos 7 a 9 (com mais stakeholders).

## 3. Utility tree (o passo mais útil)

Parte da "utilidade" geral, abre em características, depois em **cenários** e prioriza cada um com **(Importância para o negócio, Dificuldade técnica)**, usando A/M/B (Alta/Média/Baixa).

```mermaid
flowchart LR
    U["Utilidade do sistema de pagamentos"] --> C1["Consistência"]
    U --> C2["Disponibilidade"]
    U --> C3["Segurança"]
    C1 --> S1["Duas transferências simultâneas na mesma conta: saldo nunca negativo (A, A)"]
    C2 --> S2["Falha de uma zona: retoma em até 5 min sem perder transações (A, M)"]
    C3 --> S3["Token roubado não permite transferir acima de R$ 1.000,00 sem MFA (M, M)"]
```

**Regra:** analise primeiro os cenários **(A, A)**: alta importância para o negócio e alta dificuldade. É lá que mora o risco.

## 4. Como analisar um cenário (passo 6)

Para cada cenário prioritário, pergunte nesta ordem:

1. Qual **abordagem** da arquitetura responde a este cenário?
2. Que **suposições** ela faz?
3. O que acontece se uma suposição falhar? → **risco**
4. Qual parâmetro, se mudar, muda a qualidade? → **ponto de sensibilidade**
5. Essa decisão ajuda uma característica e **prejudica outra**? → **ponto de trade-off**
6. Está bem coberta? → **não-risco**

### Exemplo de análise (fintech)

| Item | Descrição |
|---|---|
| **Cenário** | 500 transferências/s em pico, com p95 < 300 ms e saldo sempre consistente |
| **Abordagem** | Banco relacional com transação e bloqueio por linha (ver SIS-06) |
| **Não-risco** | ACID garante o saldo correto em operação normal |
| **Sensibilidade** | Duração do lock por transação afeta a vazão |
| **Trade-off** | Consistência forte ↑ vs. vazão/latência em contas muito movimentadas ↓ |
| **Risco** | Contas "quentes" (ex.: conta de arrecadação) viram gargalo |
| **Mitigação** | Particionar saldo em sub-contas ou fila serializada por conta |

## 5. Mini-ATAM de 1 dia (versão leve)

Para times pequenos, sem consultoria externa.

| Horário | Atividade | Quem |
|---|---|---|
| 09:00 | Drivers de negócio (30 min) | Produto/negócio |
| 09:30 | Apresentação da arquitetura com C4 (45 min) | Arquiteto/tech lead |
| 10:15 | Utility tree em post-its (60 min) | Todos |
| 11:15 | Votação: 10 cenários (A, A) (15 min) | Todos |
| 13:00 | Análise dos 4-5 cenários top (2h) | Arquiteto + devs seniores |
| 15:00 | Brainstorm de cenários extras (30 min) | Todos |
| 15:30 | Consolidação de riscos e trade-offs (45 min) | Facilitador |
| 16:15 | Plano de ação e donos (30 min) | Todos |

**Papéis:** facilitador (não é o arquiteto), escriba, arquiteto, 1-2 pessoas de negócio, 2-3 devs.

## 6. Template de relatório

```markdown
# Avaliação ATAM: <sistema>
Data: DD/MM/AAAA · Facilitador: <papel> · Participantes: <papéis>

## 1. Drivers de negócio
- ...

## 2. Arquitetura avaliada
Link para diagramas C4 e ADRs.

## 3. Utility tree (cenários priorizados)
| Característica | Cenário | Importância | Dificuldade |
|---|---|---|---|

## 4. Achados
### Riscos
| ID | Descrição | Cenário afetado | Severidade | Mitigação | Dono |
### Pontos de sensibilidade
### Pontos de trade-off
### Não-riscos

## 5. Temas de risco
Agrupe riscos por causa comum (ex.: "falta de estratégia de contas quentes").

## 6. Plano de ação
| Ação | Dono | Prazo | ADR a criar |
```

## 7. Ligação com SIS-02 e SIS-03

- **SIS-02** fornece os **cenários de qualidade** (estímulo, ambiente, resposta, medida) que alimentam a utility tree.
- **SIS-03** recebe a saída: cada **trade-off aceito** vira um **ADR**, e cada **risco** ganha um dono e um gatilho de revisão.
- O **ATAM** não decide por você: ele **expõe** o que está em jogo para que a decisão seja consciente.

## 8. Erros comuns

| Erro | Efeito |
|---|---|
| Arquiteto facilitando a própria avaliação | Viés, defensividade |
| Negócio ausente | Cenários sem prioridade real |
| Cenários vagos ("rápido") | Nada a testar |
| Lista de riscos sem dono e sem prazo | Relatório vira enfeite |
| Tratar ATAM como aprovação/reprovação | Ele serve para **revelar**, não para julgar |
| Fazer só uma vez | Reavalie quando o contexto mudar |

## Exercícios

1. Monte uma utility tree com 3 características e 2 cenários cada para uma medtech de telemedicina. Marque (Importância, Dificuldade).
2. Para o cenário "pico de 5.000 teleconsultas simultâneas na campanha de vacinação", escreva abordagem, risco, sensibilidade e trade-off.
3. Diferencie ponto de **sensibilidade** de ponto de **trade-off** com um exemplo seu.
4. Planeje um mini-ATAM para um módulo do seu trabalho: papéis, agenda e 5 cenários candidatos.
5. Transforme dois trade-offs do exemplo da seção 4 em ADRs de 5 linhas (modelo em SIS-03).

## Para memorizar

- ATAM = **expor riscos e trade-offs** contra cenários de qualidade priorizados.
- Utility tree: característica → cenário → prioridade (Importância × Dificuldade).
- **Risco** é o que pode dar errado; **sensibilidade** afeta uma característica; **trade-off** afeta duas em oposição.
- Todo trade-off aceito vira ADR; todo risco ganha dono.
- Para time pequeno, faça o **mini-ATAM de 1 dia**.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar com o negócio: o fluxo comercial → engenharia 2D/3D → PCP → logística/expedição tem cenários (A, A) naturais.

| Cenário (hipótese) | Característica | Pergunta do ATAM |
|---|---|---|
| Pedido alterado depois de liberado para a engenharia | Consistência | Como o PCP descobre e reprograma sem perder a ordem em curso? |
| Fábrica sem internet por 2h | Disponibilidade | O que funciona offline? Qual a perda aceitável? |
| Projeto CAD de 500 MB revisado 5 vezes | Desempenho/armazenamento | Qual versão foi produzida? O sistema prova isso? |
| Liberação sem validação da engenharia | Segurança/auditoria | Quem pode forçar e como fica registrado? |

Use o **mini-ATAM** (seção 5) com gerência comercial, engenharia, PCP e logística na sala, e leve os trade-offs aceitos ao SIS-03 (ADR).

Próximo: SIS-13 · C4 como código com Structurizr
