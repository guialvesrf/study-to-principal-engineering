# OPS-13 · Métricas, dashboards, APM, SLO e burn rate

> **Resumo:** métricas são o **painel do carro**: baratas, rápidas e boas para avisar que algo está errado. Este estudo ensina a medir com Prometheus, montar dashboards úteis no Grafana, enxergar a **experiência do usuário** (APM), definir **SLIs, SLOs e orçamento de erro** de forma realista, criar **alertas por burn rate** (menos ruído, mais sinal) e controlar o **custo** da observabilidade.

**Tempo estimado:** 3h · **Pré-requisito:** OPS-10 (pilares e SLO em visão geral) e OPS-11 (telemetria). Ajuda ter lido OPS-12.

## Glossário

| Termo | Em português claro |
|---|---|
| **Prometheus** | Banco de séries temporais que **coleta (pull)** métricas dos serviços |
| **Counter** | Número que só **sobe** (requisições totais) |
| **Gauge** | Número que **sobe e desce** (itens na fila, memória em uso) |
| **Histogram** | Distribuição de valores em faixas (latência por faixa) |
| **PromQL** | Linguagem de consulta do Prometheus |
| **Apdex** | Nota de satisfação baseada em tempo de resposta (0 a 1) |
| **RUM** | Real User Monitoring: medir no navegador/app do usuário real |
| **Monitoramento sintético** | Robô que executa uma jornada de tempos em tempos |
| **Orçamento de erro** | Quanto de falha o SLO tolera no período |
| **Burn rate** | Velocidade com que o orçamento de erro está sendo gasto |

## 1. Métricas com Prometheus

**Analogia do hidrômetro:** o medidor de água só acumula (counter); a caixa-d'água mostra o nível agora (gauge). Para saber a **vazão**, você compara o medidor em dois instantes (a função `rate`).

| Tipo | Exemplo | Use para |
|---|---|---|
| **Counter** | `http_requests_total` | Contagens (pedidos, erros); consulte com `rate()` |
| **Gauge** | `fila_mensagens_pendentes` | Estado atual |
| **Histogram** | `http_request_duration_seconds` | Latência e percentis (p95/p99) |
| **Summary** | Percentis calculados no cliente | Menos usado (não agrega entre instâncias) |

**Modelo pull:** o Prometheus **busca** as métricas em `/metrics` de cada serviço, em intervalos fixos. Vantagem: simples de operar e de detectar serviço fora do ar (a coleta falha). Para tarefas curtas (jobs) usa-se um *pushgateway* ou o OTel Collector.

### Rótulos (labels) e cardinalidade

```text
http_requests_total{rota="/pedidos", metodo="POST", status="201"}
```

Cada combinação de rótulos é uma **série**. Rótulos de **poucos valores** (rota, status, centro de trabalho) são ok; **identificadores únicos** (id de pedido, id de usuário) criam milhões de séries e derrubam o custo/desempenho (seção 9).

### Instrumentação em TypeScript (prom-client)

```ts
// metricas.ts: métricas RED de uma API (Rate, Errors, Duration).
import client from "prom-client";

client.collectDefaultMetrics();   // CPU, memória, event loop do Node

// Counter: total de requisições por rota/método/status (poucos valores!).
export const requisicoes = new client.Counter({
  name: "http_requests_total",
  help: "Total de requisições HTTP",
  labelNames: ["rota", "metodo", "status"],
});

// Histogram: duração em segundos; faixas (buckets) escolhidas ao redor do SLO.
export const duracao = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "Duração das requisições HTTP",
  labelNames: ["rota", "metodo"],
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],   // inclua o limite do seu SLO (ex.: 0,5 s)
});

// Middleware Express (esboço): mede cada requisição.
export function medir(req: any, res: any, next: any) {
  const fim = duracao.startTimer({ rota: req.route?.path ?? "desconhecida", metodo: req.method });
  res.on("finish", () => {
    fim();
    requisicoes.inc({ rota: req.route?.path ?? "desconhecida", metodo: req.method, status: String(res.statusCode) });
  });
  next();
}

// Endpoint de coleta (restrinja o acesso por rede/autenticação).
// app.get("/metrics", async (_q, r) => r.type(client.register.contentType).send(await client.register.metrics()));
```

### PromQL essencial

```promql
# Taxa de requisições por segundo (janela de 5 min), por rota
sum by (rota) (rate(http_requests_total[5m]))

# Taxa de erros 5xx em %
100 * sum(rate(http_requests_total{status=~"5.."}[5m]))
    / sum(rate(http_requests_total[5m]))

# Latência p95 a partir do histograma (agregando instâncias)
histogram_quantile(0.95, sum by (le, rota) (rate(http_request_duration_seconds_bucket[5m])))

# Quantas requisições na última hora
sum(increase(http_requests_total[1h]))
```

**Recording rules** pré-calculam consultas caras e dão nomes estáveis (usadas nos alertas da seção 6):

```yaml
groups:
  - name: slo-api-pedidos
    rules:
      - record: slo:erro_ratio:rate5m       # razão de erro em 5 min
        expr: |
          sum(rate(http_requests_total{job="api-pedidos",status=~"5.."}[5m]))
          / sum(rate(http_requests_total{job="api-pedidos"}[5m]))
```

## 2. Grafana e dashboards úteis

| Princípio | Prática |
|---|---|
| **Responda uma pergunta por painel** | "A API está saudável agora?" |
| **RED para serviços** | Rate, Errors, Duration |
| **USE para recursos** | Utilização, saturação, erros (CPU, disco, fila, pool) |
| **Golden signals** | Latência, tráfego, erros, saturação (OPS-10) |
| **Por serviço e por jornada** | Dashboard técnico por serviço + dashboard do **fluxo** (pedido → expedição) |
| **Variáveis** | Ambiente, serviço, versão; evita dezenas de cópias |
| **Dashboard como código** | JSON/Jsonnet/Terraform versionado e revisado (OPS-08) |
| **Evite o dashboard-museu** | 40 gráficos que ninguém olha; remova o que não ajuda a decidir |

Estrutura sugerida (de cima para baixo): **estado geral e SLO → RED → dependências → recursos → detalhes**. Anote no gráfico os **deploys** (anotações), para correlacionar mudança e comportamento (OPS-12).

## 3. APM e experiência do usuário

APM (Application Performance Monitoring) liga a **performance técnica** à **experiência real**.

| Técnica | O que mede | Exemplo |
|---|---|---|
| **APM de servidor** | Latência, erros e gargalos por transação | Traces + métricas (OPS-11, OPS-12) |
| **RUM** | O que o usuário realmente sente | Tempo de carregamento no navegador/app, erros de JavaScript |
| **Sintético** | Jornada executada por robô de minuto em minuto | "Login → criar pedido → consultar status" |
| **Apdex** | Satisfação por faixa de tempo | Satisfeito ≤ T; tolerável ≤ 4T; frustrado > 4T |
| **Core Web Vitals** (web) | Carregamento (LCP), responsividade (INP) e estabilidade visual (CLS) | Metas definidas pelo Google; **verifique os valores atuais** |

**Jornadas críticas:** liste as 3 a 5 ações sem as quais o negócio para (ex.: "vendedor salva pedido", "engenharia libera projeto", "PCP libera ordem", "expedição emite etiqueta") e dê a cada uma um SLI.

## 4. SLI, SLO e orçamento de erro, aprofundados

### Escolha do SLI por tipo de serviço

| Tipo | SLI típico | Fórmula |
|---|---|---|
| **API / serviço web** | Disponibilidade e latência | requisições boas ÷ requisições válidas; % abaixo de X ms |
| **Fila / processamento assíncrono** | Frescor e vazão | % de mensagens processadas em < N min |
| **Pipeline de dados / batch** | Frescor e correção | idade do dado; % de execuções bem-sucedidas |
| **Armazenamento** | Durabilidade e disponibilidade | % de leituras bem-sucedidas |
| **App mobile** | Estabilidade | % de sessões sem crash |

Um bom SLI mede **o que o usuário percebe** e é um **quociente "bons ÷ válidos"**.

### Metas realistas

| Meta (30 dias) | Falha permitida | Indisponibilidade equivalente |
|---|---|---|
| 99% | 1% | 7 h 12 min |
| 99,5% | 0,5% | 3 h 36 min |
| 99,9% | 0,1% | 43 min 12 s |
| 99,95% | 0,05% | 21 min 36 s |
| 99,99% | 0,01% | 4 min 19 s |

Cada "9" a mais custa **muito** mais (redundância, processo, pessoas). Meça **o nível atual**, converse com o negócio e defina uma meta **um pouco melhor**, nunca "100%". Para sistemas internos de turno único, uma meta **por horário de operação** costuma fazer mais sentido que "24×7".

### Orçamento de erro como ferramenta de decisão

| Situação | Decisão |
|---|---|
| Sobra orçamento | Pode arriscar: mais deploys, experimentos |
| Orçamento acabando | Foco em confiabilidade; reduzir risco de mudança |
| Orçamento esgotado | **Política de congelamento**: só correções de confiabilidade até recuperar |

A política deve ser **acordada antes** com produto e negócio (GES-02), para não virar disputa no meio do incidente.

## 5. Exemplos de SLO

### API de pedidos

| SLI | SLO | Janela |
|---|---|---|
| Disponibilidade: requisições não-5xx ÷ requisições válidas | ≥ 99,9% | 30 dias |
| Latência: requisições < 500 ms ÷ válidas | ≥ 95% (e p99 < 2 s) | 30 dias |

### Fluxo de produção (jornada de ponta a ponta)

| SLI | SLO | Janela |
|---|---|---|
| **Frescor:** pedido aprovado vira ordem no PCP em < 5 min | ≥ 99% | 30 dias |
| **Correção:** ordens sem divergência entre comercial e PCP | ≥ 99,9% | 30 dias |
| **Disponibilidade no turno:** PCP acessível das 6h às 22h | ≥ 99,5% | 30 dias |

### Planilha de definição de SLO (copie)

| Campo | Exemplo |
|---|---|
| Serviço / jornada | API de pedidos |
| Dono | Time do comercial |
| Usuário afetado | Vendedores e engenharia |
| SLI (definição exata) | % de `POST /pedidos` com status < 500 e duração < 500 ms |
| Onde se mede | Métricas do Prometheus, no balanceador |
| SLO e janela | 99,5% em 30 dias |
| Orçamento | 0,5% ≈ 3 h 36 min equivalentes |
| Alertas | Burn rate (seção 6) |
| Política ao esgotar | Congelar mudanças não críticas |
| Revisão | Trimestral |

## 6. Alertas por burn rate

**Analogia do tanque furado:** não importa só quanto vazou, mas **a velocidade**. Se o tanque tem combustível para 30 dias e está vazando de modo a esvaziar em 2 dias, você precisa agir **agora**; se esvaziaria em 20 dias, pode esperar o expediente.

**Burn rate** = (taxa de erro observada) ÷ (taxa de erro permitida pelo SLO). Com SLO de 99,9%, a taxa permitida é 0,1%.

| Burn rate | Significa | Orçamento (30 dias) esgota em |
|---|---|---|
| 1 | Gasto exatamente no ritmo previsto | 30 dias |
| 6 | 6× mais rápido | 5 dias |
| 14,4 | 14,4× mais rápido | ~2 dias |

### Janelas múltiplas (padrão sugerido pelo *SRE Workbook*; verifique o capítulo atual)

| Severidade | Burn rate | Janela longa | Janela curta | Orçamento consumido | Ação |
|---|---|---|---|---|---|
| **Página (urgente)** | 14,4 | 1 h | 5 min | 2% | Acorda quem está de plantão |
| **Página** | 6 | 6 h | 30 min | 5% | Acorda quem está de plantão |
| **Ticket** | 1 | 3 dias | 6 h | 10% | Tratar em horário comercial |

A **janela curta** evita alertar por algo que já se resolveu; a **longa** evita alertar por um pico de segundos.

```yaml
# Regra de alerta Prometheus: burn rate 14,4 (SLO 99,9% => taxa permitida 0,001).
# Pressupõe recording rules slo:erro_ratio:rate1h e slo:erro_ratio:rate5m (seção 1).
groups:
  - name: burn-rate-api-pedidos
    rules:
      - alert: ApiPedidosBurnRateAlto
        expr: |
          slo:erro_ratio:rate1h > (14.4 * 0.001)
          and
          slo:erro_ratio:rate5m > (14.4 * 0.001)
        for: 2m
        labels:
          severity: page            # roteia para o plantão
          servico: api-pedidos
        annotations:
          summary: "Orçamento de erro da API de pedidos sendo consumido 14,4x mais rápido"
          runbook: "https://wiki.interna/runbooks/api-pedidos-burn-rate"   # link do runbook
          painel: "https://grafana.interna/d/api-pedidos"
```

### Alertas acionáveis × ruído

| Boa prática | Por quê |
|---|---|
| Alerte por **sintoma** (o usuário sente), não por causa (CPU 80%) | Menos falsos alarmes |
| Todo alerta que acorda alguém tem **runbook** e **dono** | Sem "e agora?" às 3h |
| **Severidade** com roteamento: página × ticket × painel | Plantão não é ticket |
| Revisão mensal: apagar alertas que ninguém usa | Combate a fadiga |
| Agrupe e deduplique (Alertmanager) | Evita 50 mensagens para um incidente |

## 7. Plantão (on-call) saudável

Rodízio justo, compensação conforme a legislação e acordos da empresa (**valide regras trabalhistas com o RH/jurídico**), limite de páginas por plantão como indicador de saúde do sistema e post-mortems sem culpa (OPS-12).

## 8. Custos de observabilidade

| Fonte de custo | Como controlar |
|---|---|
| **Volume de logs** | Níveis corretos (debug desligado em produção), log estruturado e enxuto, amostragem de logs repetitivos |
| **Cardinalidade de métricas** | Poucos rótulos, nunca ids únicos; revisar as séries "campeãs" |
| **Traces** | Amostragem (OPS-11): 100% de erros/lentos, resto reduzido |
| **Retenção** | Em camadas: dados quentes (7-15 dias), mornos agregados (3-12 meses), frios em objeto barato; defina por necessidade e LGPD |
| **Consultas pesadas** | Recording rules, dashboards leves |

| Opção | Quando |
|---|---|
| **Self-hosted** (Prometheus, Loki, Tempo, Grafana) | Time com capacidade de operar; volume alto; controle de dados |
| **SaaS** | Time pequeno; quer rapidez; atenção ao custo por volume e à localização dos dados |
| **Gerenciado pelo provedor de nuvem** | Já está na nuvem; integração simples |

Calcule o **custo total** (GES-03), incluindo o tempo de quem opera a stack. Para time pequeno, começar com um serviço gerenciado ou uma stack mínima é razoável: registre em ADR (SIS-03).

## Erros comuns

- Métrica com `id_pedido` como rótulo (explosão de séries).
- Média no lugar de percentil.
- SLO de 100% ou sem conversa com o negócio.
- Alertar por CPU alta em vez de sintoma do usuário.
- Dashboards sem dono, sem deploys anotados, sem SLO no topo.
- Buckets de histograma que não incluem o limite do SLO (não dá para medir).
- Alerta sem runbook.

## Exercícios

1. Defina SLI, SLO e orçamento de erro (em minutos) para "PCP libera a ordem em < 5 min", com meta de 99% em 30 dias.
2. Escreva três consultas PromQL: taxa de erros, p95 de latência por rota e fila acima de 1.000 mensagens.
3. Para o SLO de 99,5% em 30 dias, calcule o burn rate que esgota o orçamento em 3 dias.
4. Desenhe o dashboard da jornada "pedido → expedição": quais 6 painéis e em qual ordem?
5. Liste cinco alertas que você **apagaria** em um sistema ruidoso e o que colocaria no lugar.

## Para memorizar

- Counter/gauge/histogram; use `rate()` em counters; percentis a partir de **histogramas**.
- Rótulos com poucos valores; ids únicos ficam em traces e logs.
- SLI = bons ÷ válidos, medindo o que o **usuário** sente.
- Orçamento de erro vira **política de decisão**, combinada antes.
- Burn rate + duas janelas = alerta confiável (14,4 em 1h/5min; 6 em 6h/30min).
- Observabilidade tem **custo**: controle volume, cardinalidade e retenção.

## Aplicação ao cenário industrial (hipótese)

- Defina SLOs **por jornada** do fluxo comercial → engenharia 2D/3D → PCP → expedição (seção 5), não só por servidor: o que importa é "o pedido virou ordem a tempo".
- No chão de fábrica, prefira SLOs **por horário de turno** (ex.: das 6h às 22h) e **sintéticos** que rodem a jornada de dentro da fábrica (rede interna, OPS-15).
- O **app mobile** de vendedores precisa de métrica de **sessões sem falha** e de sincronização offline concluída, além da API.
- Comece com **3 a 5 SLOs**, revisados a cada trimestre, e use o orçamento de erro para negociar janelas de deploy com a produção. Todas as metas aqui são hipóteses a calibrar com dados reais.

Próximo: OPS-14 · Backup e disaster recovery
