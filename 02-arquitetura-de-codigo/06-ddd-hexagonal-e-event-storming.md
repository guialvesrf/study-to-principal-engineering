# COD-06 · DDD + Hexagonal juntos e Event Storming (caso prático)

> **Resumo:** DDD diz **o que** modelar; Hexagonal diz **onde** e **como** isolar. Juntos, o domínio rico fica no centro, e o mundo externo entra e sai por portas. O **Event Storming** é a oficina em que o time descobre esse domínio colando post-its em uma parede. Este estudo mostra a integração em código e conduz um caso prático completo, do workshop até as portas.

**Tempo estimado:** 2h30 · **Pré-requisito:** COD-01, COD-02 e COD-03.

## Glossário

| Termo | Em português claro |
|---|---|
| **Event Storming** | Workshop colaborativo para mapear um processo a partir dos **eventos** de negócio |
| **Evento de domínio** | Algo que aconteceu, no passado (`ContaAberta`) |
| **Comando** | Intenção de fazer algo (`AbrirConta`) |
| **Política (policy)** | Regra "sempre que X acontecer, faça Y" |
| **Agregado** | Grupo com raiz que protege invariantes (COD-02) |
| **Hot spot** | Dúvida, conflito ou ponto sem resposta |
| **Bounded context** | Fronteira de significado (COD-01) |
| **Porta / adaptador** | Contrato e implementação (COD-03) |
| **Read model** | Visão de leitura que a pessoa precisa para decidir |

## 1. DDD + Hexagonal: quem mora onde

**Analogia do hospital:** o **centro cirúrgico** (domínio) tem protocolos rígidos. As **tomadas padronizadas** (portas) permitem plugar qualquer equipamento. O DDD define os protocolos; a Hexagonal define as tomadas.

| Peça do DDD | Onde fica na Hexagonal |
|---|---|
| Entidade, objeto de valor, agregado | **Núcleo** (domínio) |
| Serviço de domínio | **Núcleo** |
| Evento de domínio (o fato) | **Núcleo** |
| Repositório (interface) | **Porta de saída** (no núcleo) |
| Serviço de aplicação / caso de uso | **Núcleo**, atrás de uma **porta de entrada** |
| Publicação de eventos | **Porta de saída** (`PublicadorDeEventos`) |
| Implementação do repositório | **Adaptador de saída** (Postgres) |
| Controller HTTP, consumidor de fila | **Adaptador de entrada** |
| Anticorruption Layer | **Adaptador de saída** que traduz o modelo externo |

## 2. Estrutura de pastas por bounded context

```
src/
├── contas/                          # bounded context "Contas"
│   ├── dominio/
│   │   ├── conta.ts                 # agregado
│   │   ├── dinheiro.ts              # objeto de valor
│   │   └── eventos.ts               # ContaAberta, PixEfetuado
│   ├── aplicacao/
│   │   ├── portas/
│   │   │   ├── entrada/abrir-conta.ts          # porta de entrada
│   │   │   └── saida/
│   │   │       ├── repositorio-de-contas.ts    # porta de saída
│   │   │       └── publicador-de-eventos.ts    # porta de saída
│   │   └── casos-de-uso/abrir-conta-service.ts
│   └── infra/
│       ├── entrada/http/abrir-conta-controller.ts   # adaptador de entrada
│       └── saida/
│           ├── repositorio-de-contas-postgres.ts    # adaptador de saída
│           └── publicador-de-eventos-fila.ts        # adaptador de saída
└── risco/                           # outro bounded context
    └── ...
```

**Regras verificáveis (SIS-14):** `dominio/` não importa `aplicacao/` nem `infra/`; um contexto só usa outro pelo contrato público.

## 3. Código da integração (TypeScript)

```ts
// contas/dominio/eventos.ts: fatos do negócio, imutáveis e no passado
export type ContaAberta = {
  tipo: "ContaAberta";
  contaId: string;
  ocorridoEm: string; // ISO 8601
};

// contas/dominio/conta.ts: agregado que protege invariantes e registra eventos
export class Conta {
  private eventos: ContaAberta[] = [];

  private constructor(readonly id: string, private saldoCentavos: number) {}

  // Fábrica: nasce válido; registra o evento de domínio
  static abrir(id: string): Conta {
    const conta = new Conta(id, 0);
    conta.eventos.push({ tipo: "ContaAberta", contaId: id, ocorridoEm: new Date().toISOString() });
    return conta;
  }

  // Entrega e limpa os eventos para serem publicados pela aplicação
  coletarEventos(): ContaAberta[] {
    const e = this.eventos; this.eventos = []; return e;
  }
}

// contas/aplicacao/portas/saida/*.ts: contratos definidos pelo núcleo
export interface RepositorioDeContas { salvar(c: Conta): Promise<void>; }
export interface PublicadorDeEventos { publicar(e: ContaAberta[]): Promise<void>; }

// contas/aplicacao/casos-de-uso/abrir-conta-service.ts
export class AbrirContaService {
  constructor(
    private readonly contas: RepositorioDeContas,
    private readonly eventos: PublicadorDeEventos,
  ) {}

  async executar(id: string): Promise<void> {
    const conta = Conta.abrir(id);          // regra no domínio
    await this.contas.salvar(conta);        // porta de saída
    await this.eventos.publicar(conta.coletarEventos()); // porta de saída
    // ponto de debate: salvar e publicar precisam ser atômicos -> outbox (SIS-20)
  }
}
```

## 4. Event Storming: as três etapas

| Etapa | Objetivo | Resultado |
|---|---|---|
| **Big Picture** | Ver o negócio inteiro por eventos | Linha do tempo, hot spots, contextos candidatos |
| **Process Modeling** | Detalhar **um** processo | Comandos, atores, políticas, read models |
| **Software Design** | Traduzir para código | Agregados, bounded contexts, portas |

### Código de cores (post-its)

| Cor | Elemento | Exemplo |
|---|---|---|
| **Laranja** | Evento de domínio | `ContaAberta` |
| **Azul** | Comando | `AbrirConta` |
| **Amarelo (pequeno)** | Ator/pessoa | Cliente, Analista de Risco |
| **Lilás** | Política ("sempre que...") | Sempre que `ContaAberta`, enviar boas-vindas |
| **Amarelo-claro (grande)** | Agregado | `Conta` |
| **Rosa** | Sistema externo | Provedor de KYC, rede de liquidação |
| **Verde** | Read model | Extrato |
| **Vermelho/roxo forte** | **Hot spot** (dúvida) | "Quem aprova limite acima de R$ 5.000,00?" |

## 5. Roteiro de workshop de 3 horas

| Tempo | Atividade | Como |
|---|---|---|
| 0:00 (10 min) | Abertura | Objetivo, regras, cores, parede de 4 a 6 metros |
| 0:10 (40 min) | **Eventos** (laranja) | Cada um escreve eventos **no passado**, sem ordem |
| 0:50 (20 min) | Ordenar a linha do tempo | Agrupar duplicados, achar lacunas |
| 1:10 (10 min) | Hot spots | Marcar toda dúvida, sem resolver agora |
| 1:20 (10 min) | Pausa | |
| 1:30 (30 min) | **Comandos, atores, políticas** | Para cada evento: quem/o que o causou? |
| 2:00 (20 min) | **Sistemas externos e read models** | Integrações e telas de decisão |
| 2:20 (25 min) | **Agregados e contextos** | Agrupar eventos/comandos por consistência e linguagem |
| 2:45 (15 min) | Fechamento | Hot spots abertos, donos e próximos passos |

### Facilitação (dicas)

- Facilitador **não é** o especialista de domínio; é quem **faz perguntas**.
- Chame **negócio e tecnologia** juntos; sem negócio, o resultado é ficção.
- **Eventos no passado** ("PedidoAprovado", não "AprovarPedido").
- Pergunte: "**e o que acontece depois?**" e "**quem precisa saber disso?**".
- Discordância de **linguagem** entre pessoas = **sinal de fronteira de contexto**.
- Fotografe a parede e transcreva no mesmo dia.

## 6. Estudo de caso prático: abertura de conta + Pix (fintech)

### Passo 1: Big Picture (eventos em ordem)

`CadastroSolicitado` → `DocumentosEnviados` → `IdentidadeVerificada` (ou `IdentidadeRecusada`) → `ContaAberta` → `ChavePixRegistrada` → `PixSolicitado` → `RiscoAvaliado` → `PixAprovado` / `PixRecusado` → `SaldoDebitado` → `PixLiquidado` → `ComprovanteEmitido`

### Passo 2: Process Modeling (tabela de post-its do Pix)

| Ator | Comando (azul) | Agregado (amarelo-claro) | Evento (laranja) | Política (lilás) | Externo (rosa) |
|---|---|---|---|---|---|
| Cliente | `SolicitarPix` | `TransferenciaPix` | `PixSolicitado` | Sempre que `PixSolicitado`, avaliar risco | |
| (sistema) | `AvaliarRisco` | `AvaliacaoDeRisco` | `RiscoAvaliado` | Se risco alto, exigir confirmação extra | Serviço de antifraude |
| (sistema) | `ReservarSaldo` | `Conta` | `SaldoReservado` / `SaldoInsuficiente` | | |
| (sistema) | `LiquidarPix` | `TransferenciaPix` | `PixLiquidado` | Sempre que `PixLiquidado`, notificar cliente | Rede de liquidação |
| Analista | `RevisarOperacao` | `AvaliacaoDeRisco` | `OperacaoRevisada` | | |

**Hot spots encontrados (exemplos):** "Quem define o limite noturno?"; "O que fazer se a liquidação demorar mais de 10 s?"; "Estorno é um novo evento ou desfaz o anterior?"

### Passo 3: Software Design (da parede para o código)

```mermaid
flowchart LR
    subgraph Contas["Contexto: Contas"]
        C["Agregado Conta"]
        T["Agregado TransferenciaPix"]
    end
    subgraph Risco["Contexto: Risco"]
        R["Agregado AvaliacaoDeRisco"]
    end
    CL["Cliente"] -->|"SolicitarPix"| T
    T -->|"PixSolicitado"| R
    R -->|"RiscoAvaliado"| T
    T -->|"ReservarSaldo"| C
    T -->|"LiquidarPix via porta"| SPI["Rede de liquidação (adaptador)"]
```

### Passo 4: Saída do workshop mapeada para a arquitetura

| Do workshop | Vira... | Onde (Hexagonal) |
|---|---|---|
| Agrupamento por linguagem/consistência | **Bounded contexts** (`Contas`, `Risco`) | Pastas de topo |
| Post-it amarelo-claro | **Agregado** (`Conta`, `TransferenciaPix`) | `dominio/` |
| Comando azul | **Caso de uso** | `aplicacao/casos-de-uso/` + porta de entrada |
| Evento laranja | **Evento de domínio** | `dominio/eventos.ts` |
| Política lilás | **Handler** que reage a evento | Aplicação (consumidor) |
| Sistema externo rosa | **Porta de saída + adaptador** | `infra/saida/` |
| Read model verde | **Consulta (query)** separada | Aplicação/infra de leitura |
| Hot spot | **Pergunta aberta / ADR** | SIS-03 |

## 7. Modelo para o exemplo industrial (hipótese)

Hipótese a validar em um Event Storming real com comercial, engenharia, PCP e logística na sala.

| Evento (hipótese) | Comando | Agregado | Política | Externo |
|---|---|---|---|---|
| `PedidoAprovado` | `AprovarPedido` | `Pedido` | Sempre que aprovado, abrir validação | Sistema comercial |
| `ProjetoEnviado` | `EnviarProjeto` | `Projeto` | Sempre que enviado, validar revisão | Arquivos CAD |
| `ProjetoValidado` / `ProjetoRejeitado` | `ValidarProjeto` | `Validacao` | Se rejeitado, notificar comercial | |
| `OrdemDeProducaoCriada` | `CriarOrdem` | `OrdemDeProducao` | Sempre que criada, reservar capacidade | |
| `ProducaoConcluida` | `ConcluirProducao` | `OrdemDeProducao` | Sempre que concluída, liberar expedição | |
| `ExpedicaoRealizada` | `ExpedirPedido` | `Expedicao` | Sempre que expedida, avisar comercial | Transportadora |

**Hot spots esperados:** "Pedido muda depois da validação: refaz tudo?"; "Quem pode forçar liberação?"; "Qual versão do projeto foi produzida?"

## 8. Erros comuns

| Erro | Efeito |
|---|---|
| Event Storming só com devs | Domínio inventado |
| Eventos no imperativo ("CriarPedido") | Confunde evento com comando |
| Resolver hot spots na hora | Estoura o tempo; marque e siga |
| Agregados gigantes | Contenção e acoplamento |
| Repositório com tecnologia na interface | Núcleo acoplado ao banco |
| Publicar evento sem atomicidade com o banco | Perda ou duplicação (outbox, SIS-20) |
| Parar na parede e não virar código/ADR | Workshop vira enfeite |

## Exercícios

1. Faça um mini Event Storming (1h) sozinho ou com um colega para o fluxo "agendar e realizar teleconsulta" (medtech): eventos, comandos, atores e dois hot spots.
2. Transforme os post-its em uma estrutura de pastas por bounded context (seção 2).
3. Escreva a porta de saída `PublicadorDeEventos` e dois adaptadores: um **fake** para teste e um para fila.
4. Identifique, no caso do Pix, qual evento justificaria uma **saga** (SIS-20) e por quê.
5. Planeje um workshop de 3h para o fluxo da sua empresa: convidados, parede, agenda e entregáveis.

## Para memorizar

- DDD no **núcleo**; repositório e publicação de eventos como **portas de saída**; ACL como **adaptador**.
- Event Storming: **Big Picture → Process Modeling → Software Design**.
- Cores: eventos laranja, comandos azul, atores amarelo, políticas lilás, agregados amarelo-claro, externos rosa, hot spots vermelhos.
- Discordância de linguagem = **fronteira de contexto**.
- Saída do workshop = **contextos, agregados, portas e ADRs**.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar: o fluxo comercial → engenharia 2D/3D → PCP → logística/expedição é o primeiro candidato a Event Storming.

- **Quem convidar:** vendedor, engenheiro de projeto, planejador do PCP, responsável da expedição, financeiro (comissão) e TI.
- **Resultado esperado:** 3 a 5 bounded contexts candidatos, a lista de eventos que cruzam fronteiras (viram integração, SIS-07) e os hot spots viram ADRs.
- **Cruzamentos críticos:** `PedidoAprovado` (comercial → validação) e `ProducaoConcluida` (PCP → logística) são os eventos de integração mais importantes.
- Use o resultado para decidir **módulos** do monolito modular (SIS-28) e **onde** colocar ACL com o sistema comercial existente.

Próximo: COD-07 · Quando usar e como debater decisões
