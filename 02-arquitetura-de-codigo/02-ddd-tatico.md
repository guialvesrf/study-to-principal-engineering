# COD-02 · DDD tático (os blocos de construção do código)

> **Resumo:** o DDD tático é a **caixa de ferramentas do código do domínio**: entidade, objeto de valor, agregado, serviço de domínio, evento e repositório. O objetivo é colocar as **regras do negócio dentro de objetos ricos**, e não espalhadas em controllers e SQL.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido COD-01).

## Glossário

| Termo | Em português claro |
|---|---|
| **Entidade** | Objeto com **identidade** que muda ao longo do tempo |
| **Objeto de valor (VO)** | Definido **só pelo valor**, imutável, sem id |
| **Agregado** | Grupo de objetos tratado como unidade, com uma **raiz** que protege as regras |
| **Serviço de domínio** | Regra que não cabe em uma entidade só |
| **Evento de domínio** | "Algo importante aconteceu" (no passado) |
| **Repositório** | Interface que age como "coleção" de agregados |
| **Invariante** | Regra que **sempre** deve ser verdadeira (ex.: saldo ≥ 0) |
| **Modelo anêmico** | Anti-padrão: classes só com dados e a regra toda fora delas |

## 1. Entidade × objeto de valor

**Teste rápido:**
- Duas notas de R$ 50 são intercambiáveis → **objeto de valor**.
- Duas contas com saldo R$ 50 **não** são a mesma → **entidade**.

| | Entidade | Objeto de valor |
|---|---|---|
| Identidade | Tem (id) | Não tem |
| Mutável | Sim (controlado) | **Não**: cria-se outro |
| Comparação | Pelo id | Pelo valor |
| Fintech | `Conta`, `Transferencia` | `Dinheiro`, `Cpf`, `ChavePix` |
| Medtech | `Paciente`, `Prescricao` | `Dosagem`, `Crm`, `PressaoArterial` |

### Objeto de valor com validação

```ts
// Objeto de valor: se existe, é válido. Nunca há "dosagem negativa" no sistema.
export class Dosagem {
  private constructor(readonly miligramas: number) {}

  static deMiligramas(mg: number): Dosagem {
    if (!(mg > 0)) throw new Error("Dosagem deve ser maior que zero");
    return new Dosagem(mg);
  }

  equals(outra: Dosagem): boolean {
    return this.miligramas === outra.miligramas; // compara pelo valor
  }
}
```

## 2. Agregado (a ideia mais importante e a mais confusa)

**Analogia:** o agregado é uma **agência bancária** e a raiz é o **gerente**. Ninguém de fora mexe direto no cofre; pede ao gerente, que garante as regras.

Regras de ouro:
1. Só a **raiz** é acessada de fora.
2. A raiz protege as **invariantes** do grupo.
3. **Um agregado por transação** (idealmente). Entre agregados, use eventos.
4. Agregados referenciam outros **só por id**, não por objeto.
5. **Pequeno é melhor.**

### Exemplo medtech: prescrição

```ts
import { Dosagem } from "./dosagem";

type ItemPrescricao = { medicamentoId: string; dosagem: Dosagem };

// Agregado: Prescricao é a RAIZ; os itens só são manipulados por ela.
export class Prescricao {
  private itens: ItemPrescricao[] = [];
  private emitida = false;

  constructor(readonly id: string, readonly pacienteId: string) {}

  // Invariante: não pode haver o mesmo medicamento duas vezes
  adicionarItem(medicamentoId: string, dosagem: Dosagem): void {
    if (this.emitida) throw new Error("Prescrição já emitida não pode ser alterada");
    if (this.itens.some(i => i.medicamentoId === medicamentoId)) {
      throw new Error("Medicamento já está na prescrição");
    }
    this.itens.push({ medicamentoId, dosagem });
  }

  // Invariante: não emite prescrição vazia
  emitir(): void {
    if (this.itens.length === 0) throw new Error("Prescrição sem itens");
    this.emitida = true;
  }
}
```

Note: **as regras estão dentro da classe**. Quem usar `Prescricao` não consegue violá-las.

## 3. Modelo anêmico × modelo rico

```ts
// ANÊMICO (anti-padrão): classe só com dados; a regra fica espalhada.
class ContaAnemica { id = ""; saldo = 0; }
// ...em algum service: if (conta.saldo < valor) throw ...  (e em outros 5 lugares)

// RICO (DDD): a regra mora na entidade; impossível esquecê-la.
class Conta {
  constructor(readonly id: string, private saldoCentavos: number) {}
  debitar(centavos: number) {
    if (centavos > this.saldoCentavos) throw new Error("Saldo insuficiente");
    this.saldoCentavos -= centavos;
  }
}
```

## 4. Serviço de domínio

Quando a regra envolve **mais de um agregado** e não pertence a nenhum.

```ts
// Serviço de domínio: regra de negócio que cruza conceitos, sem estado próprio.
export class VerificadorDeInteracao {
  constructor(private readonly tabelaInteracoes: Map<string, string[]>) {}

  conflita(medicamentoA: string, medicamentoB: string): boolean {
    return this.tabelaInteracoes.get(medicamentoA)?.includes(medicamentoB) ?? false;
  }
}
```

## 5. Evento de domínio

Comunica "aconteceu algo" para outras partes **sem acoplar**. Nome no passado.

```ts
export type TransferenciaRealizada = {
  tipo: "TransferenciaRealizada";
  transferenciaId: string;
  origemId: string;
  destinoId: string;
  valorCentavos: number;
  ocorridaEm: string; // ISO 8601
};
// Quem ouve (notificação, antifraude, extrato) reage sem a Conta conhecer ninguém.
```

## 6. Repositório

Interface do domínio que esconde **como** os agregados são guardados.

```ts
export interface PrescricaoRepository {
  buscarPorId(id: string): Promise<Prescricao | null>;
  salvar(prescricao: Prescricao): Promise<void>;
}
// Não tem "executarSql". O domínio fala em "buscar" e "salvar".
// A implementação (Postgres etc.) fica fora do domínio.
```

**Regra:** um repositório **por agregado**, nunca por tabela.

## 7. Quando o DDD tático *não* compensa

- CRUD puro, sem regra.
- Subdomínio genérico/apoio.
- Time sem apoio do negócio para a linguagem ubíqua.

## 8. Erros comuns

| Erro | Correção |
|---|---|
| Agregados enormes | Quebre; mantenha só o que precisa ser consistente junto |
| Entidade do ORM = entidade de domínio | Separe: o modelo de domínio não deve ser moldado pela tabela |
| Getters/setters para tudo | Exponha **comportamentos** (`emitir()`), não campos |
| Repositório com 30 métodos de consulta | Use um modelo de leitura (query) separado |

## Exercícios

1. Classifique: `Cpf`, `Paciente`, `Consulta`, `Dosagem`, `Transferencia`, `ValorDaTarifa`.
2. Escreva a classe `Consulta` (medtech) com a invariante "não pode ser cancelada após iniciada".
3. Identifique o modelo anêmico: um `TransferenciaService` com `if (conta.saldo < valor)`. Para onde a regra deveria ir?
4. Por que um agregado deve referenciar outro só por id?

## Para memorizar

- Entidade tem id. VO é valor e imutável.
- Agregado = grupo com raiz que protege invariantes.
- Regra dentro do objeto, não em services anêmicos.
- Eventos ligam agregados sem acoplar.

Próximo: COD-03 · Arquitetura hexagonal
