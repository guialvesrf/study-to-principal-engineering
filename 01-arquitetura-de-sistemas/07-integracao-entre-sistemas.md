# SIS-07 · Integração entre sistemas

> **Resumo:** sistemas raramente vivem sozinhos. Como eles **conversam** (API, fila, evento, arquivo) define acoplamento, resiliência e consistência. Este estudo cobre os estilos de integração, as armadilhas (duplicidade, falha parcial) e os padrões que as resolvem: idempotência, outbox, saga, retry, circuit breaker e anticorruption layer.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-04 e SIS-05.

## Glossário

| Termo | Em português claro |
|---|---|
| **API** | Interface para um sistema pedir algo a outro |
| **Síncrono** | Chama e **espera** a resposta |
| **Assíncrono** | Envia e **segue em frente** (a resposta vem depois, se vier) |
| **Mensageria / fila** | Caixa de correio entre sistemas (produtor → fila → consumidor) |
| **Evento** | Fato ocorrido ("OrdemLiberada") |
| **Comando** | Pedido de ação ("LiberarOrdem") |
| **Idempotência** | Repetir a mesma operação não muda o resultado além da primeira vez |
| **Consistência eventual** | O dado fica igual em todos os lugares **depois de um tempo** |
| **Saga** | Sequência de passos locais com **compensação** em caso de falha |
| **Outbox** | Gravar o evento no mesmo banco/transação do dado e publicar depois |
| **CDC** | Capturar mudanças do banco e transmiti-las (Change Data Capture) |
| **ACL** | Camada que traduz o modelo de outro sistema para o seu |

## 1. Estilos de integração

| Estilo | Como | Acoplamento | Quando |
|---|---|---|---|
| **Arquivo / lote** | Exporta arquivo, outro importa | Baixo, mas lento | Legado, rotinas noturnas |
| **Banco compartilhado** | Dois sistemas no mesmo banco | **Altíssimo** | Evitar |
| **API síncrona** (REST/gRPC) | Pergunta e espera | Médio | Consultas e comandos que exigem resposta imediata |
| **Mensageria assíncrona** | Fila/eventos | Baixo | Fluxos longos, picos, desacoplar disponibilidade |
| **Streaming de eventos** | Log de eventos retido (Kafka) | Baixo | Muitos consumidores, reprocesso histórico |

**Analogia:** API síncrona é **ligar** para alguém e esperar atender; fila é **deixar recado** na caixa postal; arquivo é **mandar carta**.

## 2. API síncrona: REST, gRPC, GraphQL

| Opção | Pontos fortes | Atenção | Bom para |
|---|---|---|---|
| **REST/JSON** | Simples, universal, fácil de depurar | Excesso/falta de dados; contrato solto | APIs públicas, integração geral |
| **gRPC** | Rápido, contrato tipado, streaming | Menos amigável em navegador, ferramentas | Serviço a serviço interno |
| **GraphQL** | Cliente pede exatamente o que precisa | Complexidade de servidor, cache difícil | Apps com telas variadas (ex.: mobile) |
| **Webhook** | Servidor **avisa** quando algo ocorre | Precisa validar origem, tratar repetição | Notificações de terceiros (pagamento, transportadora) |

### Regras de boas APIs

- Contrato explícito (OpenAPI).
- Códigos HTTP corretos; erros padronizados.
- **Paginação** e limites.
- **Autenticação** em toda chamada (nunca confiar na rede interna).
- **Versionamento** (ver seção 9).

## 3. Síncrono × assíncrono: como escolher

| Pergunta | Se SIM → |
|---|---|
| O usuário precisa da resposta **agora** para continuar? | Síncrono |
| O outro sistema pode estar **fora** e não podemos perder o pedido? | Assíncrono (fila) |
| Há **picos** que o outro lado não aguenta? | Assíncrono (a fila absorve) |
| Precisa de **vários** consumidores do mesmo fato? | Evento |
| Processo demora (segundos a minutos)? | Assíncrono + status/notificação |

**Cadeia síncrona longa = disponibilidade multiplicada.** Se A→B→C→D e cada um tem 99,9%, o fluxo tem ~99,6%. Quanto mais elos síncronos, pior.

## 4. Filas e streams (conceitos)

| Conceito | Significado | Exemplo de ferramenta |
|---|---|---|
| **Fila (queue)** | Cada mensagem é consumida **uma vez** por um consumidor | RabbitMQ, SQS |
| **Tópico (pub/sub)** | Mensagem copiada para **vários** assinantes | SNS, tópicos do RabbitMQ |
| **Stream / log** | Eventos **retidos** e relidos por posição | Kafka |
| **Dead-letter queue (DLQ)** | Fila para mensagens que falharam repetidamente | Todas |
| **Garantia de entrega** | *At-most-once*, **at-least-once**, *exactly-once* (difícil) | Padrão prático: at-least-once + idempotência |

**At-least-once significa:** a mensagem **pode chegar duplicada**. Por isso o consumidor precisa ser idempotente.

## 5. Idempotência (a regra de ouro)

**Analogia do elevador:** apertar o botão 5 vezes não chama 5 elevadores. Uma operação idempotente tem o mesmo efeito, repita quantas vezes for.

```ts
// Consumidor idempotente: guarda os IDs de eventos já processados.
// A tabela eventos_processados tem PRIMARY KEY (id_evento): a repetição é rejeitada pelo banco.
import { Pool } from "pg";
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

type OrdemLiberada = { idEvento: string; ordemId: string; pedidoId: string };

export async function tratarOrdemLiberada(ev: OrdemLiberada) {
  const cli = await pool.connect();
  try {
    await cli.query("BEGIN");
    // Tenta registrar o evento; se já existe, ignora (ON CONFLICT DO NOTHING)
    const r = await cli.query(
      "INSERT INTO eventos_processados (id_evento) VALUES ($1) ON CONFLICT DO NOTHING",
      [ev.idEvento],
    );
    if (r.rowCount === 0) { await cli.query("ROLLBACK"); return; } // já processado

    await cli.query(
      "INSERT INTO expedicao_pendentes (ordem_id, pedido_id) VALUES ($1, $2)",
      [ev.ordemId, ev.pedidoId],
    );
    await cli.query("COMMIT");
  } catch (e) {
    await cli.query("ROLLBACK");
    throw e; // a mensagem volta para a fila e será tentada de novo
  } finally {
    cli.release();
  }
}
```

Para APIs: aceite um **`Idempotency-Key`** do cliente e devolva o mesmo resultado se a chave se repetir (essencial em pagamentos).

## 6. Outbox pattern (publicar sem perder nem duplicar a origem)

Problema: gravar no banco **e** publicar na fila são duas operações. Se uma falha, o sistema fica inconsistente.

Solução: gravar o evento numa tabela `outbox` **na mesma transação** do dado; um processo separado lê e publica.

```ts
// Na mesma transação: muda o dado E registra o evento a publicar.
await cli.query("BEGIN");
await cli.query("UPDATE ordens SET status = 'LIBERADA' WHERE id = $1", [ordemId]);
await cli.query(
  "INSERT INTO outbox (id_evento, tipo, payload) VALUES ($1, 'OrdemLiberada', $2)",
  [crypto.randomUUID(), JSON.stringify({ ordemId })],
);
await cli.query("COMMIT");

// Processo "relay" (separado): lê pendentes, publica, marca como enviado.
// Se cair no meio, republica (at-least-once) e o consumidor é idempotente.
```

## 7. Saga (transação entre sistemas)

Não há transação única entre serviços. A saga encadeia **passos locais**; se um falha, executa **compensações** (desfazer lógico).

| Modelo | Como | Prós | Contras |
|---|---|---|---|
| **Coreografia** | Cada serviço reage a eventos e emite o próximo | Sem ponto central, desacoplado | Fluxo difícil de enxergar |
| **Orquestração** | Um orquestrador comanda os passos | Fluxo explícito e rastreável | Orquestrador vira ponto de atenção |

### Exemplo: do pedido à expedição

```
Pedido aprovado (Comercial)
  → Validar projeto (Engenharia)        compensação: reabrir pedido
  → Reservar material (PCP)             compensação: liberar reserva
  → Programar produção (PCP)            compensação: cancelar ordem
  → Preparar expedição (Logística)      compensação: cancelar separação
Se qualquer passo falhar, executa as compensações dos passos já feitos, em ordem inversa.
```

**Compensar não é "rollback"**: o efeito já ocorreu; você faz uma ação que o neutraliza (estorno, cancelamento).

## 8. Resiliência: timeout, retry e circuit breaker

| Técnica | O que faz | Cuidado |
|---|---|---|
| **Timeout** | Desiste de esperar após X ms | Sem timeout, uma chamada lenta trava tudo |
| **Retry com backoff** | Tenta de novo com espera crescente (+ aleatoriedade) | Só para operação **idempotente**; limite o nº de tentativas |
| **Circuit breaker** | Após muitas falhas, "abre" e para de chamar por um tempo | Evita sobrecarregar quem já está mal |
| **Bulkhead** | Isola recursos por dependência | Uma integração lenta não derruba as outras |
| **Fallback** | Resposta alternativa (cache, valor padrão) | Defina o que é aceitável degradar |

```ts
// Retry com backoff exponencial e timeout. Use apenas em operações idempotentes.
async function comRetry<T>(fn: (sinal: AbortSignal) => Promise<T>, tentativas = 3): Promise<T> {
  let ultimoErro: unknown;
  for (let i = 0; i < tentativas; i++) {
    const ctrl = new AbortController();
    const timer = setTimeout(() => ctrl.abort(), 2000); // timeout de 2 s por tentativa
    try {
      return await fn(ctrl.signal);
    } catch (e) {
      ultimoErro = e;
      const espera = 2 ** i * 200 + Math.random() * 100; // 200ms, 400ms, 800ms (+ ruído)
      await new Promise(r => setTimeout(r, espera));
    } finally {
      clearTimeout(timer);
    }
  }
  throw ultimoErro;
}
```

## 9. Contratos e versionamento

O contrato é a **promessa** entre sistemas. Quebrá-lo derruba quem consome.

- Mudança **compatível** (adicionar campo opcional) → sem nova versão.
- Mudança **incompatível** (remover/renomear campo) → nova versão (`/v2`, ou tipo de evento `OrdemLiberada.v2`).
- Consumidor deve **ignorar campos desconhecidos** (*tolerant reader*).
- Mantenha a versão antiga por um **prazo combinado** e meça quem ainda a usa.
- **Teste de contrato** (ex.: Pact): quebra o build se o provedor violar o que o consumidor espera.

## 10. Anticorruption Layer (ACL) e API gateway

- **ACL:** traduz o modelo externo (formato do ERP legado, do provedor) para o **seu** modelo. O domínio não aprende a "língua" do outro sistema. Ver COD-01.
- **API gateway:** porta de entrada única para clientes (app mobile, parceiros): autenticação, limites de taxa, roteamento, cache. Não coloque regra de negócio nele.

## 11. ETL e CDC (mover dados para análise)

| Técnica | O que faz | Quando |
|---|---|---|
| **ETL/ELT em lote** | Extrai, transforma e carrega periodicamente | Relatórios, BI, rotinas noturnas |
| **CDC** | Lê o log do banco e emite mudanças em quase tempo real | Alimentar busca, cache, data warehouse sem alterar a aplicação |

Regra: **relatório pesado não roda no banco transacional.** Replique para uma base de leitura/analítica.

## 12. Aplicação: contratos entre sistemas de produção

Fluxo: **Comercial → Engenharia → PCP → Logística/Expedição**.

| De → Para | Informação | Estilo sugerido | Observação |
|---|---|---|---|
| Comercial → Engenharia | Pedido aprovado com especificação | Evento `PedidoAprovado` | Engenharia valida e responde com evento |
| Engenharia → Comercial | Resultado da validação (aprovado/ajustes) | Evento `ProjetoValidado` / `ProjetoReprovado` | Comercial acompanha status |
| Engenharia → PCP | Lista de materiais e roteiro | Evento + consulta de detalhes por API | Evento leve; detalhes por ID |
| PCP → Logística | Ordem concluída, volumes | Evento `ProducaoConcluida` | Fila com DLQ; idempotência |
| Logística → Comercial | Status de entrega | Evento / webhook da transportadora | Tolerar atraso (consistência eventual) |

Regras do contrato:
- Evento carrega **IDs e fatos**, não o projeto 3D inteiro (arquivo vai por referência: SIS-08).
- Todo evento tem `idEvento`, `versao`, `ocorridoEm`.
- Cada módulo é **dono** do seu dado; os outros guardam **cópia mínima** e a atualizam por evento.

## Erros comuns

| Erro | Efeito |
|---|---|
| Integrar por banco compartilhado | Qualquer mudança de tabela quebra os outros |
| Consumidor não idempotente com at-least-once | Pedido processado em duplicidade |
| Retry sem limite em operação não idempotente | Cobrança/envio repetidos |
| Cadeia longa de chamadas síncronas | Disponibilidade multiplicada para baixo |
| Mudar contrato sem versionar | Consumidores quebram em produção |
| Evento com payload enorme | Fila lenta, custo alto, acoplamento |
| Sem DLQ nem monitoramento da fila | Mensagens perdidas sem ninguém ver |

## Exercícios

1. Para cada caso, escolha síncrono ou assíncrono e justifique: (a) vendedor consulta preço; (b) pedido aprovado dispara validação de engenharia; (c) confirmação de pagamento de um provedor.
2. Reescreva o consumidor da seção 5 para uma **medtech**: evento `ExameLiberado` que atualiza o prontuário.
3. Desenhe a saga do fluxo pedido → expedição com **orquestração** e liste as compensações.
4. Um serviço com 99,9% chama outros 3 de 99,9% em série. Qual a disponibilidade combinada aproximada?
5. Defina um contrato de evento `ProjetoValidado` (campos, versão) e uma mudança compatível e uma incompatível.

## Para memorizar

- Prefira **assíncrono** onde o negócio tolera atraso; **síncrono** onde precisa de resposta agora.
- Mensageria entrega **pelo menos uma vez**: seja **idempotente**.
- **Outbox** garante dado + evento consistentes; **saga** substitui a transação distribuída.
- Timeout, retry com backoff e circuit breaker são obrigatórios em chamadas pela rede.
- Contrato versionado + ACL protegem seu domínio dos outros sistemas.

Próximo: SIS-08
