# OPS-11 · OpenTelemetry e telemetria

> **Resumo:** OpenTelemetry (OTel) é o **padrão aberto** para gerar e enviar telemetria (traces, métricas e logs) sem amarrar você a um fornecedor. Você instrumenta o código **uma vez** e escolhe depois para onde enviar (Tempo, Jaeger, Prometheus, Loki ou um SaaS). Este estudo ensina os conceitos, a instrumentação em TypeScript, o Collector, a amostragem e o cuidado com custo e privacidade.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-10 (os três pilares e correlação). Ajuda ter lido SIS-07.

## Glossário

| Termo | Em português claro |
|---|---|
| **OpenTelemetry (OTel)** | Conjunto de APIs, SDKs, convenções e protocolo para telemetria |
| **OTLP** | Protocolo padrão do OTel para enviar telemetria |
| **Collector** | Serviço que **recebe, processa e encaminha** a telemetria |
| **Span** | Um trecho de trabalho (ex.: uma consulta SQL) com início e fim |
| **Trace** | Árvore de spans de **uma** requisição de ponta a ponta |
| **Resource** | Quem gerou o sinal (serviço, versão, ambiente) |
| **Atributo** | Par chave/valor anexado a um span ou métrica |
| **Contexto / propagação** | Como o trace "viaja" de um serviço ao outro |
| **Baggage** | Dados que acompanham o contexto entre serviços (use com cuidado) |
| **Amostragem (sampling)** | Decidir **quais** traces guardar, para controlar custo |
| **Cardinalidade** | Quantidade de valores distintos de um rótulo/atributo |

## 1. Por que OpenTelemetry

**Analogia da tomada padrão:** antes, cada aparelho (fornecedor de monitoramento) tinha um plugue diferente. O OTel é a **tomada universal**: o código fala OTLP; você troca o "aparelho" no outro lado sem reescrever o código.

| Antes | Com OTel |
|---|---|
| SDK proprietário em cada serviço | Um padrão, vários destinos |
| Trocar de fornecedor = reinstrumentar | Troca de configuração no Collector |
| Logs, métricas e traces desconectados | Mesmo contexto (`trace_id`) em todos |

## 2. Os sinais e a arquitetura

```mermaid
flowchart LR
    A[Serviço A<br/>SDK OTel] -->|OTLP| C[OTel Collector]
    B[Serviço B<br/>SDK OTel] -->|OTLP| C
    C --> T[(Tempo / Jaeger<br/>traces)]
    C --> P[(Prometheus<br/>métricas)]
    C --> L[(Loki<br/>logs)]
    T --> G[Grafana]
    P --> G
    L --> G
```

| Sinal | O que carrega | Backend comum |
|---|---|---|
| **Traces** | Caminho e tempo de cada requisição | Tempo, Jaeger |
| **Métricas** | Séries numéricas agregadas | Prometheus |
| **Logs** | Eventos textuais/estruturados | Loki |

A maturidade dos sinais no OTel varia por linguagem e muda com o tempo (traces e métricas são mais estáveis; logs evoluíram depois). **Verifique o status por linguagem** na documentação oficial.

## 3. Conceitos-chave

| Conceito | Explicação |
|---|---|
| **Span** | Tem nome, início/fim, `trace_id`, `span_id`, `parent_span_id`, atributos, eventos e status |
| **Trace** | Todos os spans com o mesmo `trace_id`, formando uma árvore |
| **Resource** | `service.name`, `service.version`, `deployment.environment`: **obrigatórios na prática** |
| **Contexto** | Estrutura que carrega o `trace_id` e o span ativo no processo |
| **Propagação** | O contexto é enviado entre serviços por cabeçalho (W3C Trace Context: `traceparent`) |
| **Baggage** | Pares chave/valor que viajam junto; **nunca** coloque dados pessoais ou segredos |

```text
traceparent: 00-<trace_id 32 hex>-<span_id 16 hex>-01
              versão  identifica o trace   pai       flags (amostrado)
```

## 4. Instrumentação: automática × manual

| | Automática | Manual |
|---|---|---|
| O que faz | Bibliotecas instrumentam HTTP, Express, banco, filas por você | Você cria spans em pontos de **negócio** |
| Esforço | Baixo | Médio |
| Valor | Visão técnica (latência de HTTP, SQL) | Visão de **negócio** (qual ordem, qual etapa) |
| Recomendação | **Comece por ela** | Acrescente nos pontos críticos |

### Setup em Node/TypeScript

```ts
// tracing.ts: carregue ESTE arquivo antes do restante da aplicação
// (ex.: node --require ./dist/tracing.js dist/server.js).
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { Resource } from "@opentelemetry/resources";

const sdk = new NodeSDK({
  // Resource: identifica quem gera a telemetria. Sem isso, o trace fica anônimo.
  resource: new Resource({
    "service.name": "pcp-api",
    "service.version": process.env.APP_VERSION ?? "dev",
    "deployment.environment": process.env.AMBIENTE ?? "dev",
  }),
  // Exporta para o Collector; endpoint por variável de ambiente (nunca fixo em código).
  traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
  instrumentations: [getNodeAutoInstrumentations()],  // HTTP, Express, pg, etc.
});

sdk.start();
process.on("SIGTERM", () => sdk.shutdown());  // envia o que restou antes de encerrar
```

Os nomes de pacotes e as classes mudam entre versões do SDK: **confira o guia oficial para Node** antes de copiar.

### Spans manuais em pontos de negócio

```ts
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("pcp-api");

export async function liberarOrdem(ordemId: string, centro: string) {
  // startActiveSpan: cria o span e o torna "ativo" (filhos se ligam a ele).
  return tracer.startActiveSpan("pcp.liberar_ordem", async (span) => {
    try {
      // Atributos úteis e de BAIXA cardinalidade/sem dado pessoal.
      span.setAttribute("pcp.centro_trabalho", centro);   // poucos valores: ok
      span.setAttribute("pcp.ordem_id", ordemId);          // alto: ok em trace, NÃO em métrica
      const resultado = await reservarMaterial(ordemId);
      span.addEvent("material_reservado", { itens: resultado.itens });
      return resultado;
    } catch (erro) {
      span.recordException(erro as Error);                 // registra a exceção no span
      span.setStatus({ code: SpanStatusCode.ERROR, message: "falha ao liberar ordem" });
      throw erro;                                          // nunca engula o erro
    } finally {
      span.end();                                          // SEMPRE encerre o span
    }
  });
}
```

## 5. Convenções semânticas

Use os **nomes padronizados** de atributos (semantic conventions) para que as ferramentas entendam os dados.

| Domínio | Exemplos de atributo |
|---|---|
| HTTP | `http.request.method`, `http.response.status_code`, `url.path` |
| Banco | `db.system`, `db.operation.name` |
| Mensageria | `messaging.system`, `messaging.destination.name` |
| Seu negócio | Prefixo próprio: `pcp.centro_trabalho`, `pedido.tipo` |

Os nomes exatos evoluem entre versões: consulte a especificação de **semantic conventions** atual.

## 6. Propagação entre serviços e mensageria

| Canal | Como o contexto viaja |
|---|---|
| **HTTP/gRPC** | Cabeçalho `traceparent` (a auto-instrumentação cuida) |
| **Fila/mensageria** | Você **injeta** o contexto nos cabeçalhos/atributos da mensagem e **extrai** no consumidor |
| **Job agendado** | Guarde o contexto no registro do job, ou use *links* entre spans |

```ts
import { context, propagation } from "@opentelemetry/api";

// Produtor: injeta o contexto atual nos cabeçalhos da mensagem.
const cabecalhos: Record<string, string> = {};
propagation.inject(context.active(), cabecalhos);
await fila.publicar({ corpo: evento, cabecalhos });

// Consumidor: extrai o contexto e continua o MESMO trace.
const ctx = propagation.extract(context.active(), mensagem.cabecalhos);
await context.with(ctx, () => processar(mensagem));
```

**Erro clássico:** o trace "quebra" na fila porque ninguém propagou o contexto (ver seção 12).

## 7. O OTel Collector

**Analogia dos Correios:** os serviços entregam as cartas (telemetria) na agência local; ela separa, carimba, filtra e despacha para o destino certo.

| Bloco | Papel | Exemplos |
|---|---|---|
| **Receivers** | Recebem dados | `otlp`, `prometheus` |
| **Processors** | Transformam | `batch`, `memory_limiter`, `attributes`, `tail_sampling` |
| **Exporters** | Enviam | `otlp` (Tempo), `prometheusremotewrite`, `loki` |
| **Pipelines** | Ligam os blocos por sinal | traces, metrics, logs |

```yaml
# otel-collector.yaml (exemplo comentado; confira nomes dos componentes na versão usada)
receivers:
  otlp:
    protocols:
      grpc: {}          # porta 4317
      http: {}          # porta 4318

processors:
  memory_limiter:       # evita que o Collector estoure a memória
    check_interval: 1s
    limit_mib: 512
  batch: {}             # agrupa antes de enviar (eficiência)
  attributes/privacidade:           # remove atributos sensíveis antes de sair
    actions:
      - { key: usuario.cpf,  action: delete }
      - { key: http.request.header.authorization, action: delete }

exporters:
  otlp/tempo:
    endpoint: ${env:TEMPO_ENDPOINT}   # endereço por variável de ambiente
    tls: { insecure: false }
  prometheusremotewrite:
    endpoint: ${env:PROM_REMOTE_WRITE}

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/privacidade, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite]
```

### Padrões de implantação

| Padrão | Como | Vantagem | Desvantagem |
|---|---|---|---|
| **Agente** (por nó/VM) | Um Collector ao lado das apps | Leve, perto da fonte | Muitos pontos para configurar |
| **Gateway** (central) | Um cluster de Collectors recebe tudo | Centraliza regras, amostragem e segredos | Ponto único a proteger e escalar |
| **Sidecar** | Um Collector por pod | Isolamento por serviço | Custo de recursos |
| **Combinado** | Agente local + gateway central | Equilíbrio (comum em escala) | Mais peças |

Para time pequeno: **um Collector gateway** simples costuma bastar.

## 8. Logs correlacionados com trace

```ts
import { trace } from "@opentelemetry/api";

// Inclui trace_id e span_id em TODO log: do log você pula direto para o trace.
export function registrar(nivel: string, mensagem: string, extra: object = {}) {
  const ctx = trace.getActiveSpan()?.spanContext();
  console.log(JSON.stringify({
    ts: new Date().toISOString(),
    nivel, servico: "pcp-api", mensagem,
    trace_id: ctx?.traceId, span_id: ctx?.spanId,   // a "cola" entre os sinais
    ...extra,
  }));
}
```

No Grafana, o `trace_id` do log vira um link para o trace; do trace você vê os logs do mesmo span (OPS-12).

## 9. Amostragem (sampling)

Guardar 100% dos traces é caro. Amostragem decide o que guardar.

| Tipo | Quando decide | Prós | Contras |
|---|---|---|---|
| **Head sampling** | **No início** da requisição (ex.: 10%) | Simples e barato | Pode descartar justamente o trace do erro |
| **Tail sampling** | **Depois** que o trace termina | Guarda 100% dos erros e lentos; amostra o resto | Exige memória e um Collector central |
| **Probabilística** | Percentual fixo | Previsível | Cega para o raro |
| **Por regra** | Erros, latência > X, rotas críticas | Foco no que importa | Regras a manter |

Política sugerida: **100% de erros e de requisições lentas**, **5-10% do restante**, e 100% em ambientes de homologação. Ajuste olhando custo (OPS-13).

## 10. Cardinalidade e custo

| Onde | Risco |
|---|---|
| **Atributo de span** | Valores únicos (id de ordem) são **ok** em traces |
| **Rótulo de métrica** | Valores únicos (id de ordem, id de usuário) **explodem** a quantidade de séries e o custo |
| **Logs** | Volume sem controle; defina níveis e retenção |

Regra: **métricas** com rótulos de **poucos valores** (rota, status, centro de trabalho); **identificadores únicos** ficam em traces e logs.

## 11. Privacidade e LGPD

| Cuidado | Como |
|---|---|
| Não coloque CPF, e-mail, telefone, endereço em atributos, logs ou baggage | Use identificador interno opaco |
| Remova no Collector o que escapar | Processador `attributes` com `delete`/`hash` |
| Cabeçalhos de autenticação | Nunca capture `Authorization`/cookies |
| Retenção | Defina prazo curto para traces; alinhe com SIS-26 |
| Corpo de requisições | Não capture por padrão |

Valide as regras de privacidade com o responsável por LGPD da empresa.

## 12. Erros comuns

- **Spans demais** (um por função): custo alto e trace ilegível. Instrumente fronteiras e passos de negócio.
- **Cardinalidade explosiva** em rótulos de métrica.
- **Contexto perdido em filas** ou em chamadas assíncronas sem propagação.
- Esquecer `span.end()` (span "vaza" e nunca aparece).
- Sem `service.name`/versão: impossível filtrar por serviço ou deploy.
- Endpoint e credenciais de telemetria fixos no código.
- Dados pessoais em atributos.

## 13. Instrumentando um monolito modular

Em um monolito modular (SIS-05), o trace é **um processo só**, mas os módulos são fronteiras lógicas.

| Prática | Benefício |
|---|---|
| Um `service.name` para o monolito + atributo `modulo` (`pcp`, `engenharia`, `logistica`) | Filtrar por módulo sem separar serviços |
| Span em cada **chamada entre módulos** | Enxerga acoplamento e custo entre fronteiras |
| Métricas por módulo (poucos valores) | Base para decidir uma futura extração (SIS-15) |

Se um módulo virar serviço, o trace continua: o contexto passa a viajar por HTTP/fila.

## Exercícios

1. Liste os atributos de um span `pcp.liberar_ordem` e classifique cada um: pode virar rótulo de métrica? pode ter dado pessoal?
2. Escreva as políticas de amostragem (head × tail) que você adotaria na produção e na homologação, justificando o custo.
3. Desenhe como o contexto passa de uma API para uma fila e para um worker (o que se injeta e extrai).
4. Monte o `pipelines` de um Collector que remove CPF, agrupa em lote e envia traces para um backend.
5. Aponte 3 riscos de LGPD na telemetria de um sistema comercial com dados de clientes.

## Para memorizar

- OTel = **padrão aberto**: instrumente uma vez, escolha o destino depois.
- `service.name` + versão + ambiente em todo sinal.
- Auto-instrumentação primeiro; spans manuais nos passos de **negócio**.
- Propague o contexto em filas; sem isso o trace quebra.
- Métrica: poucos rótulos. Identificador único: trace e log.
- Tail sampling guarda o que importa; **nunca** telemetria com dado pessoal.

## Aplicação ao cenário industrial (hipótese)

- Instrumente a jornada **pedido → validação → ordem de produção → expedição** com um `trace_id` que atravessa os sistemas (SIS-07, SIS-28): "onde a ordem 4521 travou?" vira uma consulta.
- Atributos de negócio de **baixa cardinalidade** (`pedido.tipo`, `pcp.centro_trabalho`) viram métricas; ids de pedido ficam em traces.
- O **app mobile** pode enviar o início do trace (ou um request-id) na chamada à API; em redes ruins, tolere perda de telemetria.
- Se parte da fábrica for local (OPS-15), um Collector local em modo **agente** guarda e reenvia quando a internet voltar. Valide os requisitos de retenção e LGPD.

Próximo: OPS-12 · Tracing distribuído e troubleshooting
