# SIS-16 · Microsserviços na prática

> **Resumo:** microsserviços não são "monolito em pedaços": são uma troca deliberada de **simplicidade** por **autonomia**. Este estudo mostra como decompor com DDD, como serviços conversam, por que cada um precisa do **seu** banco e quais padrões de resiliência (timeout, retry, circuit breaker, bulkhead) evitam que uma falha derrube tudo. Termina com um checklist honesto: "estamos prontos?".

**Tempo estimado:** 3h · **Pré-requisito:** SIS-05 (monolito ou distribuído), SIS-07 (integração) e COD-01 (DDD estratégico).

## Glossário

| Termo | Em português claro |
|---|---|
| **Microsserviço** | Serviço pequeno, **implantável sozinho**, dono dos seus dados e de uma capacidade de negócio |
| **Bounded context** | Fronteira onde um termo tem um só significado (candidato natural a serviço) |
| **Database per service** | Cada serviço é dono do seu banco; ninguém lê o banco do outro |
| **API composition** | Um componente chama vários serviços e junta as respostas |
| **Distributed monolith** | Serviços separados que **precisam ser implantados juntos**: pior dos dois mundos |
| **Timeout** | Tempo máximo de espera por uma resposta |
| **Retry com backoff** | Tentar de novo esperando cada vez mais |
| **Jitter** | Aleatoriedade na espera, para os clientes não tentarem todos no mesmo instante |
| **Circuit breaker** | "Disjuntor": para de chamar um serviço que está falhando |
| **Bulkhead** | "Anteparo de navio": isola recursos para uma falha não alagar tudo |
| **Fallback** | Plano B quando a chamada falha |
| **Contrato (consumer-driven)** | O consumidor declara o que espera; o provedor prova que cumpre (Pact) |

## 1. Quando os microsserviços fazem sentido (resumo de SIS-05)

**Analogia:** um restaurante pequeno tem uma cozinha. Um hotel com restaurante, lavanderia e eventos tem **departamentos**, cada um com equipe e rotina próprias. Dividir cedo demais cria burocracia (reuniões entre departamentos) sem ganho.

| Ganho real | Custo real |
|---|---|
| Deploy independente por time | Rede entre componentes: latência e falha parcial |
| Escala só do que precisa | Dados distribuídos: sem JOIN, sem transação única |
| Falha isolada (se bem feito) | Observabilidade, CI/CD e segurança **multiplicados** |
| Tecnologias diferentes por problema | Mais coisas para operar e entender |

**Regra:** a arquitetura de serviços espelha a **organização** (lei de Conway, ver SIS-05 e GES-05). Sem times independentes, a independência técnica é ilusória.

## 2. Decompondo com DDD

Ponto de partida: os **bounded contexts** (COD-01), não as tabelas nem as telas.

| Critério | Pergunta | Exemplo (fintech) |
|---|---|---|
| **Capacidade de negócio** | O que a empresa *faz*? | Cobrança, Antifraude, Conta |
| **Coesão de dados** | Quais dados mudam juntos na mesma transação? | Saldo e lançamentos ficam juntos |
| **Ritmo de mudança** | O que muda no mesmo passo? | Regras de tarifa mudam mais que o cadastro |
| **Time dono** | Quem responde por isso? | Um time por serviço |
| **Requisito diferente** | Algo exige escala/segurança própria? | Antifraude com dados sensíveis |

### Tamanho: nem "nano" nem "monolito de serviço"

- **Pequeno demais:** serviço que só existe para fazer um `SELECT`; toda tarefa exige 5 chamadas.
- **Grande demais:** vários contextos misturados; deploy sempre junto.
- **Teste prático:** *um time pequeno consegue entender e operar sozinho?* e *uma mudança comum toca só um serviço?*

```mermaid
flowchart LR
    subgraph Monolito
        A[Cadastro] --- B[Cobrança] --- C[Antifraude] --- D[Extrato]
    end
    Monolito -->|Strangler Fig<br/>extrai um contexto por vez| S1[Serviço Antifraude]
    Monolito --> S2[Serviço Cobrança]
    S1 -.->|eventos| S2
```

**Strangler Fig (resumo):** o novo serviço "estrangula" o monolito aos poucos. Um **proxy/gateway** roteia cada funcionalidade para o novo ou para o antigo, até o monolito poder ser desligado. Detalhes em SIS-15.

## 3. Comunicação entre serviços

| Critério | Síncrona (REST/gRPC) | Assíncrona (Kafka/filas) |
|---|---|---|
| Resposta imediata necessária | **Sim** | Não |
| Acoplamento temporal (os dois precisam estar no ar) | **Alto** | Baixo |
| Depuração | Mais simples | Exige rastreamento (OPS-12) |
| Consistência | Mais fácil de raciocinar | Eventual |
| Pico de carga | Propaga para o provedor | A fila absorve |

**Diretriz:** **consultas** que o usuário espera na tela → síncrono. **Fatos** que outros precisam saber ("pedido aprovado") → evento (SIS-19). Evite cadeias síncronas longas: a disponibilidade multiplica (ver SIS-07).

## 4. Database per service

**Regra:** só o dono acessa o banco. Os outros pedem pela **API** ou assinam **eventos**.

**Analogia:** cada departamento tem seu armário trancado. Se alguém precisa de um documento, **pede** ao dono, em vez de abrir o armário.

| Problema | Como se resolve |
|---|---|
| "Preciso de dados de dois serviços numa tela" | **API composition** (ou um BFF, SIS-18) junta as respostas |
| "Preciso de um relatório com JOIN" | Modelo de leitura/analítico alimentado por eventos (SIS-20, SIS-23) |
| "Preciso do nome do cliente no pedido" | **Copiar** o dado mínimo (nome) no serviço de pedidos, atualizado por evento |
| "Preciso de transação entre dois serviços" | **Saga** (SIS-20), não transação distribuída |

### Dados duplicados: com quem fica a verdade?

| Dado | Dono (fonte da verdade) | Cópia (somente leitura, eventual) |
|---|---|---|
| Cliente (nome, status) | Serviço Cadastro | Pedidos guarda `nome_cliente` e `cliente_id` |
| Limite da conta | Serviço Conta | Antifraude guarda cópia para decidir rápido |

**Regra:** a cópia **nunca** é editada pelo consumidor; ela só reflete o que o dono publicou.

## 5. Contratos entre serviços (Pact, em resumo)

O problema clássico: o provedor muda um campo e **quebra** o consumidor sem perceber. No teste de contrato dirigido pelo consumidor:

1. O **consumidor** escreve o que espera receber.
2. Esse "contrato" vai para um repositório compartilhado (broker).
3. O **provedor** roda o contrato contra a sua API no CI. Se quebrar, o build falha.

```ts
// Exemplo curto (conceito) com Pact: o consumidor declara a expectativa.
// Detalhes e Testcontainers em COD-09.
provider
  .given("existe o pedido 123")
  .uponReceiving("uma consulta de pedido")
  .withRequest({ method: "GET", path: "/pedidos/123" })
  .willRespondWith({
    status: 200,
    body: { id: "123", status: like("APROVADO"), totalCentavos: like(15000) },
  });
```

## 6. Padrões de resiliência (com código)

**Premissa:** em sistema distribuído, a rede **vai** falhar. O objetivo é falhar **de forma controlada**.

### 6.1 Timeout (nunca espere para sempre)

```ts
// Toda chamada remota precisa de um limite de tempo.
export async function chamar(url: string, ms = 2000): Promise<Response> {
  const ctrl = new AbortController();
  const t = setTimeout(() => ctrl.abort(), ms); // cancela se passar do limite
  try {
    return await fetch(url, { signal: ctrl.signal });
  } finally {
    clearTimeout(t);
  }
}
```

**Como escolher o valor:** use o **p99** do provedor + margem (SIS-02). O timeout total do fluxo deve ser **menor** que o do chamador (orçamento de tempo).

### 6.2 Retry com backoff exponencial e jitter

```ts
// Tenta de novo só para erros temporários, esperando cada vez mais.
// Jitter evita que milhares de clientes tentem no mesmo instante ("thundering herd").
export async function comRetry<T>(
  fn: () => Promise<T>,
  max = 4,
  baseMs = 200,
): Promise<T> {
  for (let tentativa = 1; ; tentativa++) {
    try {
      return await fn();
    } catch (e: any) {
      const temporario = e.status === 503 || e.status === 429 || e.name === "AbortError";
      if (!temporario || tentativa >= max) throw e; // erro definitivo: não insiste
      const espera = baseMs * 2 ** (tentativa - 1) * (0.5 + Math.random()); // 100-300ms, 200-600ms...
      await new Promise((r) => setTimeout(r, espera));
    }
  }
}
```

**Cuidados:** só repita operações **idempotentes** (ou com `Idempotency-Key`, SIS-17). Retry sem limite **piora** uma queda (efeito cascata).

### 6.3 Circuit breaker (disjuntor)

```mermaid
stateDiagram-v2
    [*] --> Fechado
    Fechado --> Aberto: falhas >= limite
    Aberto --> MeioAberto: passou o tempo de espera
    MeioAberto --> Fechado: chamada de teste OK
    MeioAberto --> Aberto: chamada de teste falhou
```

```ts
// Disjuntor mínimo: depois de N falhas seguidas, para de chamar por um tempo.
type Estado = "FECHADO" | "ABERTO" | "MEIO_ABERTO";

export class CircuitBreaker {
  private estado: Estado = "FECHADO";
  private falhas = 0;
  private abertoAte = 0;

  constructor(private limite = 5, private esperaMs = 10_000) {}

  async executar<T>(fn: () => Promise<T>, fallback?: () => T): Promise<T> {
    if (this.estado === "ABERTO") {
      if (Date.now() < this.abertoAte) {
        if (fallback) return fallback();           // falha rápida, sem tocar no provedor
        throw new Error("Circuito aberto");
      }
      this.estado = "MEIO_ABERTO";                   // deixa passar UMA chamada de teste
    }
    try {
      const r = await fn();
      this.falhas = 0;
      this.estado = "FECHADO";
      return r;
    } catch (e) {
      this.falhas++;
      if (this.estado === "MEIO_ABERTO" || this.falhas >= this.limite) {
        this.estado = "ABERTO";
        this.abertoAte = Date.now() + this.esperaMs;
      }
      if (fallback) return fallback();
      throw e;
    }
  }
}
```

**Por que ajuda:** quando o provedor está lento, as chamadas ficam presas e **esgotam** threads/conexões do chamador. O disjuntor dá **falha rápida** e deixa o provedor se recuperar.

### 6.4 Bulkhead (anteparo)

**Analogia:** o navio tem compartimentos estanques: um rombo não afunda o navio inteiro.

```ts
// Limita chamadas simultâneas por dependência: uma lenta não consome tudo.
export class Bulkhead {
  private emUso = 0;
  constructor(private max: number) {}

  async executar<T>(fn: () => Promise<T>): Promise<T> {
    if (this.emUso >= this.max) throw new Error("Bulkhead cheio: rejeitando"); // falha rápida
    this.emUso++;
    try { return await fn(); } finally { this.emUso--; }
  }
}

const bulkheadAntifraude = new Bulkhead(20); // só 20 chamadas simultâneas ao antifraude
const bulkheadExtrato = new Bulkhead(50);    // extrato tem o seu próprio limite
```

### 6.5 Fallback e rate limiter

| Padrão | O que faz | Exemplo |
|---|---|---|
| **Fallback** | Resposta alternativa quando falha | Mostrar saldo em cache com aviso "atualizado há 5 min" |
| **Rate limiter** | Limita taxa de chamadas | Proteger o provedor de pagamento (algoritmos em SIS-18) |
| **Degradação graciosa** | Desliga funções secundárias, mantém o essencial | Fora do ar: recomendações; no ar: transferência |

**Combinação típica (de fora para dentro):** *bulkhead → circuit breaker → retry → timeout → chamada*.

## 7. Descoberta, configuração e versionamento

| Tema | Como resolver | Atenção |
|---|---|---|
| **Service discovery** | DNS do orquestrador (Kubernetes, OPS-06) ou registro | Não hardcode IP |
| **Configuração** | Variáveis de ambiente / config central, **segredos em cofre** (SIS-25) | Nada de segredo no repositório |
| **Versionamento** | Mudanças compatíveis (adicionar campo) sem nova versão; breaking → v2 convivendo com v1 (SIS-17) | Defina prazo de desligamento |
| **Observabilidade** | `request-id` propagado em todas as chamadas (OPS-11, OPS-12) | Sem isso, depurar é adivinhar |

## 8. O anti-padrão: distributed monolith

Sinais de que você criou um **monolito distribuído**:

- Para lançar uma funcionalidade é preciso **implantar 4 serviços juntos**.
- Serviços compartilham o **mesmo banco** ou a mesma biblioteca de modelos.
- Uma chamada de tela dispara uma **cadeia síncrona** de 6 serviços.
- Um serviço parado derruba os demais.
- Times precisam de "reunião de sincronização" para qualquer mudança.

**Saída:** voltar para **monolito modular** (SIS-05) ou redesenhar as fronteiras pelo que muda junto.

## 9. Checklist: estamos prontos para microsserviços?

| Pergunta | Se a resposta for NÃO |
|---|---|
| Temos **times** que podem ser donos de serviços? | Fique no monolito modular |
| CI/CD automatizado por serviço (OPS-03)? | Antes, automatize |
| Observabilidade: logs, métricas e traces correlacionados (OPS-10 a OPS-13)? | Você não vai conseguir depurar |
| Alguém já operou containers/orquestrador (OPS-04, OPS-06)? | Aprenda antes |
| As fronteiras (bounded contexts) estão **claras**? | Faça Event Storming (COD-06) |
| Aceitamos **consistência eventual** onde precisar? | Mantenha transação única |
| Há motivo **mensurável** (escala, time, disponibilidade)? | É moda, não decisão |

## Erros comuns

| Erro | Efeito |
|---|---|
| Começar com microsserviços "porque é moderno" | Custo operacional sem benefício |
| Serviços por **tabela** ou por camada (um "serviço de banco") | Cadeias síncronas e acoplamento |
| Banco compartilhado entre serviços | Acoplamento oculto; mudança vira briga |
| Retry sem limite, sem jitter e em operação não idempotente | Cascata de falhas e duplicidade |
| Sem timeout | Threads presas, queda geral |
| Esquecer testes de contrato | Quebra descoberta só em produção |

## Exercícios

1. Pegue um sistema que você conhece e desenhe 4 bounded contexts. Para cada um, diga **dono do dado**, **evento que publica** e **o que consome**.
2. No circuit breaker acima, altere para abrir também por **taxa de erro** (ex.: 50% em 20 chamadas), não só por falhas seguidas.
3. Escreva o fluxo "transferência Pix" com **timeout total de 3 s** e distribua o orçamento entre antifraude, conta e provedor.
4. Liste 3 sinais de distributed monolith no seu ambiente atual (ou imagine um).
5. Defina qual dado "Cliente" será **copiado** para o serviço de pedidos e como a cópia é mantida.

## Para memorizar

- Microsserviços trocam **simplicidade** por **autonomia**: só compensam com times e necessidade reais.
- Fronteira de serviço = **bounded context**; dado tem **um dono**.
- Resiliência: **timeout, retry com backoff+jitter, circuit breaker, bulkhead, fallback**.
- Contratos testados (Pact) evitam quebra silenciosa.
- Se precisa implantar tudo junto, é **monolito distribuído**.

## Aplicação ao cenário industrial (hipótese)

Para o fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, com time pequeno, a hipótese de SIS-28 é **monolito modular** com fronteiras de módulo equivalentes a esses contextos. Os padrões deste estudo ainda valem na **borda**: o sistema comercial existente e provedores externos (transportadora, nota fiscal) são chamados por **adaptador com timeout, retry e circuit breaker**. Um módulo só vira serviço se aparecer um gatilho real: por exemplo, o módulo de geometria 3D precisar de escala ou tecnologia diferente. A validar com números de carga, tamanho de time e disponibilidade exigida pelo PCP.

Próximo: SIS-17 · API-First: OpenAPI e AsyncAPI
