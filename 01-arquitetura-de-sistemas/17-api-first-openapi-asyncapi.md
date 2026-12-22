# SIS-17 · API-First: contratos com OpenAPI e AsyncAPI

> **Resumo:** em API-First, o **contrato vem antes do código**. Você descreve a API (OpenAPI para HTTP, AsyncAPI para eventos), revisa com quem vai consumi-la, gera mocks e clientes, valida no CI e só então implementa. O resultado: menos retrabalho, integração em paralelo e mudanças sem quebrar ninguém.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-07 (integração) e SIS-16 (microsserviços).

## Glossário

| Termo | Em português claro |
|---|---|
| **API-First** | Projetar e acordar o contrato **antes** de programar |
| **OpenAPI (OAS)** | Padrão para descrever APIs HTTP/REST em YAML/JSON |
| **AsyncAPI** | Padrão equivalente para APIs de **eventos/mensagens** |
| **JSON Schema** | Linguagem para descrever e validar a forma de um JSON |
| **Contract-first × code-first** | Escrever o contrato primeiro × gerar o contrato a partir do código |
| **Breaking change** | Mudança que **quebra** quem já usa a API |
| **Tolerant reader** | Consumidor que ignora campos desconhecidos |
| **Idempotency-Key** | Cabeçalho que torna uma chamada repetível sem duplicar efeito |
| **Spectral** | Linter que verifica se o contrato segue as regras da casa |
| **Schema registry** | Catálogo versionado dos formatos de eventos |
| **RFC 9457** | Padrão de resposta de erro em HTTP (`problem+json`) |

## 1. Por que o contrato primeiro?

**Analogia da planta da casa:** o arquiteto desenha a planta, o dono aprova, e **só então** o pedreiro constrói. Se a planta nasce do prédio pronto, qualquer erro já está de pé.

| Sem API-First | Com API-First |
|---|---|
| Front espera o back terminar | Front usa **mock** gerado do contrato desde o dia 1 |
| Cada time interpreta a API de um jeito | Contrato único, revisado |
| Mudança quebra o consumidor em produção | Mudança validada no CI antes do merge |
| Documentação desatualizada | Documentação **é** o contrato |

**Fluxo recomendado:**

```mermaid
flowchart LR
    A[Rascunho do contrato<br/>OpenAPI/AsyncAPI] --> B[Revisão com consumidores]
    B --> C[Lint e regras da casa<br/>Spectral]
    C --> D[Mock + clientes gerados]
    D --> E[Implementação]
    E --> F[Teste de contrato no CI]
    F --> G[Publicação no catálogo]
```

## 2. Design de recursos REST

**Recurso é substantivo; o verbo é o método HTTP.**

| Boa prática | Exemplo bom | Exemplo ruim |
|---|---|---|
| Substantivos no plural | `GET /pedidos/123` | `GET /buscarPedido?id=123` |
| Hierarquia pelo relacionamento | `GET /pedidos/123/itens` | `GET /itensDoPedido` |
| Ações que não cabem em CRUD como sub-recurso | `POST /pedidos/123/cancelamento` | `POST /cancelarPedido` |
| Nomes consistentes (minúsculas, hífen) | `/ordens-producao` | `/OrdensProducao_v2` |

### Métodos e status

| Método | Uso | Idempotente? | Status típicos |
|---|---|---|---|
| `GET` | Ler | Sim | 200, 404 |
| `POST` | Criar / ação | **Não** (use Idempotency-Key) | 201, 202, 400, 409 |
| `PUT` | Substituir | Sim | 200, 204 |
| `PATCH` | Alterar parte | Depende | 200, 204 |
| `DELETE` | Remover | Sim | 204, 404 |

| Status | Quando |
|---|---|
| **200/201/204** | Sucesso / criado / sem corpo |
| **202** | Aceito, será processado depois (assíncrono) |
| **400** | Requisição inválida |
| **401 / 403** | Não autenticado / sem permissão |
| **404** | Não existe |
| **409** | Conflito (ex.: versão desatualizada) |
| **422** | Entendi, mas viola regra de negócio |
| **429** | Muitas requisições (rate limit, SIS-18) |
| **5xx** | Erro do servidor (não culpe o cliente) |

### Paginação e filtros

| Estilo | Como | Quando |
|---|---|---|
| **Offset** | `?pagina=3&tamanho=50` | Listas pequenas e estáveis |
| **Cursor** | `?apos=eyJpZCI6MTIzfQ&limite=50` | Listas grandes ou que mudam (**preferir**) |
| **Filtros** | `?status=APROVADO&de=2026-12-01` | Datas em ISO 8601 |
| **Ordenação** | `?ordenar=-criadoEm` | `-` para decrescente |

Sempre defina **limite máximo** de página (proteção, ver OWASP em SIS-18).

### Erros padronizados (RFC 9457, `application/problem+json`)

```json
{
  "type": "https://api.exemplo.interno/erros/saldo-insuficiente",
  "title": "Saldo insuficiente",
  "status": 422,
  "detail": "A conta não possui saldo para a transferência de R$ 1.500,00.",
  "instance": "/transferencias/9f2c",
  "traceId": "4bf92f3577b34da6"
}
```

Mesmo formato em **todas** as APIs: o consumidor trata erro uma vez só. Não exponha detalhes internos (stack trace, SQL).

### Idempotency-Key (essencial em operações financeiras)

```ts
// Servidor: se a chave já foi vista, devolve o MESMO resultado, sem repetir o efeito.
// Tabela idempotencia(chave PK, resposta_json, criado_em).
app.post("/transferencias", async (req, res) => {
  const chave = req.header("Idempotency-Key");
  if (!chave) return res.status(400).json({ title: "Idempotency-Key obrigatório" });

  const anterior = await db.query(
    "SELECT resposta_json FROM idempotencia WHERE chave = $1", [chave]);
  if (anterior.rowCount) return res.status(200).json(anterior.rows[0].resposta_json);

  const resultado = await transferir(req.body);   // efeito real, feito uma vez
  await db.query(
    "INSERT INTO idempotencia (chave, resposta_json) VALUES ($1, $2)",
    [chave, JSON.stringify(resultado)]);
  return res.status(201).json(resultado);
});
// ponto de atenção: duas requisições simultâneas com a mesma chave exigem
// PRIMARY KEY + tratamento do conflito (reservar a chave antes de processar).
```

## 3. OpenAPI 3.x: exemplo completo comentado

```yaml
openapi: 3.0.3
info:
  title: API de Pedidos            # nome exibido na documentação
  version: 1.2.0                   # versão do CONTRATO (semântica: major.minor.patch)
  description: Cria e consulta pedidos aprovados pelo comercial.
servers:
  - url: https://api.exemplo.interno/v1   # versão major na URL (uma das estratégias)
security:
  - bearerAuth: []                 # exige token em todas as rotas (exceto onde sobrescrito)
paths:
  /pedidos:
    post:
      summary: Cria um pedido
      operationId: criarPedido     # vira o nome do método no cliente gerado
      parameters:
        - in: header
          name: Idempotency-Key    # evita duplicar o pedido em retry
          required: true
          schema: { type: string, maxLength: 64 }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/NovoPedido' }
      responses:
        '201':
          description: Pedido criado
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Pedido' }
        '422':
          description: Regra de negócio violada
          content:
            application/problem+json:
              schema: { $ref: '#/components/schemas/Problema' }
  /pedidos/{id}:
    get:
      summary: Consulta um pedido
      operationId: obterPedido
      parameters:
        - in: path
          name: id
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Pedido encontrado
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Pedido' }
        '404':
          description: Não encontrado
components:
  securitySchemes:
    bearerAuth: { type: http, scheme: bearer, bearerFormat: JWT }
  schemas:
    NovoPedido:
      type: object
      required: [clienteId, itens]
      properties:
        clienteId: { type: string, format: uuid }
        itens:
          type: array
          minItems: 1
          maxItems: 200            # limite explícito (defesa contra abuso)
          items:
            type: object
            required: [produtoId, quantidade]
            properties:
              produtoId: { type: string }
              quantidade: { type: integer, minimum: 1, maximum: 10000 }
    Pedido:
      type: object
      properties:
        id: { type: string, format: uuid }
        status: { type: string, enum: [RASCUNHO, APROVADO, EM_PRODUCAO, EXPEDIDO] }
        totalCentavos: { type: integer }     # dinheiro em centavos (inteiro)
        criadoEm: { type: string, format: date-time }
    Problema:
      type: object
      properties:
        type: { type: string }
        title: { type: string }
        status: { type: integer }
        detail: { type: string }
```

## 4. AsyncAPI: o contrato dos eventos

OpenAPI descreve **chamadas**; AsyncAPI descreve **mensagens** (canais, operações, payloads).

```yaml
asyncapi: 2.6.0
info:
  title: Eventos de Pagamento
  version: 1.0.0
channels:
  pagamentos.pix.realizado.v1:        # nome do tópico/fila (versão no nome)
    publish:                          # quem PUBLICA este evento
      summary: Um Pix foi liquidado
      message:
        name: PixRealizado
        contentType: application/json
        payload:
          type: object
          required: [idEvento, transferenciaId, valorCentavos, ocorridoEm]
          properties:
            idEvento: { type: string, format: uuid }       # base da idempotência (SIS-19)
            transferenciaId: { type: string }
            valorCentavos: { type: integer, minimum: 1 }
            ocorridoEm: { type: string, format: date-time }
```

**Regras:** o evento é um **fato no passado**, com `idEvento` único, data e versão. Detalhes de brokers em SIS-19.

## 5. Gerando coisas a partir do contrato

| Gera | Para quê | Exemplos de ferramenta (conceito) |
|---|---|---|
| **Mock server** | O front trabalha antes do back existir | Prism, mocks do próprio gateway |
| **Cliente tipado** | Consumidor sem escrever HTTP à mão | openapi-generator, openapi-typescript |
| **Stubs de servidor** | Esqueleto com rotas e tipos corretos | openapi-generator |
| **Documentação** | Portal navegável | **Redoc**, **Swagger UI** |
| **Testes de contrato** | Garantir que a implementação cumpre | Schemathesis, Dredd, Pact (COD-09) |

```ts
// Cliente tipado gerado: o compilador avisa se o contrato mudar.
import createClient from "openapi-fetch";
import type { paths } from "./gerado/api-pedidos"; // tipos gerados do OpenAPI

const api = createClient<paths>({ baseUrl: process.env.API_PEDIDOS_URL });
const { data, error } = await api.GET("/pedidos/{id}", { params: { path: { id: "…" } } });
```

## 6. Contract-first × code-first

| Critério | Contract-first | Code-first |
|---|---|---|
| Quem manda | O **contrato** | O **código** |
| Revisão antes de programar | **Sim** | Só depois |
| Risco | Contrato e código divergirem (mitigar com teste de contrato) | Contrato "vaza" detalhes internos |
| Bom para | APIs de **fronteira**, vários consumidores | APIs internas simples, protótipos |

**Diretriz:** API que cruza **time ou sistema** → contract-first. Endpoint interno descartável → code-first está bom.

## 7. Validando contrato no CI (linter)

Um linter (como **Spectral**) aplica regras da empresa **automaticamente** no pull request.

```yaml
# .spectral.yaml: regras da casa (conceito)
extends: ["spectral:oas"]
rules:
  operation-operationId: error        # toda operação tem nome
  operation-description: warn
  paths-kebab-case:                   # regra personalizada: caminhos em kebab-case
    given: "$.paths[*]~"
    then: { function: pattern, functionOptions: { match: "^(\\/[a-z0-9{}-]+)+$" } }
```

Complementos no pipeline (OPS-03): **detecção de breaking change** (comparar contrato novo × anterior, ex.: oasdiff), teste de contrato e publicação no catálogo.

## 8. Versionamento e compatibilidade

| Mudança | Breaking? | Ação |
|---|---|---|
| Adicionar campo **opcional** na resposta | Não | Publicar normalmente |
| Adicionar endpoint novo | Não | Normal |
| Adicionar campo **obrigatório** na requisição | **Sim** | Nova versão ou campo opcional com default |
| Remover/renomear campo | **Sim** | Nova versão + período de convivência |
| Mudar tipo (`string` → `number`) | **Sim** | Nova versão |
| Restringir valores aceitos | **Sim** | Nova versão |
| Mudar significado sem mudar forma | **Sim (o pior)** | Nova versão e comunicar |

**Tolerant reader (lei de Postel):** o consumidor **ignora campos que não conhece** e não depende da ordem. Assim o provedor pode **adicionar** sem quebrar.

**Estratégias de versão:** na URL (`/v1/`), cabeçalho ou media type. Escolha **uma**, documente prazo de desligamento (ciclo de vida em SIS-18).

## 9. gRPC e Protobuf (resumo)

| Tema | gRPC/Protobuf |
|---|---|
| Contrato | Arquivo `.proto` (tipado, compacto) |
| Evolução | Números de campo estáveis; **nunca reutilize** número removido |
| Bom para | Serviço-a-serviço interno de alto volume |
| Atenção | Navegador exige proxy (gRPC-Web); mais difícil de depurar manualmente |

```proto
// Regra de ouro: numeração dos campos NUNCA muda.
message Pedido {
  string id = 1;
  int64 total_centavos = 2;
  reserved 3;            // campo removido: número bloqueado para sempre
}
```

## 10. Evolução de eventos (schema registry)

Eventos vivem **anos** e são relidos (replay). Regras:

- **Compatibilidade para trás:** consumidores novos leem eventos antigos.
- **Compatibilidade para frente:** consumidores antigos leem eventos novos (ignoram campos novos).
- Um **schema registry** guarda cada versão do schema (Avro/JSON Schema/Protobuf) e **recusa** publicação incompatível.
- Para mudança breaking: **novo tipo/tópico versionado** (`PixRealizado.v2`) e período de dupla publicação.

## Erros comuns

| Erro | Efeito |
|---|---|
| Contrato escrito **depois** e nunca atualizado | Documentação mente |
| Verbos na URL (`/criarPedido`) | API inconsistente |
| Sempre `200` com erro no corpo | Clientes e monitoramento não detectam falha |
| Paginação sem limite máximo | Abuso e lentidão |
| Mudança breaking sem versionar | Quebra de consumidores em produção |
| Expor o modelo interno do banco como contrato | Acoplamento e vazamento |
| Eventos sem `idEvento`, sem data, sem versão | Impossível deduplicar e evoluir |

## Exercícios

1. Escreva o OpenAPI de `POST /ordens-producao` e `GET /ordens-producao/{id}`, com erros em `problem+json` e limite de paginação.
2. Classifique como breaking ou não: (a) renomear `status` para `situacao`; (b) adicionar `prioridade` opcional; (c) tornar `cliente` obrigatório; (d) trocar `total` de decimal para centavos inteiros.
3. Escreva o AsyncAPI do evento `PedidoAprovado` com `idEvento`, `pedidoId`, `valorCentavos` e `ocorridoEm`.
4. Crie 3 regras de lint para a sua equipe (ex.: erros sempre em `problem+json`).
5. Explique em duas frases por que `Idempotency-Key` é indispensável em `POST /transferencias`.

## Para memorizar

- **Contrato primeiro**, revisado, com mock e lint antes do código.
- OpenAPI para HTTP, **AsyncAPI** para eventos, **JSON Schema** para validar.
- Erros em **RFC 9457**; `Idempotency-Key` em operações que mudam dinheiro/estado.
- Adicionar opcional é seguro; **remover, renomear e tornar obrigatório quebra**.
- Eventos precisam de **id, data e versão** e de schema registry.

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, cada passagem é um **contrato**. Hipótese: um OpenAPI para o que o comercial existente expõe (pedido aprovado, cliente) e um AsyncAPI para eventos como `PedidoAprovado`, `ProjetoLiberado`, `OrdemProducaoConcluida` e `ExpedicaoConcluida`. O contrato de `ProjetoLiberado` deve carregar **versão do projeto** e **referência ao arquivo CAD** (não o arquivo, ver SIS-08). O app mobile de vendedores consome a API com `Idempotency-Key`, para a sincronização offline não duplicar pedidos (OPS-15). A validar com o time do comercial: se há API, quais campos e qual estabilidade.

Próximo: SIS-18 · API Gateway, BFF, governança e OWASP API Top 10
