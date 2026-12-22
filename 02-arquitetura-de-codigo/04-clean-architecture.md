# COD-04 · Clean Architecture

> **Resumo:** o sistema é organizado em **círculos**. No centro, as regras do negócio; em volta, os casos de uso; na borda, banco, tela e frameworks. **Regra de ouro:** as dependências só apontam **para dentro**. Quem está dentro nunca conhece quem está fora.

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum. **Origem:** Robert C. Martin (Uncle Bob), 2012.

## Glossário

| Termo | Em português claro |
|---|---|
| **Entities** | Regras de negócio centrais da empresa |
| **Use Cases (Interactors)** | **Uma ação** que o sistema oferece, orquestrando as entidades |
| **Interface Adapters** | Controllers, presenters e gateways: traduzem entre o mundo externo e o interno |
| **Frameworks & Drivers** | Express, Postgres, React, fila: os detalhes |
| **Regra de dependência** | Código de dentro **não importa** código de fora |
| **DTO** | Objeto simples para atravessar a fronteira entre camadas |
| **Inversão de dependência** | O núcleo define a interface; o detalhe implementa |

## 1. Os círculos

```
┌──────────────────────────────────────────────┐
│ Frameworks & Drivers  (Express, Postgres, UI)│
│  ┌────────────────────────────────────────┐  │
│  │ Interface Adapters (controllers, repos)│  │
│  │  ┌──────────────────────────────────┐  │  │
│  │  │ Use Cases (casos de uso)         │  │  │
│  │  │  ┌────────────────────────────┐  │  │  │
│  │  │  │ Entities (regras centrais) │  │  │  │
│  │  │  └────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────┘  │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
        Dependências apontam para DENTRO →
```

**Analogia da cebola (ou do hospital):** o centro cirúrgico (regras) não depende da lanchonete (framework). A lanchonete pode fechar e a cirurgia continua. O contrário não vale.

## 2. Inversão de dependência (o truque que faz funcionar)

Problema: o caso de uso (dentro) precisa **salvar no banco** (fora). Se ele importar o Postgres, a seta aponta para fora, e isso é proibido.

Solução: o caso de uso define uma **interface**; o banco a implementa.

```
Caso de uso ──usa──▶ «interface Repositorio»  ◀──implementa── PostgresRepositorio
   (dentro)              (dentro)                              (fora)
```

## 3. Exemplo em TypeScript (fintech: abrir conta)

### Estrutura

```
src/
├── entities/            # círculo 1
│   └── conta.ts
├── usecases/            # círculo 2
│   ├── abrir-conta.ts
│   └── contas-gateway.ts   # interface (definida DENTRO)
├── adapters/            # círculo 3
│   ├── abrir-conta-controller.ts
│   └── contas-postgres.ts
└── main.ts              # círculo 4: monta tudo (composition root)
```

### Entidade (regra central)

```ts
// entities/conta.ts: nenhuma importação externa.
export class Conta {
  constructor(readonly id: string, readonly titular: string, private saldoCentavos = 0) {
    if (titular.trim().length < 3) throw new Error("Titular inválido");
  }
  get saldo() { return this.saldoCentavos; }
}
```

### Caso de uso + interface de saída

```ts
// usecases/contas-gateway.ts: interface definida na camada interna.
import { Conta } from "../entities/conta";
export interface ContasGateway {
  salvar(conta: Conta): Promise<void>;
  existeTitular(titular: string): Promise<boolean>;
}

// usecases/abrir-conta.ts
import { Conta } from "../entities/conta";
import { ContasGateway } from "./contas-gateway";

// DTOs: dados simples que atravessam a fronteira
export type AbrirContaEntrada = { titular: string };
export type AbrirContaSaida = { contaId: string };

export class AbrirConta {
  constructor(private readonly contas: ContasGateway, private readonly gerarId: () => string) {}

  async executar(entrada: AbrirContaEntrada): Promise<AbrirContaSaida> {
    if (await this.contas.existeTitular(entrada.titular)) {
      throw new Error("Titular já possui conta");        // regra da aplicação
    }
    const conta = new Conta(this.gerarId(), entrada.titular); // regra da entidade
    await this.contas.salvar(conta);
    return { contaId: conta.id };
  }
}
```

### Adaptadores (camada externa)

```ts
// adapters/abrir-conta-controller.ts: traduz HTTP -> DTO -> caso de uso -> HTTP
export function abrirContaController(caso: AbrirConta) {
  return async (req: { body: { titular: string } }) => {
    try {
      const saida = await caso.executar({ titular: req.body.titular });
      return { status: 201, body: saida };
    } catch (e) {
      return { status: 422, body: { erro: (e as Error).message } };
    }
  };
}

// adapters/contas-postgres.ts (esboço): implementa a interface do caso de uso
export class ContasPostgres implements ContasGateway {
  constructor(private readonly pool: { query(sql: string, p: unknown[]): Promise<any> }) {}
  async salvar(c: Conta) {
    // consulta PARAMETRIZADA: nunca concatene valores no SQL
    await this.pool.query("INSERT INTO contas (id, titular) VALUES ($1, $2)", [c.id, c.titular]);
  }
  async existeTitular(t: string) {
    const r = await this.pool.query("SELECT 1 FROM contas WHERE titular = $1", [t]);
    return r.rows.length > 0;
  }
}
```

### Composition root (único lugar que conhece todo mundo)

```ts
// main.ts: monta as peças. Trocar o banco = mudar só esta linha.
const caso = new AbrirConta(new ContasPostgres(pool), () => crypto.randomUUID());
app.post("/contas", abrirContaController(caso));
```

## 4. Clean × Hexagonal × DDD (em uma linha)

- **Clean** e **Hexagonal** impõem a mesma regra: dependências para dentro.
- Clean é mais **prescritiva** (nomeia as camadas); Hexagonal fala de **portas e adaptadores**.
- **DDD** diz *o que* vai nas entidades e nos casos de uso.

## 5. Quando usar

| Sim | Não precisa |
|---|---|
| Regras que mudam e precisam de teste sem infra | CRUD simples |
| Sistema de vida longa | Protótipo descartável |
| Vários times/conveções a padronizar | Script interno |

## 6. Erros comuns

| Erro | Efeito |
|---|---|
| Entidade importando ORM/decorators de framework | Seta apontou para fora |
| Use case retornando objeto do ORM ou `Response` HTTP | Vazamento de detalhe |
| Camadas demais para pouco código | Cerimônia sem retorno |
| Regra de negócio no controller | Impossível testar sem HTTP |

## Exercícios

1. Para uma medtech, escreva o caso de uso `AgendarConsulta` e a interface `AgendaGateway` na camada certa.
2. Em qual círculo fica: `express.Router`, `Conta`, `AbrirConta`, `ContasPostgres`, `ContasGateway`?
3. O que acontece se `Conta` importar `typeorm`? Como corrigir?
4. Troque Postgres por um adaptador em memória no `main.ts` e rode o caso de uso.

## Para memorizar

- Círculos: entidades → casos de uso → adaptadores → frameworks.
- Dependência sempre para dentro; interface definida no lado interno.
- O `main` monta tudo; o resto não sabe de ninguém.

Próximo: COD-05 · Onion e comparativo Clean × Hexagonal × Onion
