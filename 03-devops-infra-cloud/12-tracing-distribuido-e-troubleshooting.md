# OPS-12 · Tracing distribuído e troubleshooting cirúrgico

> **Resumo:** quando um pedido "demora" ou "some" no meio de vários sistemas, **adivinhar** custa horas. O rastreamento distribuído mostra o caminho exato e o tempo gasto em cada trecho. Combinado a métricas e logs correlacionados, ele permite um método de diagnóstico **cirúrgico**: do sintoma à causa em poucos passos, com evidência.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-11 (OpenTelemetry) e OPS-10 (pilares de observabilidade). Ajuda ter lido SIS-07.

## Glossário

| Termo | Em português claro |
|---|---|
| **Trace** | Registro de **uma** requisição passando por vários serviços |
| **Span** | Um trecho do trace, com início, fim e atributos |
| **Parent/child** | Relação de causalidade: o span filho aconteceu **dentro** do pai |
| **Caminho crítico** | Sequência de spans que determina o tempo total |
| **Exemplar** | Ponto de uma métrica que aponta para um trace de exemplo |
| **TraceQL** | Linguagem de consulta de traces do Grafana Tempo |
| **RED** | Rate (taxa), Errors (erros), Duration (duração): para serviços |
| **USE** | Utilization, Saturation, Errors: para recursos (CPU, disco, fila) |
| **Link (de span)** | Ligação entre spans de traces diferentes (ex.: job assíncrono) |
| **Retry storm** | Tempestade de retentativas que piora a falha |

## 1. O que é rastreamento distribuído

**Analogia da encomenda rastreada:** cada centro de distribuição registra "chegou às 10h12, saiu às 10h40". Se a encomenda atrasa, você olha o rastreio e vê **onde** ela parou. O trace é o rastreio da requisição.

```mermaid
flowchart LR
    U[App do vendedor] --> API[API Pedidos]
    API --> VAL[Validação]
    VAL --> ENG[Engenharia]
    API --> DB[(Banco)]
    API --> FILA[[Fila de eventos]]
    FILA --> PCP[PCP worker]
```

Cada seta vira um **span**; a árvore completa é o **trace**. Sem ele, você olha 5 sistemas separados e tenta casar horários na mão.

## 2. Jaeger e Grafana Tempo

| | Jaeger | Grafana Tempo |
|---|---|---|
| Origem | Projeto CNCF, pioneiro em tracing | Grafana Labs, focado em escala e custo |
| Armazenamento | Elasticsearch/OpenSearch, Cassandra (conforme versão) ou memória | **Armazenamento de objetos** (S3 etc.), barato e simples |
| Busca | Por serviço, operação, tag, duração | Por `trace_id`, e por atributos com **TraceQL** |
| Integração | Interface própria | Integra com Grafana, Loki e Prometheus (exemplars) |
| Quando preferir | Quer uma UI de traces pronta e simples | Já usa Grafana e quer custo baixo em volume alto |

Versões e recursos (inclusive a UI do Jaeger e a sintaxe do TraceQL) **mudam com frequência**: confirme na documentação oficial.

```text
// Exemplo conceitual de TraceQL: traces da API de pedidos com erro e mais de 2 s.
{ resource.service.name = "api-pedidos" && status = error && duration > 2s }
```

## 3. Como ler um trace

Um trace costuma ser exibido como **gráfico de Gantt** (barras no tempo).

```text
api-pedidos  POST /pedidos            |==================================| 1.82 s
 ├─ validacao  validar_pedido         |  |=======|                         0.35 s
 │   └─ engenharia  GET /projeto/123  |  |=====|                           0.28 s
 ├─ db  INSERT pedido                 |           |==|                      0.04 s
 └─ db  SELECT estoque x 120          |              |==============|      1.20 s   ← suspeito
```

| Passo | O que olhar |
|---|---|
| 1. **Raiz** | Tempo total e status |
| 2. **Barra mais longa** | Onde o tempo foi gasto |
| 3. **Sequência × paralelo** | Chamadas em série que poderiam ser paralelas |
| 4. **Muitas barras iguais** | Repetição: sinal de **N+1** |
| 5. **Lacunas** | Tempo "perdido" entre spans: fila interna, GC, espera de conexão |
| 6. **Atributos e eventos** | Consulta, parâmetros (sem dado pessoal), exceções |

**Caminho crítico:** só otimizar spans que estão nele reduz o tempo total. Otimizar um span que roda em paralelo a outro mais longo não muda nada.

## 4. Correlação: métricas + logs + traces

| Direção | Mecanismo |
|---|---|
| **Métrica → trace** | **Exemplars**: um ponto do histograma de latência aponta para um `trace_id` de exemplo |
| **Trace → log** | Filtrar logs pelo `trace_id`/`span_id` do span (OPS-11, seção 8) |
| **Log → trace** | Campo `trace_id` do log vira link para o trace |
| **Trace → métrica** | Atributos como serviço/rota levam ao dashboard do serviço |

Fluxo ideal no Grafana: **alerta de latência → painel → exemplar → trace → log do span culpado**, em poucos cliques.

## 5. Método de troubleshooting cirúrgico

```mermaid
flowchart TD
    S[1. Sintoma<br/>o que o usuário vê?] --> M[2. Métricas RED/USE<br/>qual serviço/recurso?]
    M --> T[3. Trace lento/com erro<br/>onde no caminho?]
    T --> L[4. Log do span<br/>qual é a causa?]
    L --> H[5. Hipótese<br/>explica TODA a evidência?]
    H --> C[6. Confirmação<br/>reproduzir/testar]
    C --> F[7. Correção + prevenção<br/>runbook, alerta, teste]
```

| Passo | Pergunta | Evidência |
|---|---|---|
| 1. Sintoma | O que, desde quando, quem é afetado? | Relato, alertas, horário de início |
| 2. RED/USE | A taxa, os erros ou a duração mudaram? Que recurso está saturado? | Dashboards |
| 3. Trace | Em qual span o tempo/erro se concentra? | Traces lentos e de erro |
| 4. Log | Qual a mensagem/erro naquele span? | Logs por `trace_id` |
| 5. Hipótese | A causa explica **todos** os sintomas? | Linha do tempo coerente |
| 6. Confirmação | Se eu corrigir/reproduzir, o sintoma muda? | Teste controlado |
| 7. Prevenção | Como evitar/descobrir mais cedo? | Alerta, teste, runbook |

**Regras:** correlacione com **mudanças recentes** (deploy, configuração, volume); mude **uma coisa por vez**; registre a linha do tempo.

## 6. Três casos narrados

### Caso 1 · Latência alta na API de pedidos

**Sintoma:** vendedores relatam que salvar pedido leva 8 s desde as 14h.

| Passo | Evidência encontrada |
|---|---|
| RED | Duração p95 de `POST /pedidos` subiu de 400 ms para 7,5 s às 14h02; taxa e erros estáveis |
| Mudança recente | Deploy às 14h00 (versão 2.14) |
| Trace | 120 spans `SELECT estoque` em série dentro de `POST /pedidos` (≈ 1,2 s cada bloco) |
| Log do span | A consulta roda **uma vez por item do pedido** |
| Hipótese | Padrão **N+1** introduzido no deploy: uma consulta por item em vez de uma só |
| Confirmação | Em homologação, pedido com 120 itens reproduz o tempo; versão anterior fazia 1 consulta |
| Ação | Rollback imediato (OPS-09); correção com consulta em lote; teste de desempenho no CI; alerta de p95 |

### Caso 2 · Fila acumulando

**Sintoma:** ordens de produção demoram horas para aparecer no PCP.

| Passo | Evidência encontrada |
|---|---|
| USE | Tamanho da fila crescendo; consumidores com CPU baixa (**não** saturados) |
| Métricas de consumo | Taxa de consumo caiu; muitas mensagens reentregues |
| Trace do consumidor | Span `chamar_engenharia` leva 30 s e termina em timeout; a mensagem volta à fila |
| Log | `timeout ao consultar API de engenharia` em rajadas |
| Hipótese | A engenharia ficou lenta e os consumidores bloqueiam esperando; reentregas multiplicam a carga |
| Ação | Timeout menor + backoff com *jitter* + limite de concorrência; **DLQ** para mensagens que falham repetidamente (SIS-19); alerta de idade da fila |

### Caso 3 · Erro intermitente em integração externa

**Sintoma:** 2% das emissões de nota/etiqueta falham, sem padrão aparente.

| Passo | Evidência encontrada |
|---|---|
| RED | Erros 502 do provedor, em rajadas de ~30 s a cada ~10 min |
| Trace | Spans `POST provedor/etiquetas` com erro **depois de 3 tentativas**; tentativas imediatas, sem espera |
| Log | `ECONNRESET` ao reaproveitar conexão ociosa |
| Hipótese | Conexões keep-alive reaproveitadas após o provedor fechá-las; sem backoff, as retentativas batem no mesmo problema |
| Ação | Reduzir o tempo de keep-alive do cliente, retry com backoff e jitter, **idempotência** na emissão (SIS-07), circuit breaker (SIS-16); abrir chamado ao provedor com os `trace_id` como prova |

## 7. Padrões de problema que o trace revela

| Padrão | Como aparece | Remédio |
|---|---|---|
| **N+1** | Dezenas/centenas de spans iguais em série | Consulta em lote, `JOIN`, cache |
| **Timeouts em cascata** | Cada serviço espera o de baixo; todos estouram juntos | Timeouts **decrescentes** ao longo da cadeia; circuit breaker |
| **Retry storm** | Falha → todos repetem ao mesmo tempo → piora | Backoff exponencial com jitter; limite de retentativas |
| **Lock contention** | Span de banco longo, sem uso de CPU; esperas por lock | Reduzir transações longas; ordem consistente de acesso |
| **Chamadas em série** | Spans sequenciais independentes | Paralelizar o que for independente |
| **Gargalo de pool** | Lacunas antes do span de banco | Dimensionar pool; reduzir tempo por conexão |

## 8. Mensageria e jobs assíncronos

Em fluxo assíncrono, o consumidor roda **depois**, às vezes em outro trace.

| Situação | Como conectar |
|---|---|
| Consumir uma mensagem de forma contínua | Extrair o contexto da mensagem: **mesmo trace**, span filho |
| Processar um lote de N mensagens | Um span de processamento com **links** para os traces de origem |
| Job agendado derivado de uma requisição | Guardar o contexto e usar **link** |

O tempo na fila aparece como **lacuna** entre o span do produtor e o do consumidor: ela mede a "espera" do pedido, um ótimo SLI (OPS-13).

## 9. Amostragem para troubleshooting

| Situação | Ajuste |
|---|---|
| Investigando um problema ativo | Aumente temporariamente a amostragem do serviço (ou tail sampling por erro/latência) |
| Reprodução em homologação | 100% |
| Produção estável | Política padrão (OPS-11, seção 9); **100% de erros e lentos** |
| Cliente específico (atenção a LGPD) | Amostragem por identificador **interno**, não por dado pessoal |

## 10. Profiling contínuo (resumo)

Quando o trace mostra que o tempo está **dentro** de um serviço (CPU), use *profiling* contínuo (flame graphs; ferramentas como Pyroscope/Parca, ou profilers do próprio runtime). O trace diz **qual** span; o profile diz **qual função**.

## 11. Runbooks e post-mortem ligados a traces

| Artefato | Como usar os traces |
|---|---|
| **Runbook** | Passo "abra o dashboard X, filtre por Y, ache um trace com erro"; links prontos |
| **Alerta** | Mensagem com link direto para a consulta de traces do período |
| **Post-mortem sem culpa** | Anexar traces-exemplo, linha do tempo e **o que a observabilidade não mostrou** (lacuna a corrigir) |
| **Ação preventiva** | Teste, alerta ou mudança de arquitetura com dono e prazo |

```markdown
# Post-mortem: lentidão no salvamento de pedidos (DD/MM/AAAA)
- Impacto: ~40 vendedores, 14h02-14h40, p95 de 7,5 s.
- Linha do tempo: 14h00 deploy 2.14 → 14h02 alerta de latência → 14h25 trace aponta N+1 → 14h38 rollback.
- Causa raiz: consulta por item introduzida na versão 2.14; sem teste de desempenho com pedido grande.
- O que funcionou: alerta rápido, trace claro.
- O que falhou: sem teste de carga no CI; rollback demorou a ser decidido.
- Ações: teste de desempenho no pipeline (dono: X, prazo: DD/MM/AAAA); alerta de p95 por rota.
```

## Erros comuns

- Olhar logs de cada serviço isoladamente, sem `trace_id`.
- Só olhar a média (esconde o p95/p99).
- Mudar várias coisas ao mesmo tempo durante o incidente.
- Hipótese que explica só parte da evidência.
- Traces sem propagação em filas: o diagnóstico para "na fila".
- Post-mortem que procura culpado em vez de lacuna de sistema.

## Exercícios

1. Dado um trace com 80 spans `SELECT` em série e um span pai de 3 s, qual é a hipótese e a correção?
2. No caso 2, desenhe como seria o trace com **links** entre produtor e consumidor.
3. Escreva uma consulta TraceQL (conceitual) para achar traces do PCP com erro e duração > 5 s.
4. Monte um runbook de 6 passos para "pedido não chega ao PCP".
5. Faça um post-mortem fictício do caso 3 com 3 ações preventivas.

## Para memorizar

- Trace = rastreio da requisição; **caminho crítico** manda no tempo total.
- Método: **sintoma → RED/USE → trace → log → hipótese → confirmação → prevenção**.
- Correlacione com **mudanças recentes**; mude uma coisa por vez.
- Padrões clássicos: N+1, cascata de timeouts, retry storm, lock.
- Post-mortem sem culpa; corrija a **lacuna do sistema**.

## Aplicação ao cenário industrial (hipótese)

- Aplique o método à jornada **comercial → validação → PCP → expedição**: "o pedido aprovado às 9h não virou ordem às 11h" vira um trace/consulta, não uma caça em quatro sistemas.
- A **fila** entre sistemas (SIS-19) é o ponto de espera típico: meça a **idade da mensagem** e use links entre spans.
- Integrações externas (transportadora, etiquetas, nota fiscal) são candidatas ao caso 3: retry com idempotência e circuit breaker (SIS-07, SIS-16).
- No chão de fábrica, a lentidão pode ser **rede** (OPS-15): confirme com métricas de rede antes de culpar o código. Ajuste tudo com dados reais da Comber.

Próximo: OPS-13 · Métricas, APM, SLO e burn rate
