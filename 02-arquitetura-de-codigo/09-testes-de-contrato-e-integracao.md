# COD-09 · Testes de contrato e de integração (Pact e Testcontainers)

> **Resumo:** quando um sistema conversa com outro (banco, API, fila), os bugs mais caros moram **na fronteira**. Testes de **integração** provam que o seu código funciona com a dependência **real** (Testcontainers). Testes de **contrato** provam que consumidor e provedor **concordam sobre o formato** da conversa, sem subir os dois juntos (Pact).

**Tempo estimado:** 2h30 · **Pré-requisito:** COD-08 (pirâmide de testes) e SIS-07 (integração entre sistemas).

## Glossário

| Termo | Em português claro |
|---|---|
| **Teste de integração** | Verifica o código com uma dependência real (ex.: Postgres de verdade) |
| **Testcontainers** | Biblioteca que sobe containers descartáveis dentro do teste |
| **Consumidor (consumer)** | Quem chama (ex.: módulo de Validação) |
| **Provedor (provider)** | Quem responde (ex.: sistema Comercial) |
| **Contrato** | O acordo: "se eu pedir X, recebo Y neste formato" |
| **Pact** | Ferramenta de contrato dirigido pelo consumidor |
| **Pact Broker** | Servidor que guarda contratos e resultados de verificação |
| **can-i-deploy** | Pergunta ao broker: "esta versão é segura para ir à produção?" |
| **Mock de serviço** | Servidor falso que imita uma API (WireMock, MSW) |

## 1. Por que a fronteira é o ponto fraco

**Analogia da peça de encaixe:** duas fábricas produzem peças que precisam se encaixar. Cada uma testa a sua peça isolada e passa. Na montagem final, não encaixa: a medida combinada mudou sem aviso. Teste de contrato é o **gabarito de medida** compartilhado.

Falhas típicas de fronteira:
- Campo renomeado, removido ou com tipo diferente.
- Banco real com comportamento que o fake não reproduz (collation, índice único, tipo de data).
- Fila entregando duas vezes (idempotência, SIS-19).

## 2. Integração × contrato × E2E

| | Integração | Contrato | E2E |
|---|---|---|---|
| **Pergunta** | Meu código funciona com a dependência real? | Consumidor e provedor concordam no formato? | O fluxo completo funciona? |
| **Sobe o quê** | Seu código + dependência (container) | Cada lado **sozinho** | Todos os sistemas |
| **Velocidade** | Segundos | Segundos | Minutos |
| **Frágil?** | Pouco | Pouco | **Muito** |
| **Acha** | Erro de SQL, mapeamento, migração | Quebra de compatibilidade entre times | Erro de configuração e de fluxo |
| **Quantidade** | Alguns por adaptador | Um por integração | 3 a 5 jornadas |

## 3. Testes de integração

**Escopo:** um **adaptador** (COD-03) com a dependência real. Exemplo: o `ContaRepositoryPostgres` contra um Postgres de verdade.

Regras:
- Teste o adaptador, **não** a regra de negócio (essa já foi coberta na unidade).
- Cada teste começa de um estado conhecido (limpe os dados).
- Dados **fictícios**, nunca cópia de produção (LGPD, SIS-10).

## 4. Testcontainers (dependência real, descartável)

**Analogia da bancada limpa:** a cada experimento, uma bancada nova, do mesmo modelo da fábrica, que é jogada fora no fim.

```ts
// conta-repository-postgres.int.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from "vitest";
import { PostgreSqlContainer, StartedPostgreSqlContainer } from "@testcontainers/postgresql";
import { Client } from "pg";
import { ContaRepositoryPostgres } from "./conta-repository-postgres";
import { Conta } from "../domain/conta";
import { Dinheiro } from "../domain/dinheiro";

let container: StartedPostgreSqlContainer;
let client: Client;
let repo: ContaRepositoryPostgres;

beforeAll(async () => {
  // Use a MESMA versão major do banco de produção (verifique na documentação a tag disponível)
  container = await new PostgreSqlContainer("postgres:16-alpine").start();
  client = new Client({ connectionString: container.getConnectionUri() });
  await client.connect();

  // Aplica a migração real (o mesmo script que vai para produção)
  await client.query(`
    CREATE TABLE contas (
      id TEXT PRIMARY KEY,
      saldo_centavos BIGINT NOT NULL CHECK (saldo_centavos >= 0)
    )`);
  repo = new ContaRepositoryPostgres(client);
}, 60_000); // subir o container leva segundos

afterAll(async () => {
  await client.end();
  await container.stop(); // descarta o container
});

beforeEach(async () => {
  await client.query("TRUNCATE contas"); // estado conhecido em cada teste
});

describe("ContaRepositoryPostgres", () => {
  it("salva e recupera uma conta", async () => {
    await repo.salvar(new Conta("A", Dinheiro.deCentavos(10_000)));
    const lida = await repo.buscarPorId("A");
    expect(lida?.saldoEmCentavos).toBe(10_000);
  });

  it("o banco recusa saldo negativo (constraint)", async () => {
    // A constraint do banco é a última linha de defesa: teste que ela existe
    await expect(
      client.query("INSERT INTO contas VALUES ($1, $2)", ["B", -1]),
    ).rejects.toThrow();
  });
});
```

| Vantagem | Custo |
|---|---|
| Banco real: acha erro de SQL, constraint e migração | Segundos a mais por suíte |
| Sem instalar nada na máquina (só Docker) | Exige Docker no CI e no notebook |
| Serve também para Kafka, RabbitMQ, Redis | Imagens grandes: cache no CI |

Dicas: reaproveite **um container por suíte** (não por teste); rode em paralelo com bancos separados; verifique na documentação oficial os módulos disponíveis (`@testcontainers/postgresql`, `@testcontainers/kafka` etc.) e a configuração de Docker no seu CI.

## 5. Testes de contrato dirigidos pelo consumidor (Pact)

Fluxo em 5 passos:

1. O **consumidor** escreve um teste dizendo **o que precisa** do provedor. A ferramenta gera um arquivo de contrato (*pact file*).
2. O contrato é **publicado** no Pact Broker.
3. O **provedor** baixa o contrato e **verifica** que sua API realmente o atende.
4. O resultado vai para o broker.
5. Antes do deploy, `can-i-deploy` responde se há incompatibilidade.

**Consumidor dirigido** significa: o contrato contém só o que o consumidor **realmente usa**. O provedor pode mudar o resto à vontade.

### Teste do consumidor

```ts
// validacao-engenharia/comercial-client.pact.test.ts
import { PactV3, MatchersV3 } from "@pact-foundation/pact";
import { describe, it, expect } from "vitest";
import { ComercialClient } from "./comercial-client";

const { string, integer, regex, eachLike } = MatchersV3;

const pact = new PactV3({
  consumer: "modulo-validacao",
  provider: "sistema-comercial",
});

describe("Contrato: módulo de validação consulta o comercial", () => {
  it("devolve pedido aprovado com itens", async () => {
    pact
      .given("o pedido 1001 existe e está aprovado") // estado que o provedor deve preparar
      .uponReceiving("uma consulta de pedido aprovado")
      .withRequest({ method: "GET", path: "/pedidos/1001" })
      .willRespondWith({
        status: 200,
        headers: { "Content-Type": "application/json" },
        body: {
          id: string("1001"),
          status: regex("APROVADO", "APROVADO|PENDENTE|CANCELADO"),
          itens: eachLike({ sku: string("PERFIL-AL-40"), quantidade: integer(2) }),
        },
      });

    // O Pact sobe um servidor falso que responde conforme o contrato
    await pact.executeTest(async (mockServer) => {
      const cliente = new ComercialClient(mockServer.url);
      const pedido = await cliente.buscarPedido("1001");
      expect(pedido.status).toBe("APROVADO");
      expect(pedido.itens.length).toBeGreaterThan(0);
    });
  });
});
```

### Verificação no provedor

```ts
// sistema-comercial/pact-provedor.test.ts
import { Verifier } from "@pact-foundation/pact";

// Sobe a API real (com banco de teste) em outra porta antes de verificar
await new Verifier({
  provider: "sistema-comercial",
  providerBaseUrl: "http://localhost:3000",
  pactBrokerUrl: process.env.PACT_BROKER_URL,      // vem do ambiente, nunca no código
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,  // idem
  providerVersion: process.env.GIT_SHA,
  publishVerificationResult: process.env.CI === "true",
  stateHandlers: {
    // Prepara os dados do estado combinado no contrato (dados fictícios)
    "o pedido 1001 existe e está aprovado": async () => {
      await criarPedidoDeTeste({ id: "1001", status: "APROVADO" });
    },
  },
}).verifyProvider();
```

### can-i-deploy no pipeline

```bash
# Falha o pipeline se a versão do consumidor não é compatível com o que está em produção
pact-broker can-i-deploy \
  --pacticipant modulo-validacao \
  --version "$GIT_SHA" \
  --to-environment producao
```

Observação: a API do Pact muda entre versões; confirme nomes e opções na documentação oficial antes de copiar.

## 6. Contratos de eventos e mensageria

Contrato não é só HTTP. O evento `PedidoAprovado` publicado em uma fila tem consumidores que dependem dos campos.

- O **Pact para mensagens** (`MessageConsumerPact`) verifica que o evento que o provedor **publica** contém o que o consumidor **lê**.
- Para eventos, defina também um **esquema versionado** (JSON Schema ou AsyncAPI, ver SIS-17) e um registro de esquemas.
- Eventos são mais difíceis de mudar que APIs, porque há consumidores desconhecidos: prefira **adicionar** campos e evitar remover (compatibilidade para trás).

## 7. Contratos com OpenAPI

Alternativa ou complemento: o provedor publica um **OpenAPI** (SIS-17) e:
- gera-se o cliente e os tipos do consumidor a partir dele;
- ferramentas verificam que a implementação **respeita** a especificação;
- um teste compara a versão nova com a anterior e **falha em mudança que quebra** compatibilidade.

| | Pact (consumidor) | OpenAPI (provedor) |
|---|---|---|
| Quem escreve | Consumidor | Provedor |
| Mostra | O que **cada consumidor usa** | Tudo que a API **oferece** |
| Ponto forte | Sabe quem quebra se mudar | Documentação e geração de código |

Podem coexistir: OpenAPI como vitrine, Pact como rede de segurança.

## 8. Versionamento e compatibilidade

| Mudança | Compatível? | Prática |
|---|---|---|
| Adicionar campo opcional | Sim | Livre |
| Remover ou renomear campo | **Não** | Nova versão; período de convivência |
| Mudar tipo (texto → número) | **Não** | Nova versão |
| Ampliar valores de um enum | Cuidado | Consumidor deve tolerar valor desconhecido |

Princípio de Postel: **seja liberal no que recebe, conservador no que envia**. Consumidores devem ignorar campos desconhecidos.

## 9. Mocks de serviço (WireMock, MSW)

Quando não há contrato formal ou a dependência é de terceiros (transportadora, provedor de nota fiscal):
- **WireMock** ou **MSW** simulam a API com respostas gravadas.
- Útil para testar **falhas** (timeout, erro 500, resposta lenta) que a API real raramente produz.
- Risco: o mock **diverge** da API real. Mitigue com um teste de integração periódico contra o ambiente de sandbox do provedor.

## 10. Ambientes e dados de teste (LGPD)

- Use **dados fictícios** gerados por código (fábricas de dados), nunca extração de produção.
- Se for indispensável usar dados reais, **anonimize** antes e valide com o jurídico/DPO.
- Segredos de teste (tokens do broker, do sandbox) em **variáveis de ambiente do CI**, nunca no repositório.

## 11. Isolamento e flakiness

| Risco | Prática |
|---|---|
| Testes que dependem uns dos outros | Cada teste prepara e limpa o próprio estado |
| Porta fixa ocupada | Deixe o Testcontainers escolher portas aleatórias |
| Relógio e fuso | Injete relógio falso |
| Serviço externo instável | Mock + teste de sandbox separado |
| Teste lento | Container por suíte, não por teste |

## 12. Exemplo de pipeline

```yaml
# .github/workflows/integracao.yml (esboço)
name: integracao-e-contrato
on: [pull_request]
jobs:
  consumidor:
    runs-on: ubuntu-latest   # runners com Docker permitem Testcontainers
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: ".nvmrc", cache: npm }
      - run: npm ci
      - run: npm run test:integration   # Testcontainers
      - run: npm run test:contract      # gera o pact file
      - name: Publica contrato
        run: npx pact-broker publish ./pacts --consumer-app-version "$GITHUB_SHA"
        env:
          PACT_BROKER_BASE_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
      - name: Posso fazer deploy?
        run: npx pact-broker can-i-deploy --pacticipant modulo-validacao --version "$GITHUB_SHA" --to-environment producao
        env:
          PACT_BROKER_BASE_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
```

## Erros comuns

| Erro | Efeito |
|---|---|
| Testar integração com fake que não imita o banco real | Bug só aparece em produção |
| Contrato com campos que o consumidor nem usa | Trava a evolução do provedor sem motivo |
| Contrato nunca verificado pelo provedor | Falsa segurança |
| Pular `can-i-deploy` | Deploy quebra o consumidor |
| Container novo por teste | Suíte lenta demais |
| Dados reais de clientes nos testes | Risco de LGPD |
| Segredo do broker no repositório | Vazamento de credencial |

## Exercícios

1. Escreva o teste de integração do `ContaRepositoryPostgres` para a regra "id duplicado é rejeitado".
2. Para o evento `PedidoAprovado`, liste os campos que o módulo de Validação **realmente usa** e escreva o contrato mínimo.
3. Classifique cada mudança como compatível ou não: renomear `sku` para `codigo`; adicionar `observacao` opcional; trocar `quantidade` de inteiro para texto.
4. Em que situação você preferiria WireMock a Pact?
5. Desenhe quem é consumidor e quem é provedor entre comercial, validação, PCP e logística.

## Para memorizar

- **Integração** prova que o adaptador funciona com a dependência real (Testcontainers).
- **Contrato** prova que consumidor e provedor concordam, sem subir os dois.
- **Dirigido pelo consumidor**: só entra no contrato o que é usado.
- **can-i-deploy** barra deploy incompatível.
- Dados **fictícios**; segredos em **variáveis do CI**.

## Aplicação ao cenário industrial (hipótese)

O fluxo comercial → engenharia → PCP → logística tem **quatro fronteiras** onde um campo alterado pode parar a fábrica. Hipótese: priorize **contrato** nas duas fronteiras com o **comercial já pronto** (você não controla as mudanças dele) e nos eventos `PedidoAprovado` e `ProjetoLiberado`; use **Testcontainers** nos repositórios e no armazenamento de arquivos CAD (SIS-08); mantenha E2E só para a jornada completa de um pedido. Se for um monolito modular (SIS-28), os módulos internos podem usar testes de arquitetura (COD-10) em vez de Pact; confirme a escolha com o time.

Próximo: COD-10 · Testes de arquitetura (ArchUnit) e análise estática (SonarQube)
