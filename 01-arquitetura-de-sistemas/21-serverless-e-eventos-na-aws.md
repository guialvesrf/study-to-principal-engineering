# SIS-21 · Serverless e arquitetura orientada a eventos na AWS

> **Resumo:** *serverless* não significa "sem servidor", significa **sem gerenciar servidor**: você entrega a função e a nuvem cuida de execução, escala e capacidade, cobrando **por uso**. Combinado com mensageria (SQS, SNS, EventBridge), orquestração (Step Functions) e banco gerenciado (DynamoDB), forma uma arquitetura **orientada a eventos** que escala sozinha. Este estudo mostra como cada peça funciona, como desenhá-las juntas e **quando NÃO usar**.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-04 (estilos), SIS-07 (integração) e OPS-02 (cloud). Nomes de serviços, limites e preços mudam: **confirme sempre na documentação oficial da AWS** antes de decidir.

## Glossário

| Termo | Em português claro |
|---|---|
| **FaaS** | *Function as a Service*: você sobe uma função, a nuvem a executa sob demanda (ex.: AWS Lambda) |
| **BaaS** | *Backend as a Service*: serviços prontos (banco, autenticação, fila) usados em vez de código próprio |
| **Cold start** | Atraso da primeira execução de uma função "fria", que precisa ser preparada |
| **Concorrência** | Quantas execuções da função rodam ao mesmo tempo |
| **Fila (SQS)** | Buffer de mensagens: o produtor deposita, o consumidor retira no seu ritmo |
| **Tópico (SNS)** | Canal *publish/subscribe*: uma publicação chega a vários assinantes (fan-out) |
| **Barramento de eventos (EventBridge)** | Roteador de eventos por regras, entre serviços e sistemas |
| **State machine** | Máquina de estados: fluxo de passos com decisões, retries e tratamento de erro |
| **DLQ** | *Dead Letter Queue*: fila de mensagens que falharam repetidamente |
| **Partition key** | Chave que decide em qual partição o item do DynamoDB vive |
| **IaC** | Infraestrutura como código (ver OPS-03 e OPS-08) |

## 1. O que é serverless (e o que não é)

**Analogia do táxi × carro próprio:** com carro próprio (servidor), você paga seguro, garagem e manutenção mesmo parado. Com táxi (serverless), paga pela corrida. Se rodar o dia inteiro, o táxi sai mais caro; se rodar pouco, sai mais barato.

| Característica | Servidor/contêiner (OPS-04, OPS-06) | Serverless |
|---|---|---|
| Quem gerencia a máquina | Você (ou o orquestrador) | A nuvem |
| Escala | Você configura (HPA, instâncias) | Automática, até limites da conta |
| Custo | Por capacidade reservada | Por requisição e tempo de execução |
| Estado local | Possível | **Não confie nele** (a função some) |
| Tempo máximo de execução | Ilimitado | Limitado (consulte o limite vigente) |
| Latência de partida | Já está de pé | Pode haver *cold start* |

### Modelo de custo por uso (conta de padeiro, sem cravar preços)

Custo ≈ **(nº de execuções × preço por execução) + (GB-segundo × preço)** + serviços acessórios (fila, banco, logs).
Para estimar: pegue o volume mensal esperado, o tempo médio e a memória configurada, e use a **calculadora oficial do provedor**. Compare com o custo de uma instância pequena sempre ligada. Em geral:

- **Tráfego baixo ou em picos** (processar um arquivo quando alguém sobe): serverless tende a vencer.
- **Tráfego alto e constante**: contêiner/VM reservada tende a ser mais barata e previsível.

## 2. AWS Lambda

### 2.1 Conceitos que o arquiteto precisa dominar

| Conceito | O que significa | Decisão que influencia |
|---|---|---|
| **Handler** | Função de entrada que recebe o evento | Mantenha-o fino; regra de negócio em módulos testáveis (COD-03) |
| **Memória** | Define também a CPU disponível | Mais memória pode **reduzir** custo se encurtar o tempo |
| **Timeout** | Tempo máximo antes de abortar | Defina menor que o *visibility timeout* da fila de origem |
| **Concorrência reservada** | Teto/garantia de execuções simultâneas | Protege o banco de ser inundado |
| **Concorrência provisionada** | Instâncias pré-aquecidas | Reduz *cold start*, custa mais |
| **Layers** | Pacotes de dependências compartilhadas | Reduzem tamanho do deploy; cuidado com versionamento |
| **Variáveis de ambiente** | Configuração da função | Segredos: use Secrets Manager/Parameter Store (SIS-25), nunca no código |

### 2.2 Idempotência é obrigatória

Filas e eventos entregam **ao menos uma vez** (*at-least-once*): a mesma mensagem pode chegar duas vezes. Sua função precisa tolerar isso (ver SIS-19 e SIS-20).

```ts
// handler.ts: consome pedidos de uma fila SQS com idempotência.
import type { SQSEvent, SQSBatchResponse } from "aws-lambda";
import { DynamoDBClient, PutItemCommand } from "@aws-sdk/client-dynamodb";

const db = new DynamoDBClient({});
const TABELA = process.env.TABELA_IDEMPOTENCIA!; // nome vem do ambiente, nunca fixo

export const handler = async (evento: SQSEvent): Promise<SQSBatchResponse> => {
  const falhas: { itemIdentifier: string }[] = [];

  for (const registro of evento.Records) {
    try {
      const pedido = JSON.parse(registro.body) as { pedidoId: string };

      // Idempotência: só processa se o pedidoId ainda NÃO foi registrado.
      await db.send(new PutItemCommand({
        TableName: TABELA,
        Item: { pk: { S: `PEDIDO#${pedido.pedidoId}` }, ttl: { N: String(Math.floor(Date.now() / 1000) + 86400) } },
        ConditionExpression: "attribute_not_exists(pk)", // falha se já existir
      }));

      await processarPedido(pedido.pedidoId); // regra de negócio isolada
    } catch (e: any) {
      if (e.name === "ConditionalCheckFailedException") continue; // duplicata: ignora com segurança
      falhas.push({ itemIdentifier: registro.messageId });        // só este item volta à fila
    }
  }
  return { batchItemFailures: falhas }; // falha parcial: não reprocessa o lote inteiro
};
```

> Ponto de debate: gravar a chave **antes** de processar protege de duplicidade mas pode perder o processamento se a função cair no meio. Em fluxos críticos, grave a chave e o resultado de forma atômica (transação) ou use o padrão *outbox* (SIS-20).

## 3. Mensageria: SQS, SNS e EventBridge

| Serviço | Modelo | Use quando | Atenção |
|---|---|---|---|
| **SQS padrão** | Fila, ao-menos-uma-vez, sem ordem garantida | Desacoplar e absorver picos | Duplicatas e fora de ordem |
| **SQS FIFO** | Fila com ordem por grupo e deduplicação | Ordem importa (eventos de uma mesma conta) | Vazão menor; defina `MessageGroupId` |
| **SNS** | Pub/sub, fan-out | Um evento, vários interessados | Sem retenção própria: combine com SQS |
| **EventBridge** | Barramento com regras, filtros e esquemas | Integrar serviços/sistemas e SaaS por eventos | Latência e limites próprios; versione eventos |

### Conceitos de SQS que causam incidente

- **Visibility timeout:** tempo em que a mensagem fica "invisível" enquanto alguém a processa. Se o consumidor demora mais que isso, **outra instância pega a mesma mensagem**. Regra: visibility timeout ≥ timeout da função (a documentação recomenda margem maior).
- **DLQ + `maxReceiveCount`:** após N falhas, a mensagem vai para a DLQ em vez de travar a fila. Monitore a DLQ com alarme (OPS-10).
- **Mensagem envenenada (*poison message*):** sempre falha; sem DLQ, trava o consumo.

### Padrão SNS → SQS (fan-out confiável)

```mermaid
flowchart LR
    PUB[Serviço Comercial<br/>publica PedidoAprovado] --> SNS((Tópico SNS))
    SNS --> Q1[Fila SQS<br/>Engenharia]
    SNS --> Q2[Fila SQS<br/>PCP]
    SNS --> Q3[Fila SQS<br/>Auditoria]
    Q1 --> L1[Lambda Engenharia]
    Q2 --> L2[Lambda PCP]
    Q3 --> L3[Lambda Auditoria]
    Q1 -. falhas .-> D1[(DLQ)]
```

Cada consumidor tem **sua fila**, então um consumidor lento ou quebrado **não afeta os outros** e cada um tem retry e DLQ próprios.

### Quando usar EventBridge em vez de SNS

- Quer **roteamento por conteúdo** (regras que filtram campos do evento).
- Quer integrar com **SaaS** ou outras contas AWS.
- Quer um **registro de esquemas** para contratos de evento (ver SIS-17).

## 4. AWS Step Functions (orquestração)

Quando um fluxo tem **vários passos, decisões e compensações**, em vez de encadear Lambdas chamando Lambdas (frágil e caro), use uma **máquina de estados**: a lógica do fluxo fica **declarada** e visível.

| | Standard | Express |
|---|---|---|
| Duração | Longa (até um limite alto) | Curta |
| Semântica | Exatamente uma vez por passo (orquestração) | Ao menos uma vez |
| Histórico | Auditável por execução | Via logs |
| Uso típico | Processos de negócio, aprovações, sagas | Alto volume, processamento de eventos |

### Exemplo: saga de "reservar estoque → cobrar → expedir", com compensação

```json
{
  "Comment": "Saga de pedido: se a cobrança falhar, libera o estoque reservado.",
  "StartAt": "ReservarEstoque",
  "States": {
    "ReservarEstoque": {
      "Type": "Task",
      "Comment": "Chama a Lambda que reserva o estoque. ARN vem do template (variável).",
      "Resource": "${ReservarEstoqueArn}",
      "Retry": [{ "ErrorEquals": ["States.TaskFailed"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2.0 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "PedidoRejeitado" }],
      "Next": "CobrarCliente"
    },
    "CobrarCliente": {
      "Type": "Task",
      "Resource": "${CobrarClienteArn}",
      "Retry": [{ "ErrorEquals": ["ErroTemporario"], "MaxAttempts": 3, "BackoffRate": 2.0 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "LiberarEstoque" }],
      "Next": "Expedir"
    },
    "LiberarEstoque": {
      "Type": "Task",
      "Comment": "Compensação: desfaz a reserva feita no primeiro passo.",
      "Resource": "${LiberarEstoqueArn}",
      "Next": "PedidoRejeitado"
    },
    "Expedir": { "Type": "Task", "Resource": "${ExpedirArn}", "End": true },
    "PedidoRejeitado": { "Type": "Fail", "Error": "PedidoRejeitado", "Cause": "Falha na reserva ou cobrança" }
  }
}
```

Benefícios: **retry e catch declarativos**, visualização do fluxo, auditoria de cada execução, e a **saga orquestrada** (SIS-20) fica explícita em vez de espalhada em código.

## 5. DynamoDB (persistência para serverless)

### 5.1 Modelagem começa pelos padrões de acesso

Diferente do relacional (SIS-06), aqui você **lista as consultas primeiro** e desenha a tabela para atendê-las. Não há JOIN.

| Conceito | Significado |
|---|---|
| **Partition key (PK)** | Define a partição; deve distribuir bem a carga |
| **Sort key (SK)** | Ordena itens dentro da partição; permite consultas por faixa |
| **GSI** | Índice secundário global: outro "ponto de vista" da mesma tabela |
| **TTL** | Expiração automática de itens |
| **Streams** | Fluxo de mudanças para reagir a gravações (CDC nativo, ver SIS-20) |
| **Sob demanda × provisionada** | Paga por requisição × reserva capacidade (verifique o modelo vigente) |

### 5.2 Exemplo de modelagem (pedidos de uma fintech de cartões, fictício)

Padrões de acesso: (1) buscar pedido por id; (2) listar pedidos de um cliente por data; (3) listar pedidos por status.

| PK | SK | Atributos | Atende |
|---|---|---|---|
| `CLIENTE#123` | `PEDIDO#2026-12-22#A91` | valorCentavos, status | Padrão 2 (faixa de datas) |
| `PEDIDO#A91` | `META` | clienteId, status | Padrão 1 |
| GSI1: `STATUS#PENDENTE` | `2026-12-22#A91` | — | Padrão 3 |

**Single-table × multi-table:**

| | Single-table | Multi-table |
|---|---|---|
| Vantagem | Menos chamadas, consultas eficientes | Mais legível, menos acoplamento |
| Custo | Curva de aprendizado, difícil de evoluir | Mais consultas |
| Dica | Use quando os padrões de acesso são estáveis | Bom ponto de partida para times novos |

**Cuidados:** *hot partition* (chave que concentra tráfego), itens com tamanho limitado, consistência **eventual por padrão** nas leituras (leitura fortemente consistente existe, com custo), e transações com limites.

## 6. Infraestrutura como código para serverless

Um template **AWS SAM** (extensão do CloudFormation) declara função, fila, DLQ e permissões:

```yaml
# template.yaml: fila com DLQ e uma Lambda consumidora (exemplo reduzido)
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31

Resources:
  FilaDLQ:
    Type: AWS::SQS::Queue            # fila de mensagens que falharam

  FilaPedidos:
    Type: AWS::SQS::Queue
    Properties:
      VisibilityTimeout: 180         # maior que o timeout da função (30s) com folga
      RedrivePolicy:
        deadLetterTargetArn: !GetAtt FilaDLQ.Arn
        maxReceiveCount: 5           # após 5 falhas vai para a DLQ

  ProcessarPedido:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: nodejs20.x            # confirme o runtime suportado na documentação vigente
      Handler: handler.handler
      Timeout: 30
      MemorySize: 256
      Environment:
        Variables:
          TABELA_IDEMPOTENCIA: !Ref TabelaIdempotencia
      Policies:                       # menor privilégio: só o necessário
        - DynamoDBCrudPolicy: { TableName: !Ref TabelaIdempotencia }
      Events:
        Fila:
          Type: SQS
          Properties:
            Queue: !GetAtt FilaPedidos.Arn
            BatchSize: 10
            FunctionResponseTypes: [ReportBatchItemFailures]

  TabelaIdempotencia:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions: [{ AttributeName: pk, AttributeType: S }]
      KeySchema: [{ AttributeName: pk, KeyType: HASH }]
      TimeToLiveSpecification: { AttributeName: ttl, Enabled: true }
```

Alternativas: **AWS CDK** (infra em TypeScript), **Terraform** (multi-provedor, ver OPS-08) e **Serverless Framework**. Escolha pela familiaridade do time e pela necessidade de multi-nuvem (ver OPS-02).

## 7. Observabilidade em serverless

- **Logs estruturados** com `requestId` e `correlationId` propagados entre fila, função e fluxo (OPS-10).
- **Traces:** AWS X-Ray ou OpenTelemetry (OPS-11, OPS-12) para seguir um pedido entre Lambda, SQS e Step Functions.
- **Métricas que importam:** erros, *throttles*, duração (p95/p99), idade da mensagem mais antiga na fila, tamanho da DLQ, *iterator age* de streams.
- **Alarme na DLQ:** se ela não está vazia, algo está errado.

## 8. Quando serverless NÃO serve

| Situação | Por quê |
|---|---|
| Carga alta e constante | Contêiner/VM reservada costuma ser mais barata |
| Processos longos (horas) | Há limite de tempo de execução |
| Latência ultrabaixa e previsível | *Cold start* e variações |
| Dependências nativas pesadas ou GPU | Limites de pacote e ambiente |
| Conexões persistentes (WebSocket próprio pesado) | Modelo efêmero não combina |
| Banco relacional com muitas conexões | Funções abrem muitas conexões; exige *proxy* de conexões |
| Equipe sem prática em sistemas orientados a eventos | Depuração distribuída é mais difícil (SIS-19) |
| Requisito de rodar **on-premises** ou no chão de fábrica sem internet | Serverless da AWS depende da nuvem (OPS-15) |

### Lock-in (como avaliar)

O código da função costuma ser portável; o que prende é o **entorno** (eventos, IAM, Step Functions, DynamoDB). Mitigue: regra de negócio isolada do handler (COD-03), contratos de evento versionados (SIS-17) e **ADR registrando o lock-in aceito** (SIS-03). O custo de sair deve ser comparado ao custo de **não** usar.

## Erros comuns

- Encadear Lambda chamando Lambda de forma síncrona, em vez de fila/Step Functions.
- Esquecer idempotência e processar o mesmo pedido duas vezes.
- Visibility timeout menor que o timeout da função.
- Sem DLQ nem alarme: mensagens envenenadas travam ou somem.
- Modelar DynamoDB como se fosse relacional.
- Funções abrindo conexão a cada invocação em um banco relacional.
- Segredos em variáveis de ambiente em texto puro, sem gerenciador (SIS-25).
- Escolher serverless por moda, sem comparar custo e operação.

## Exercícios

1. Desenhe (Mermaid) o fluxo "pedido aprovado → engenharia e PCP consomem em paralelo" com SNS → SQS e DLQ.
2. Calcule, com a calculadora oficial, o custo mensal de uma função com X invocações, Y ms e Z MB, e compare com uma instância pequena.
3. Escreva a máquina de estados de um fluxo de **liberação de prescrição** (medtech) com retry e compensação.
4. Modele uma tabela DynamoDB para três padrões de acesso do seu domínio e diga qual é a PK/SK de cada um.
5. Liste três critérios do seu cenário que **desqualificam** serverless e registre em um ADR.

## Para memorizar

- Serverless = você entrega a função; a nuvem escala e cobra por uso.
- Entrega **ao-menos-uma-vez** exige **idempotência**.
- Sempre **DLQ + alarme**; visibility timeout > timeout da função.
- Step Functions torna saga e retry **visíveis e declarativos**.
- DynamoDB: **padrões de acesso primeiro**, chave que distribui carga.
- Serverless não é o melhor para carga constante, processo longo ou on-premises.

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, serverless pode servir bem a **tarefas de borda e picos**: gerar miniaturas e converter arquivos CAD ao serem enviados ao object storage (SIS-08), notificar a logística quando uma ordem fecha, ou processar webhooks de transportadoras. O **núcleo transacional** (validação comercial×engenharia, PCP) tende a ficar melhor no monolito modular com banco relacional (SIS-28), por consistência e simplicidade operacional. Um barramento (SNS/SQS ou EventBridge) pode ligar o comercial existente ao novo sistema, com DLQ monitorada. Pontos a validar: a fábrica pode depender da nuvem? (OPS-15), volume real de eventos e arquivos, e se o time tem prática para operar sistemas orientados a eventos.

Próximo: SIS-22 · Escalabilidade de dados e bancos especializados
