# COD-03 · Arquitetura Hexagonal (Ports & Adapters)

> **Resumo:** o **núcleo** da aplicação não sabe com quem conversa. Ele define **portas** (contratos) e o mundo externo se liga por **adaptadores**. Trocar banco, API ou tela vira **trocar um adaptador**, sem tocar na regra de negócio.

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum. **Origem:** Alistair Cockburn (2005).

## Glossário

| Termo | Em português claro |
|---|---|
| **Núcleo (hexágono)** | A lógica de negócio |
| **Porta (port)** | Interface que descreve **uma conversa com propósito** |
| **Adaptador (adapter)** | Implementação que liga a porta a uma tecnologia real |
| **Lado primário (driving)** | Quem **comanda** o sistema: API, tela, teste |
| **Lado secundário (driven)** | Quem o sistema **comanda**: banco, fila, e-mail |
| **Fake / mock** | Adaptador de mentira usado em testes |

## 1. O problema

1. **Regra de negócio vaza para a tela** → difícil de testar e de chamar por outro canal.
2. **Aplicação amarrada ao banco** → se o banco muda ou cai, ninguém trabalha.

**Causa comum:** a lógica está **misturada** com a conversa com o mundo externo.

**Analogia da tomada:** o aparelho (núcleo) não sabe se a energia vem de usina, gerador ou bateria. Ele exige uma **tomada** (porta). Qualquer fonte com o plugue certo (adaptador) funciona.

## 2. Ideia central: dentro × fora

```
        LADO PRIMÁRIO (comanda)                    LADO SECUNDÁRIO (é comandado)
   ┌─────────────┐                                         ┌────────────────┐
   │ API HTTP    │──┐                                  ┌──▶│ Postgres       │
   │ Tela (GUI)  │──┼──▶ [Porta de entrada]            │   └────────────────┘
   │ Teste       │──┘        │                          │   ┌────────────────┐
   └─────────────┘           ▼                          ├──▶│ Provedor Pix   │
                      ┌─────────────┐                   │   └────────────────┘
                      │   NÚCLEO    │──▶ [Porta de saída]   ┌────────────────┐
                      │ (regras)    │                   └──▶│ Fake (memória) │
                      └─────────────┘                       └────────────────┘
```

**Regra:** o núcleo **depende só das portas** (interfaces que ele mesmo define). Os adaptadores dependem do núcleo, nunca o contrário.

**Porta se define pelo *para quê*, não pela tecnologia:**
- Bom: `RepositorioDeContas`, `GatewayDePagamento`.
- Ruim: `PostgresPort`, `HttpPort`.

## 3. Exemplo em TypeScript (fintech)

### Porta de saída (secundária)

```ts
// Núcleo define O QUE precisa. Não sabe COMO.
export interface GatewayDePagamento {
  enviarPix(destinoChave: string, valorCentavos: number): Promise<{ protocolo: string }>;
}
```

### Porta de entrada (primária) + núcleo

```ts
// Porta de entrada: o que o sistema OFERECE.
export interface RealizarPix {
  executar(entrada: { contaId: string; chave: string; centavos: number }): Promise<string>;
}

// Núcleo: implementa a porta de entrada, usa portas de saída injetadas.
export class RealizarPixService implements RealizarPix {
  constructor(
    private readonly contas: RepositorioDeContas,
    private readonly gateway: GatewayDePagamento,
  ) {}

  async executar(e: { contaId: string; chave: string; centavos: number }) {
    const conta = await this.contas.buscarPorId(e.contaId);
    if (!conta) throw new Error("Conta não encontrada");

    conta.debitar(e.centavos);                 // regra de negócio
    const { protocolo } = await this.gateway.enviarPix(e.chave, e.centavos);
    await this.contas.salvar(conta);
    return protocolo;
  }
}
```

### Adaptadores

```ts
// Adaptador secundário real (esboço)
export class GatewayPixBanco implements GatewayDePagamento {
  async enviarPix(chave: string, valorCentavos: number) {
    // aqui: HTTP para o provedor, traduz erros, aplica timeout etc.
    return { protocolo: "E123..." };
  }
}

// Adaptador secundário FAKE para testes: rápido, determinístico, sem rede.
export class GatewayPixFake implements GatewayDePagamento {
  async enviarPix() { return { protocolo: "FAKE-001" }; }
}

// Adaptador primário: traduz HTTP -> chamada da porta de entrada.
export function pixController(caso: RealizarPix) {
  return async (req: { body: { contaId: string; chave: string; centavos: number } }) => {
    const protocolo = await caso.executar(req.body);
    return { status: 201, body: { protocolo } };
  };
}
```

### O teste que prova a arquitetura

```ts
// Sem rede, sem banco, sem HTTP: só regra de negócio.
const servico = new RealizarPixService(new ContasEmMemoria(), new GatewayPixFake());
const protocolo = await servico.executar({ contaId: "A", chave: "chave-teste", centavos: 1000 });
console.assert(protocolo === "FAKE-001");
```

## 4. Quando usar

| Sinal | Hexagonal ajuda? |
|---|---|
| Várias integrações (provedores, convênios, laboratórios) | **Sim** |
| Precisa testar regra sem infraestrutura | **Sim** |
| Pode trocar banco/provedor | **Sim** |
| Vários canais de entrada (API, fila, CLI) | **Sim** |
| CRUD simples com um banco só | Não precisa |

## 5. Erros comuns

| Erro | Efeito |
|---|---|
| Porta com cara de tecnologia (`SqlPort`) | O núcleo continua acoplado |
| Regra de negócio dentro do adaptador | Perde a testabilidade |
| Núcleo importando biblioteca de HTTP/ORM | Vazamento: a seta de dependência inverteu |
| Uma interface para tudo "por precaução" | Over-engineering |

## Exercícios

1. Para uma medtech, defina uma **porta de saída** para "buscar resultado de exame no laboratório" e dois adaptadores (real e fake).
2. Onde fica o `if (saldo < valor)`: no controller, no adaptador ou no núcleo? Por quê?
3. Adicione um canal novo (fila de mensagens) acionando o mesmo caso de uso. Quantos arquivos do núcleo mudam? (Esperado: zero.)
4. Liste dois sinais de que o hexágono está "furado".

## Para memorizar

- Núcleo no centro, portas como contratos, adaptadores como plugues.
- Primário comanda, secundário é comandado.
- Prova: testar sem infra e trocar adaptador sem tocar no núcleo.

Próximo: COD-04 · Clean Architecture
