# SIS-19 · Event-Driven Architecture: Kafka, RabbitMQ, DLQ e idempotência

> **Resumo:** em uma arquitetura orientada a eventos (EDA), os sistemas **publicam fatos** ("Pix realizado") e quem se interessa **reage**, sem que o publicador conheça os consumidores. Isso desacopla no tempo e na disponibilidade, mas troca simplicidade por **consistência eventual**, duplicidade e necessidade de observar filas. Este estudo compara RabbitMQ e Kafka, explica garantias de entrega, idempotência, retries, DLQ e quando EDA é exagero.

**Tempo estimado:** 3h30 · **Pré-requisito:** SIS-07 (integração) e SIS-17 (contratos de eventos).

## Glossário

| Termo | Em português claro |
|---|---|
| **Evento** | Fato que **já aconteceu**, no passado (`PixRealizado`) |
| **Comando** | **Pedido** de ação, no imperativo (`RealizarPix`); tem destinatário certo |
| **Mensagem** | Envelope genérico que carrega evento ou comando |
| **Produtor / consumidor** | Quem publica / quem processa |
| **Broker** | Intermediário que recebe e entrega mensagens (RabbitMQ, Kafka) |
| **Exchange** (RabbitMQ) | "Triagem" que decide para quais filas a mensagem vai |
| **Tópico / partição** (Kafka) | Log de eventos dividido em partes ordenadas |
| **Consumer group** | Grupo de consumidores que **divide** o trabalho de um tópico |
| **Offset** | Posição do consumidor no log |
| **Ack** | Confirmação de que a mensagem foi processada |
| **DLQ** | Dead Letter Queue: fila das mensagens que falharam repetidamente |
| **Poison message** | Mensagem que **sempre** falha e trava o consumo |
| **Lag** | Quantas mensagens o consumidor ainda não leu (atraso) |
| **Backpressure** | O consumidor sinaliza que não dá conta do ritmo |

## 1. Eventos × comandos × mensagens

**Analogia:** evento é o **aviso no mural** ("a reunião foi cancelada"): qualquer interessado lê. Comando é um **recado endereçado** ("Maria, cancele a reunião"): alguém específico precisa agir.

| | Evento | Comando |
|---|---|---|
| Tempo verbal | Passado | Imperativo |
| Destinatários | **0 a N**, desconhecidos | **Um** responsável |
| Pode ser recusado? | Não (já ocorreu) | Sim |
| Acoplamento | Baixo (o publicador não sabe quem ouve) | Maior |
| Exemplo | `TransferenciaRealizada` | `BloquearConta` |

### Dois estilos de evento

| Estilo | O que o evento carrega | Vantagem | Custo |
|---|---|---|---|
| **Notificação** | Só o essencial: `{ pedidoId }` | Pequeno; sempre atual | O consumidor **volta** à API para obter dados (acoplamento temporal) |
| **Event-carried state transfer** | O estado necessário: `{ pedidoId, cliente, itens, total }` | Consumidor **autônomo** (não chama de volta) | Evento maior; contrato mais rígido; dados duplicados |

**Diretriz:** se o consumidor precisa funcionar com o produtor **fora do ar**, use *event-carried state*. Cuidado com dados pessoais dentro de eventos (SIS-26).

## 2. RabbitMQ × Kafka

### RabbitMQ (broker de mensagens clássico)

```mermaid
flowchart LR
    P[Produtor] --> X{Exchange<br/>topic}
    X -->|pedido.aprovado| Q1[Fila Engenharia]
    X -->|pedido.*| Q2[Fila Auditoria]
    Q1 --> C1[Consumidor 1]
    Q2 --> C2[Consumidor 2]
```

- **Exchange** roteia por regras (direct, topic, fanout, headers) para **filas**.
- Cada mensagem vai para a fila, é entregue a **um** consumidor e, após o **ack**, **some**.
- Ótimo para **tarefas e comandos**, roteamento flexível, prioridade e baixa latência.

### Kafka (log distribuído de eventos)

```mermaid
flowchart LR
    P[Produtor] --> T[(Tópico pix-realizado<br/>Partição 0 · 1 · 2)]
    T --> G1[Consumer group Antifraude]
    T --> G2[Consumer group Extrato]
```

- Eventos são **anexados a um log** e **retidos** por tempo/tamanho (não somem ao serem lidos).
- Cada **consumer group** lê tudo, com seu próprio **offset**; dentro do grupo, as **partições** se dividem entre os consumidores.
- Ótimo para **muitos consumidores**, reprocessamento (replay), alto volume e **ordem por chave**.
- **Compactação:** mantém só o **último valor por chave** (bom para "estado atual" de uma entidade).

### Tabela de decisão

| Critério | RabbitMQ | Kafka |
|---|---|---|
| Modelo | Fila de mensagens (consome e some) | Log retido e relido |
| Replay do histórico | Limitado | **Natural** |
| Vários consumidores independentes | Via múltiplas filas | **Nativo** (consumer groups) |
| Ordenação | Por fila (com ressalvas em múltiplos consumidores) | Por **partição** (use chave) |
| Roteamento flexível | **Excelente** | Básico (por tópico) |
| Volume/vazão | Bom | **Muito alto** |
| Complexidade de operação | Menor | Maior (cluster, partições, retenção) |
| Uso típico | Comandos, tarefas, integração | Eventos de domínio, streaming, auditoria |
| Alternativas gerenciadas | SQS/SNS, AmazonMQ (SIS-21) | MSK, Confluent, Kinesis (conceito) |

**Regra prática:** comece com o **mais simples que atende** (uma fila gerenciada ou RabbitMQ). Kafka entra quando há **replay, volume ou muitos consumidores** reais. Registre em ADR (SIS-03).

## 3. Ordenação e particionamento (Kafka)

- A ordem só é garantida **dentro de uma partição**.
- Use como **chave** o identificador da entidade (ex.: `contaId`): todos os eventos da mesma conta caem na **mesma partição**, em ordem.
- Mais partições = mais paralelismo, mas **não** se reduz depois facilmente. Planeje com margem.
- Em filas (RabbitMQ), vários consumidores competindo **quebram a ordem**; para ordem estrita, um consumidor por fila ou "single active consumer".

## 4. Garantias de entrega

| Garantia | Significado | Risco |
|---|---|---|
| **At-most-once** | Entrega **no máximo** uma vez | Pode **perder** mensagem |
| **At-least-once** | Entrega **ao menos** uma vez | Pode **duplicar** |
| **Exactly-once** | Exatamente uma vez | Só em cenários restritos (ex.: dentro do Kafka com transações); **de ponta a ponta com efeitos externos, na prática é at-least-once + idempotência** |

**Posição realista:** "exactly-once" é um **efeito** obtido por *at-least-once + consumidor idempotente*. Não prometa mais que isso.

## 5. Idempotência do consumidor

Já vimos o conceito em SIS-07. Aqui, o padrão completo: registrar o `idEvento` **na mesma transação** do efeito.

```ts
// Consumidor idempotente: a gravação do efeito e do "já processado" é UMA transação.
// Tabela: mensagens_processadas(id_evento, consumidor, processado_em, PRIMARY KEY (id_evento, consumidor)).
import { Pool } from "pg";
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

type PixRealizado = { idEvento: string; contaId: string; valorCentavos: number };

export async function tratarPixRealizado(ev: PixRealizado): Promise<void> {
  const cli = await pool.connect();
  try {
    await cli.query("BEGIN");

    // 1) Reserva o evento. Se já existir, rowCount = 0 e saímos sem repetir o efeito.
    const reserva = await cli.query(
      `INSERT INTO mensagens_processadas (id_evento, consumidor)
       VALUES ($1, 'extrato') ON CONFLICT (id_evento, consumidor) DO NOTHING`,
      [ev.idEvento],
    );
    if (reserva.rowCount === 0) { await cli.query("ROLLBACK"); return; }

    // 2) Efeito de negócio, na mesma transação.
    await cli.query(
      "INSERT INTO extrato (conta_id, valor_centavos, origem_evento) VALUES ($1, $2, $3)",
      [ev.contaId, ev.valorCentavos, ev.idEvento],
    );

    await cli.query("COMMIT");   // só depois do COMMIT confirmamos (ack) ao broker
  } catch (e) {
    await cli.query("ROLLBACK");
    throw e;                      // sem ack: o broker reentrega
  } finally {
    cli.release();
  }
}
```

**Ordem correta:** processar → `COMMIT` → **ack**. Se o processo cair entre `COMMIT` e ack, o broker reenvia e a **idempotência absorve** a duplicata.

**Efeitos externos** (e-mail, chamada a terceiro) não participam da transação: use a **chave de idempotência** do próprio terceiro ou registre "enviado" antes/depois com cuidado.

## 6. Retries, DLQ e mensagens venenosas

```mermaid
flowchart LR
    Q[Fila principal] --> C[Consumidor]
    C -->|falha temporária| R[Fila de retry<br/>com atraso]
    R --> Q
    C -->|falha definitiva ou limite de tentativas| D[(DLQ)]
    D --> H[Análise humana<br/>e reprocessamento]
```

| Tipo de falha | Exemplo | Tratamento |
|---|---|---|
| **Temporária** | Banco indisponível, timeout | Retry com **backoff** (SIS-16) |
| **Definitiva (dado inválido)** | JSON malformado, regra violada | **Direto à DLQ**, sem insistir |
| **Poison message** | Sempre derruba o consumidor | Limite de tentativas → DLQ, para **não bloquear** a fila |

**Boas práticas de DLQ:**
- Guarde na DLQ: mensagem original, **motivo do erro**, número de tentativas e `traceId`.
- **Alerte** quando a DLQ tiver mensagens (DLQ silenciosa é perda de dados escondida).
- Tenha um **procedimento de reprocessamento** (corrigir causa → reenviar à fila principal) e **teste-o**.
- Em Kafka, não há DLQ nativa: crie um **tópico de erro** e publique nele.

## 7. Backpressure e capacidade

| Sintoma | Causa provável | Ação |
|---|---|---|
| Lag crescente | Consumidor mais lento que o produtor | Escalar consumidores (até o nº de partições) ou otimizar |
| Memória do consumidor sobe | Lendo mais do que processa | Limitar **prefetch** / tamanho do lote |
| Picos esporádicos | Rajadas de produção | A fila absorve; dimensione retenção e disco |

**Dimensionamento:** `taxa_chegada × tempo_de_processamento` estima quantos consumidores em paralelo você precisa (conta de padeiro, SIS-08).

## 8. Contrato e evolução do evento

Reaproveite SIS-17: todo evento tem **id único, tipo, versão, data (ISO 8601) e correlação**.

```json
{
  "idEvento": "6e1c0a52-…",
  "tipo": "PixRealizado",
  "versao": 1,
  "ocorridoEm": "2026-12-22T14:03:11Z",
  "correlacaoId": "4bf92f35…",
  "dados": { "transferenciaId": "t-901", "contaOrigemId": "c-10", "valorCentavos": 150000 }
}
```

- Adicione campos **opcionais** sem quebrar (tolerant reader).
- Mudança breaking → **novo tipo/versão** com período de publicação dupla.
- **Não** coloque dados pessoais desnecessários no evento (minimização, SIS-26).

## 9. Observabilidade de filas e eventos

| Métrica | Por que importa |
|---|---|
| **Lag / profundidade da fila** | Atraso de processamento |
| **Idade da mensagem mais antiga** | Tempo real de espera |
| **Taxa de erro e de retry** | Saúde do consumidor |
| **Tamanho da DLQ** | Falhas definitivas acumuladas |
| **Latência ponta a ponta** | Do evento publicado ao efeito visível |
| **Trace propagado** (`traceId` na mensagem) | Seguir um fluxo atravessando serviços (OPS-12) |

Alerte por **sintoma** (lag acima de X por Y minutos), com SLO por fluxo (OPS-13).

## 10. Testando EDA

| Nível | O que testar |
|---|---|
| **Unidade** | Regra do consumidor, sem broker |
| **Idempotência** | Entregar o **mesmo** evento 2 vezes e esperar efeito único |
| **Contrato** | Esquema do evento (Pact de mensagens, COD-09) |
| **Integração** | Broker real em contêiner (Testcontainers, COD-09) |
| **Falha** | Consumidor cai antes do ack; mensagem inválida vai à DLQ |

## 11. Quando EDA é exagero

| Sinal | Alternativa |
|---|---|
| Um produtor e **um** consumidor, fluxo simples e síncrono basta | Chamada direta/API |
| Usuário precisa do resultado **na hora** | Síncrono (com timeout) |
| Time pequeno sem apetite para operar broker | Fila gerenciada simples ou **tabela de tarefas** no banco |
| Todos precisam de **consistência imediata** | Transação local no monolito |
| Você usa evento só para "ficar moderno" | Não use |

**Alternativa leve:** o padrão de **fila no banco** (`SELECT … FOR UPDATE SKIP LOCKED`) atende a muitos sistemas internos de volume moderado, sem operar broker.

## Exemplos

**Fintech:** `PixRealizado` é publicado após o débito/crédito. Consumidores independentes: **extrato** (grava lançamento), **antifraude** (atualiza perfil), **notificação** (envia aviso). Se a notificação cair, o extrato e o antifraude seguem.

**Industrial:** `ProjetoLiberado` (engenharia) é consumido pelo **PCP** (cria ordem) e pela **auditoria** (rastreia versão). Se o PCP estiver em manutenção, o evento **espera** na fila.

## Erros comuns

| Erro | Efeito |
|---|---|
| Confundir evento com comando | Acoplamento disfarçado |
| Consumidor sem idempotência | Lançamento duplicado |
| Ack **antes** de processar | Perda silenciosa de mensagens |
| Retry infinito sem DLQ | Fila travada por poison message |
| DLQ sem alerta nem reprocessamento | Dados perdidos "com certificado" |
| Chave de partição ruim | Ordem quebrada ou partição "quente" |
| Dados sensíveis dentro do evento | Risco de LGPD e vazamento |
| Kafka "porque sim" | Custo operacional sem necessidade |

## Exercícios

1. Reescreva "o PCP deve criar uma ordem quando o projeto for liberado" como **evento** e como **comando**. Qual escolhe e por quê?
2. Defina chave de partição e número de partições para `PixRealizado` (1.000 eventos/s, consumo por conta). Justifique.
3. Escreva um teste que entrega **duas vezes** o mesmo `idEvento` ao consumidor e verifica **um** lançamento.
4. Desenhe o fluxo de retry (3 tentativas, backoff) com DLQ e descreva o **procedimento de reprocessamento**.
5. Decida entre RabbitMQ, Kafka e fila no banco para: (a) envio de e-mails; (b) auditoria com replay de 1 ano; (c) 50 eventos/dia entre dois módulos. Justifique.

## Para memorizar

- **Evento** = fato no passado, 0..N consumidores; **comando** = pedido a alguém.
- RabbitMQ = **fila e roteamento**; Kafka = **log retido, replay, volume**.
- Na prática: **at-least-once + consumidor idempotente**.
- Processar → commit → **ack**; falhas definitivas vão à **DLQ com alerta**.
- Observe **lag** e **DLQ**; se não precisa de EDA, **não use**.

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, os eventos naturais são `PedidoAprovado`, `ProjetoLiberado`, `OrdemProducaoConcluida` e `ExpedicaoConcluida` (SIS-28). Para um time pequeno, a hipótese é começar com **eventos internos ao monolito modular** (outbox + fila no banco ou fila gerenciada, SIS-20) e só adotar Kafka se surgirem replay/volume reais. A integração com o comercial existente tende a ser a primeira fronteira assíncrona, com consumidor idempotente. O app de vendedores, em campo e offline, gera pedidos que chegam **duplicados e fora de ordem** (OPS-15), o que torna idempotência e `correlacaoId` obrigatórios. A validar: volume de pedidos/dia, tolerância a atraso entre etapas e capacidade do time de operar um broker.

Próximo: SIS-20 · Saga, Outbox/CDC, CQRS e Event Sourcing
