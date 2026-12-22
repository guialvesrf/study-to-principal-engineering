# SIS-20 · Saga, Outbox/CDC, CQRS e Event Sourcing

> **Resumo:** quando os dados vivem em lugares diferentes, não existe um "COMMIT" único para tudo. Este estudo mostra os padrões que lidam com isso: **Saga** (transação distribuída por passos com compensação), **Transactional Outbox** e **CDC** (publicar eventos sem perder nem inventar nada), **CQRS** (separar leitura e escrita) e **Event Sourcing** (guardar os fatos, não o estado). Cada um resolve um problema real e **custa caro** se usado sem necessidade.

**Tempo estimado:** 4h · **Pré-requisito:** SIS-16, SIS-19 e COD-02 (DDD tático).

## Glossário

| Termo | Em português claro |
|---|---|
| **Transação distribuída** | Uma operação que precisa ser "tudo ou nada" em **vários** sistemas |
| **2PC (two-phase commit)** | Protocolo de confirmação em duas fases entre sistemas; frágil e lento |
| **Saga** | Sequência de passos locais; se um falha, **compensações** desfazem os anteriores |
| **Compensação** | Ação que **reverte o efeito de negócio** de um passo (não é "rollback" técnico) |
| **Coreografia** | Cada serviço reage a eventos dos outros, sem chefe |
| **Orquestração** | Um **orquestrador** diz a cada serviço o que fazer |
| **Outbox** | Tabela no próprio banco onde se grava o evento junto com o dado |
| **Relay / poller** | Processo que lê a outbox e publica no broker |
| **CDC** | Change Data Capture: ler o **log do banco** e transformar mudanças em eventos |
| **Debezium** | Ferramenta open source de CDC (conceito) |
| **CQRS** | Command Query Responsibility Segregation: modelos separados para escrever e ler |
| **Projeção** | Visão de leitura construída a partir de eventos |
| **Event Sourcing** | O **estado é a soma dos eventos**; o log de eventos é a fonte da verdade |
| **Snapshot** | "Foto" do estado em certo ponto, para não reler todo o histórico |

## 1. O problema: sem transação única

**Analogia da viagem:** reservar voo, hotel e carro em três empresas. Se o hotel recusar depois de o voo estar pago, ninguém dá "rollback" no voo: você precisa **cancelar** (e talvez pagar multa). Isso é uma **saga**.

### Por que evitar 2PC

| Problema do 2PC | Consequência |
|---|---|
| Todos os participantes ficam **bloqueados** esperando o coordenador | Pouca escala e latência alta |
| Coordenador cai no meio | Recursos presos |
| Nem todo sistema suporta (SaaS, APIs externas, filas) | Impossível generalizar |
| Reduz disponibilidade | Contraria a razão de distribuir |

**Escolha prática:** dentro de **um** banco → transação local (ACID). Entre **sistemas** → saga + idempotência.

## 2. Saga

### 2.1 Coreografia × orquestração

```mermaid
flowchart LR
    subgraph Coreografia
        A1[Pedido] -->|PedidoAprovado| B1[Validação]
        B1 -->|ProjetoValidado| C1[Produção]
        C1 -->|OrdemConcluida| D1[Expedição]
    end
```

```mermaid
flowchart TB
    subgraph Orquestração
        O[Orquestrador da Saga] --> V[Validação]
        O --> P[Produção]
        O --> E[Expedição]
    end
```

| Critério | Coreografia | Orquestração |
|---|---|---|
| Quem coordena | Ninguém (eventos) | Um orquestrador explícito |
| Visibilidade do fluxo | **Difusa** (espalhada) | **Clara** (num lugar) |
| Acoplamento | Baixo, mas "teia" cresce | Serviços acoplados ao orquestrador |
| Adição de passos | Fácil no começo; difícil entender depois | Mudança no orquestrador |
| Depuração | Difícil (rastrear eventos) | Mais fácil (estado da saga) |
| Bom para | Fluxos curtos (2-3 passos) | Fluxos longos ou com **muitas compensações** |

### 2.2 Compensações

| Passo | Compensação |
|---|---|
| Reservar estoque | Liberar reserva |
| Debitar conta | Estornar (novo lançamento, **não** apagar o antigo) |
| Criar ordem de produção | Cancelar ordem |
| Enviar e-mail | **Sem compensação**: ordene os passos para o irreversível ser **por último** |

**Regras:** a compensação deve ser **idempotente**, **registrada** e pensada para o **negócio** (estorno, cancelamento), não para o banco. Passos que não têm compensação (ex.: notificar o cliente) vão no **fim**.

### 2.3 Orquestrador mínimo em TypeScript

```ts
// Saga: pedido → validação → produção → expedição, com compensação em ordem inversa.
// Estado persistido (tabela saga_estado) para sobreviver a reinício. Aqui, versão didática.
type Passo = {
  nome: string;
  executar: (ctx: Contexto) => Promise<void>;     // ação do passo (idempotente)
  compensar?: (ctx: Contexto) => Promise<void>;   // desfaz o efeito de negócio
};
type Contexto = { pedidoId: string; sagaId: string };

export async function executarSaga(passos: Passo[], ctx: Contexto) {
  const feitos: Passo[] = [];
  for (const passo of passos) {
    try {
      await passo.executar(ctx);        // cada chamada usa Idempotency-Key = sagaId + nome do passo
      feitos.push(passo);
      await salvarEstado(ctx.sagaId, passo.nome, "CONCLUIDO");
    } catch (erro) {
      await salvarEstado(ctx.sagaId, passo.nome, "FALHOU");
      // compensa os passos já concluídos, do último para o primeiro
      for (const f of feitos.reverse()) {
        if (!f.compensar) continue;
        await comRetry(() => f.compensar!(ctx));          // retry (SIS-16): compensar precisa dar certo
        await salvarEstado(ctx.sagaId, f.nome, "COMPENSADO");
      }
      throw erro;                        // saga terminou como "revertida"; alerta se compensação falhar
    }
  }
}

const passos: Passo[] = [
  { nome: "validar-projeto", executar: validarProjeto, compensar: cancelarValidacao },
  { nome: "criar-ordem-producao", executar: criarOrdem, compensar: cancelarOrdem },
  { nome: "reservar-expedicao", executar: reservarExpedicao, compensar: liberarExpedicao },
  { nome: "notificar-cliente", executar: notificarCliente }, // irreversível: por último, sem compensação
];
// ponto de atenção em produção: o orquestrador também precisa ser retomável após queda
// (ler saga_estado ao iniciar e continuar do último passo concluído).
```

**Estados de uma saga:** `INICIADA → EM_ANDAMENTO → CONCLUÍDA` ou `→ COMPENSANDO → REVERTIDA` (e `FALHA_DE_COMPENSAÇÃO`, que exige **atenção humana**).

### 2.4 Armadilhas da saga

| Armadilha | Mitigação |
|---|---|
| **Falta de isolamento**: outros leem dados intermediários | Estados explícitos (`PENDENTE`), bloqueio semântico |
| Compensação que falha | Retry, alerta, fila de intervenção manual |
| Passos não idempotentes | `Idempotency-Key` por passo |
| Timeouts sem decisão | Prazo definido → compensar |
| Saga "esquecida" em andamento | Painel e alerta de sagas paradas |

## 3. Transactional Outbox

**Problema (dual write):** gravar no banco **e** publicar no broker são duas operações. Se a segunda falhar, o dado mudou mas ninguém soube; se publicar primeiro e o commit falhar, avisou algo que **não aconteceu**.

**Solução:** gravar o evento numa tabela `outbox` **na mesma transação** do dado. Um processo separado publica depois.

```mermaid
sequenceDiagram
    participant App
    participant DB as Banco (pedidos + outbox)
    participant Relay
    participant Broker
    App->>DB: BEGIN; UPDATE pedido; INSERT outbox; COMMIT
    Relay->>DB: busca eventos não publicados
    Relay->>Broker: publica evento
    Relay->>DB: marca como publicado
```

```sql
-- Tabela outbox (PostgreSQL)
CREATE TABLE outbox (
  id            UUID PRIMARY KEY,
  agregado_id   TEXT        NOT NULL,        -- chave de partição/ordem
  tipo          TEXT        NOT NULL,        -- ex.: 'PedidoAprovado'
  payload       JSONB       NOT NULL,
  criado_em     TIMESTAMPTZ NOT NULL DEFAULT now(),
  publicado_em  TIMESTAMPTZ                  -- nulo = ainda não publicado
);
CREATE INDEX outbox_pendentes ON outbox (criado_em) WHERE publicado_em IS NULL;
```

```ts
// 1) No caso de uso: dado + evento na MESMA transação.
await cli.query("BEGIN");
await cli.query("UPDATE pedidos SET status = 'APROVADO' WHERE id = $1", [pedidoId]);
await cli.query(
  "INSERT INTO outbox (id, agregado_id, tipo, payload) VALUES ($1, $2, $3, $4)",
  [crypto.randomUUID(), pedidoId, "PedidoAprovado", JSON.stringify({ pedidoId })],
);
await cli.query("COMMIT");

// 2) Relay (poller): lê pendentes, publica e marca. SKIP LOCKED permite vários relays sem conflito.
export async function relayOutbox() {
  const cli = await pool.connect();
  try {
    await cli.query("BEGIN");
    const { rows } = await cli.query(
      `SELECT id, agregado_id, tipo, payload FROM outbox
        WHERE publicado_em IS NULL ORDER BY criado_em
        LIMIT 100 FOR UPDATE SKIP LOCKED`,
    );
    for (const ev of rows) {
      await broker.publicar(ev.tipo, ev.agregado_id, ev.payload, { idEvento: ev.id });
      await cli.query("UPDATE outbox SET publicado_em = now() WHERE id = $1", [ev.id]);
    }
    await cli.query("COMMIT");
  } catch (e) {
    await cli.query("ROLLBACK");   // não marcou: tentará de novo (pode duplicar → consumidor idempotente)
    throw e;
  } finally {
    cli.release();
  }
}
```

**Garantia obtida:** *at-least-once* — o relay pode publicar e cair antes de marcar; por isso o **consumidor é idempotente** (SIS-19) e o `idEvento` vem da outbox. Limpe linhas antigas periodicamente (retenção).

## 4. CDC com Debezium

Em vez de um poller, ler o **log de transações** do banco (WAL no PostgreSQL, binlog no MariaDB/MySQL) e transformar cada mudança em evento.

```mermaid
flowchart LR
    DB[(Banco<br/>log de transações)] --> D[Debezium<br/>conector]
    D --> K[(Kafka)]
    K --> C1[Consumidor A]
    K --> C2[Consumidor B]
```

| Aspecto | Poller de outbox | CDC (Debezium) |
|---|---|---|
| Complexidade | **Baixa** | Maior (Kafka Connect, configuração do banco) |
| Latência | Intervalo do polling | **Baixíssima** |
| Carga no banco | Consultas periódicas | Leitura do log (leve) |
| Acoplamento ao esquema | Evento próprio e explícito | Eventos refletem **tabelas**, a menos de **outbox event router** |
| Quando usar | Volume baixo/médio, time pequeno | Alto volume, muitos consumidores, já usa Kafka |

**Boa prática:** use CDC **sobre a tabela outbox** (Debezium Outbox Event Router): você mantém o **evento de negócio** explícito e ganha a leitura eficiente do log. **Evite** publicar o esquema interno das tabelas como contrato público (acoplamento).

**Limites:** exige configuração do banco (replicação lógica), operação do Kafka/Connect, cuidado com mudanças de esquema e com **replay**.

## 5. Idempotência fim a fim

```mermaid
flowchart LR
    A[Cliente<br/>Idempotency-Key] --> B[API]
    B --> C[Banco<br/>dado + outbox]
    C --> D[Relay/CDC<br/>idEvento]
    D --> E[Broker]
    E --> F[Consumidor<br/>mensagens_processadas]
```

| Camada | Mecanismo |
|---|---|
| **Entrada** | `Idempotency-Key` (SIS-17) |
| **Publicação** | `idEvento` estável na outbox |
| **Consumo** | Tabela de mensagens processadas na mesma transação (SIS-19) |
| **Saga** | Chave por **saga + passo** |
| **Efeito externo** | Chave de idempotência do terceiro |

## 6. CQRS

**Analogia do restaurante:** o **pedido** vai para a cozinha (escrita, com regras); o **cardápio e o painel de pedidos** são lidos de um quadro simplificado (leitura, rápido). São modelos diferentes para necessidades diferentes.

| | Lado de comando (escrita) | Lado de consulta (leitura) |
|---|---|---|
| Modelo | Rico, com regras e invariantes (COD-02) | Plano, desnormalizado, sob medida para a tela |
| Banco | Normalizado, transacional | Pode ser outro (view, cache, busca, SIS-22) |
| Atualização | Direta | Por **projeção** a partir de eventos |

### Níveis de CQRS

1. **Mesmo banco, modelos de código separados** (leve; já resolve muito).
2. **Views/tabelas de leitura** no mesmo banco, atualizadas em transação.
3. **Banco de leitura separado**, atualizado por eventos (**consistência eventual**).

```ts
// Projeção: atualiza a visão de leitura "painel de ordens" a partir de eventos.
// Idempotente: usa UPSERT e guarda a versão do evento para ignorar eventos fora de ordem.
export async function projetarOrdemAtualizada(ev: { ordemId: string; status: string; versao: number }) {
  await db.query(
    `INSERT INTO painel_ordens (ordem_id, status, versao)
     VALUES ($1, $2, $3)
     ON CONFLICT (ordem_id) DO UPDATE
       SET status = EXCLUDED.status, versao = EXCLUDED.versao
       WHERE painel_ordens.versao < EXCLUDED.versao`,   // ignora evento velho
    [ev.ordemId, ev.status, ev.versao],
  );
}
```

**Consistência eventual na interface:** depois de gravar, a leitura pode ainda não refletir. Soluções: devolver o **resultado do comando** ao usuário, usar atualização otimista na tela, ou "ler do lado de escrita" logo após gravar.

**Quando usar:** leitura e escrita com **perfis muito diferentes** (relatórios pesados, telas agregadas) ou escala de leitura distinta. **Quando NÃO:** CRUD simples; é um custo de duas representações a manter sincronizadas.

## 7. Event Sourcing

Em vez de guardar "o saldo é R$ 500,00", guarde **todos os fatos**: `ContaAberta`, `Depositado(1.000,00)`, `Sacado(500,00)`. O estado é calculado **reaplicando** os eventos.

```ts
// Agregado event-sourced: o estado vem da soma dos eventos.
type Evento =
  | { tipo: "ContaAberta"; contaId: string }
  | { tipo: "Depositado"; centavos: number }
  | { tipo: "Sacado"; centavos: number };

export class Conta {
  private saldo = 0;
  private versao = 0;
  private novos: Evento[] = [];

  // reconstrói o estado a partir do histórico
  static reconstruir(historico: Evento[]): Conta {
    const c = new Conta();
    historico.forEach((e) => c.aplicar(e));
    return c;
  }

  sacar(centavos: number) {
    if (centavos > this.saldo) throw new Error("Saldo insuficiente");   // regra de negócio
    this.registrar({ tipo: "Sacado", centavos });                        // gera o fato
  }

  private registrar(e: Evento) { this.aplicar(e); this.novos.push(e); }

  private aplicar(e: Evento) {
    if (e.tipo === "Depositado") this.saldo += e.centavos;
    if (e.tipo === "Sacado") this.saldo -= e.centavos;
    this.versao++;
  }
}
// Persistência: INSERT dos eventos novos com (agregado_id, versao) UNIQUE
// para detectar conflito de concorrência (controle otimista).
```

| Conceito | O que significa |
|---|---|
| **Event store** | Tabela/log só de **anexar** (append-only) |
| **Concorrência otimista** | `(agregado_id, versao)` único: dois escritores simultâneos conflitam |
| **Snapshot** | Estado salvo a cada N eventos para não reler tudo |
| **Replay** | Reprocessar eventos para reconstruir visões ou corrigir bugs |
| **Versionamento de eventos** | Eventos são **imutáveis**; mudanças usam **upcasting** (converter versão antiga ao ler) ou novos tipos |

### Vantagens e custos

| Vantagens | Custos |
|---|---|
| **Auditoria** completa e natural | Curva de aprendizado alta |
| Reconstituir o passado ("como estava em 10/12?") | Consultas exigem **projeções** (CQRS quase obrigatório) |
| Reprocessar com regra nova | Evolução de eventos é **difícil** (são para sempre) |
| Eventos prontos para integração | Correção de erro = **novo evento** compensatório, não edição |
| | Dados pessoais em log imutável conflitam com **direito ao apagamento** (SIS-26): use *crypto-shredding* |

### Quando vale e quando NÃO

| Vale a pena | NÃO vale |
|---|---|
| Domínio em que o **histórico é o negócio** (ledger, auditoria regulatória, prontuário com trilha) | CRUD comum |
| Precisa reconstituir estados passados | Time sem experiência e sem necessidade comprovada |
| Regras mudam e é preciso **reprocessar** | Só quer "log de auditoria": uma tabela de auditoria resolve |
| | Dados pessoais com apagamento obrigatório sem estratégia |

### CQRS + Event Sourcing

Combinação comum: **eventos** são a fonte da verdade (escrita); **projeções** alimentam modelos de leitura (consulta). Mas **um não exige o outro**: CQRS sem ES é comum e mais simples; ES sem CQRS raramente funciona bem.

## 8. Tabela de decisão

| Situação | Padrão |
|---|---|
| Fluxo entre sistemas que precisa de "tudo ou desfaz" | **Saga** (orquestrada se longa) |
| Gravar dado **e** publicar evento sem perder | **Outbox** |
| Alto volume e Kafka já presente | **CDC sobre a outbox** |
| Leitura e escrita com necessidades diferentes | **CQRS** (comece leve) |
| Histórico/auditoria é central e reprocessar é valioso | **Event Sourcing** |
| CRUD interno de baixo risco | **Nenhum** deles |

## Erros comuns

| Erro | Efeito |
|---|---|
| Tratar compensação como "rollback técnico" | Estado de negócio inconsistente |
| Dual write (banco + broker sem outbox) | Eventos perdidos ou fantasmas |
| Relay sem idempotência no consumidor | Duplicidade |
| CDC publicando tabelas como contrato | Acoplamento ao esquema interno |
| CQRS em tudo | Duas versões de cada coisa para manter |
| Event Sourcing "para ter auditoria" | Complexidade desproporcional |
| Saga sem monitoramento de sagas paradas | Pedidos "presos" invisíveis |
| Esquecer retenção da outbox | Tabela cresce sem limite |

## Exercícios

1. Desenhe a saga "pedido → validação → produção → expedição" e liste a **compensação** de cada passo. Qual passo deve ficar por último e por quê?
2. Implemente a outbox para `ProjetoLiberado` e escreva um teste que derruba o relay após publicar e antes de marcar; mostre que o consumidor idempotente evita duplicidade.
3. Escolha entre coreografia e orquestração para um fluxo de 6 passos com 3 compensações. Justifique.
4. Dê um exemplo de leitura que justificaria CQRS no seu sistema e descreva o nível (1, 2 ou 3) mais simples que resolve.
5. Liste 3 razões para **não** usar Event Sourcing num cadastro de clientes.

## Para memorizar

- Entre sistemas **não há COMMIT único**: use **saga** com compensações de **negócio**.
- **Outbox** resolve o dual write; **CDC** é a versão eficiente, melhor sobre a outbox.
- Tudo é **at-least-once** → **idempotência** em cada camada.
- **CQRS** separa modelos de leitura/escrita; comece pelo nível mais leve.
- **Event Sourcing** é poderoso e caro: só quando o **histórico é o negócio**.

## Aplicação ao cenário industrial (hipótese)

O fluxo comercial → validação → PCP → expedição é uma **saga natural** de poucos passos longos (SIS-28). Se tudo viver no monolito modular com **um** banco, a maior parte vira **transação local**, e a saga só aparece na **fronteira** com sistemas externos: o comercial existente, a nota fiscal e a transportadora. Hipótese: usar **outbox** para publicar `PedidoAprovado` e `ExpedicaoConcluida` ao comercial, com consumidor idempotente, e **orquestração** simples onde houver compensação (ex.: cancelar a reserva de expedição se a validação de engenharia for reprovada). **CQRS leve** (nível 1 ou 2) pode servir ao painel do PCP. **Event Sourcing** só para o **histórico de versões de projeto** se a rastreabilidade for requisito forte, a validar com engenharia e auditoria. A validar: volume, necessidade de reprocessar e quem opera o broker.

Próximo: SIS-21 · Serverless e arquitetura orientada a eventos na AWS
