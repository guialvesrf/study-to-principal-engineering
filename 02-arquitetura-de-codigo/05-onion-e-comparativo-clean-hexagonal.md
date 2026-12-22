# COD-05 · Onion Architecture e comparativo Clean × Hexagonal × Onion

> **Resumo:** Onion, Hexagonal e Clean nasceram em épocas e vocabulários diferentes, mas defendem a **mesma regra**: o domínio fica no centro e **as dependências apontam para dentro**. Este estudo apresenta a Onion, compara as três lado a lado (pastas, nomes e custo) e dá um critério prático para escolher e debater.

**Tempo estimado:** 1h30 · **Pré-requisito:** COD-03 (Hexagonal) e COD-04 (Clean). Ajuda ter lido COD-02.

## Glossário

| Termo | Em português claro |
|---|---|
| **Onion Architecture** | Camadas concêntricas (cebola) com o modelo de domínio no centro (Jeffrey Palermo, 2008) |
| **Domain Model** | Entidades e objetos de valor, o núcleo da cebola |
| **Domain Services** | Regras que envolvem mais de uma entidade |
| **Application Services** | Orquestração dos casos de uso |
| **Infraestrutura** | Banco, UI, serviços externos: camada mais externa |
| **Regra de dependência** | Camada externa depende da interna, **nunca o contrário** |
| **Inversão de dependência** | O núcleo define a interface; a borda a implementa |

## 1. A Onion Architecture

**Analogia da cebola:** o centro é o mais valioso (regras de negócio). As camadas em volta protegem e adaptam. Descascar de fora para dentro não danifica o miolo: você pode trocar a casca (banco, tela) sem tocar no centro.

```mermaid
flowchart TB
    subgraph Infra["Infraestrutura / UI / Testes"]
        subgraph App["Application Services"]
            subgraph DS["Domain Services"]
                DM["Domain Model: entidades e objetos de valor"]
            end
        end
    end
```

### As camadas, de dentro para fora

| Camada | Conteúdo | Pode depender de |
|---|---|---|
| **1. Domain Model** | Entidades, objetos de valor | Nada |
| **2. Domain Services** | Interfaces de repositório e regras entre entidades | Camada 1 |
| **3. Application Services** | Casos de uso, orquestração | Camadas 1 e 2 |
| **4. Infra / UI / Testes** | Banco, API, filas, telas | Todas as internas |

**Detalhe característico:** na Onion clássica, as **interfaces de repositório** ficam na camada de Domain Services (dentro), e a implementação fica na infraestrutura (fora).

## 2. Origens e foco de cada uma

| | Hexagonal | Onion | Clean |
|---|---|---|---|
| **Autor / ano** | Alistair Cockburn, 2005 | Jeffrey Palermo, 2008 | Robert C. Martin, 2012 |
| **Foco** | **Fronteiras** (portas e adaptadores) | **Camadas** em torno do modelo de domínio | **Camadas** com regra de dependência explícita |
| **Metáfora** | Hexágono com tomadas | Cebola | Círculos concêntricos |
| **Ênfase** | Isolar do mundo externo e testar sem infra | Domínio no centro, sem dependência de dados | Casos de uso como centro da aplicação |
| **Relação com DDD** | Compatível | **Muito próxima** (Domain Model, Domain Services) | Compatível (Entities) |

## 3. Comparativo detalhado

| Critério | Hexagonal | Onion | Clean |
|---|---|---|---|
| **Camadas nomeadas?** | Não (dentro × fora) | Sim (4) | Sim (4) |
| **Nome do núcleo** | Aplicação / hexágono | Domain Model | Entities |
| **Onde ficam os casos de uso** | Dentro do hexágono, atrás da porta primária | Application Services | Use Cases (camada própria) |
| **Interface de repositório** | Porta de saída (no núcleo) | Domain Services (dentro) | Interface na camada de use cases |
| **Entrada (UI/HTTP)** | Adaptador primário | Infraestrutura | Interface Adapters |
| **Regra de dependência** | Núcleo não conhece adaptadores | Externa → interna | Externa → interna |
| **Prescrição** | Baixa (você organiza) | Média | Alta (nomeia as camadas) |
| **Vocabulário** | Port, Adapter | Domain Model, Domain Service | Entity, Use Case, Interactor |
| **Boa para** | Muitas integrações e fakes | Domínio rico (DDD) | Times grandes que precisam de convenção |

> **Conclusão honesta:** em código, **a diferença é pequena**. Quase tudo que muda é **nome e ênfase**. O ganho vem de seguir a **regra de dependência**, não de escolher a "marca".

## 4. Mapeamento de pastas lado a lado

Mesmo caso: **fintech** (transferência).

| Papel | Hexagonal | Onion | Clean |
|---|---|---|---|
| Regra central | `core/dominio/` | `domain-model/` | `entities/` |
| Regra entre entidades | `core/dominio/` | `domain-services/` | `entities/` ou `usecases/` |
| Contrato de persistência | `core/portas/saida/` | `domain-services/repositorios/` | `usecases/gateways/` |
| Ação do sistema | `core/aplicacao/` (atrás da porta de entrada) | `application-services/` | `usecases/` |
| Entrada HTTP | `adaptadores/entrada/http/` | `infra/api/` | `adapters/controllers/` |
| Banco | `adaptadores/saida/postgres/` | `infra/dados/` | `adapters/repositories/` |
| Montagem | `main.ts` | `main.ts` | `main.ts` |

## 5. O mesmo caso nas três organizações

Entidade comum às três (domínio puro, sem imports externos):

```ts
// Núcleo: igual nas três organizações.
export class Conta {
  constructor(readonly id: string, private saldoCentavos: number) {}

  debitar(centavos: number): void {
    if (centavos <= 0) throw new Error("Valor inválido");
    if (centavos > this.saldoCentavos) throw new Error("Saldo insuficiente");
    this.saldoCentavos -= centavos;
  }

  creditar(centavos: number): void {
    if (centavos <= 0) throw new Error("Valor inválido");
    this.saldoCentavos += centavos;
  }

  get saldo(): number { return this.saldoCentavos; }
}
```

### Versão Hexagonal

```ts
// core/portas/saida/repositorio-de-contas.ts  (porta de saída)
export interface RepositorioDeContas {
  buscar(id: string): Promise<Conta | null>;
  salvar(conta: Conta): Promise<void>;
}

// core/portas/entrada/transferir.ts  (porta de entrada)
export interface Transferir {
  executar(origem: string, destino: string, centavos: number): Promise<void>;
}

// core/aplicacao/transferir-service.ts  (implementa a porta de entrada)
export class TransferirService implements Transferir {
  constructor(private readonly contas: RepositorioDeContas) {}
  async executar(origem: string, destino: string, centavos: number) {
    const a = await this.contas.buscar(origem);
    const b = await this.contas.buscar(destino);
    if (!a || !b) throw new Error("Conta não encontrada");
    a.debitar(centavos); b.creditar(centavos);
    await this.contas.salvar(a); await this.contas.salvar(b);
  }
}
```

### Versão Onion

```ts
// domain-services/repositorio-de-contas.ts  (interface na camada de Domain Services)
export interface RepositorioDeContas {
  buscar(id: string): Promise<Conta | null>;
  salvar(conta: Conta): Promise<void>;
}

// domain-services/politica-de-limite.ts  (regra entre entidades/valores)
export class PoliticaDeLimite {
  permite(centavos: number, limiteCentavos: number): boolean {
    return centavos <= limiteCentavos;
  }
}

// application-services/transferir-dinheiro.ts
export class TransferirDinheiro {
  constructor(
    private readonly contas: RepositorioDeContas,
    private readonly limite: PoliticaDeLimite,
  ) {}
  async executar(origem: string, destino: string, centavos: number) {
    if (!this.limite.permite(centavos, 500_000)) throw new Error("Acima do limite");
    // ...mesma orquestração das outras versões
  }
}
```

### Versão Clean

```ts
// usecases/gateways/contas-gateway.ts  (interface definida no círculo de use cases)
export interface ContasGateway {
  buscar(id: string): Promise<Conta | null>;
  salvar(conta: Conta): Promise<void>;
}

// usecases/transferir-dinheiro.ts  (Interactor com DTOs de entrada e saída)
export type TransferirEntrada = { origem: string; destino: string; centavos: number };
export type TransferirSaida = { ok: true };

export class TransferirDinheiro {
  constructor(private readonly contas: ContasGateway) {}
  async executar(e: TransferirEntrada): Promise<TransferirSaida> {
    const a = await this.contas.buscar(e.origem);
    const b = await this.contas.buscar(e.destino);
    if (!a || !b) throw new Error("Conta não encontrada");
    a.debitar(e.centavos); b.creditar(e.centavos);
    await this.contas.salvar(a); await this.contas.salvar(b);
    return { ok: true };
  }
}
```

**Observação:** os três têm o mesmo núcleo (`Conta`), a mesma interface de repositório e a mesma orquestração. Muda a **pasta**, o **nome** e se há **DTOs formais**.

## 6. Mesmo conceito em uma medtech (prescrição)

| Peça | Hexagonal | Onion | Clean |
|---|---|---|---|
| `Prescricao` (agregado) | núcleo | Domain Model | Entities |
| Verificar interação medicamentosa | núcleo (serviço de domínio) | Domain Services | Entities / Use Case |
| `PrescricaoRepository` | porta de saída | Domain Services | gateway do use case |
| `EmitirPrescricao` | atrás da porta de entrada | Application Services | Use Case |
| Integração com laboratório | adaptador de saída | Infra | Interface Adapter |

## 7. Trade-offs e custo

| Aspecto | Observação |
|---|---|
| **Custo comum às três** | Mais arquivos e indireção; exige disciplina na regra de dependência |
| **Hexagonal** | Mais flexível; **menos guiada**, time pode organizar de formas diferentes |
| **Onion** | Alinha bem com DDD; o nome "Domain Services" confunde com o serviço de domínio do DDD tático (COD-02) |
| **Clean** | Muito clara e ensinável; risco de **cerimônia** (DTOs e camadas demais para CRUD) |
| **Qualquer uma** | Em CRUD simples é over-engineering (COD-07) |

## 8. Decisão prática e como debater

| Situação | Escolha prática |
|---|---|
| Muitas integrações externas, precisa de fakes | **Hexagonal** (pensamento de portas e adaptadores) |
| Domínio rico, time conhece DDD | **Onion** ou Hexagonal com DDD (COD-06) |
| Time grande, precisa de convenção e onboarding rápido | **Clean** |
| Time pequeno, regra simples | Camadas simples; **nada disso** |

**Frase para o debate:** "As três impõem a mesma regra: dependência para dentro. Vamos adotar a nomenclatura que o time já entende, **documentar em ADR** (SIS-03) e **verificar por fitness function** (SIS-14), não por opinião."

**Perguntas que desarmam a discussão:**
1. Qual problema concreto (teste, troca de provedor, fronteira) a estrutura resolve aqui?
2. Como vamos **verificar** que a regra de dependência está sendo seguida?
3. Qual o custo para um dev novo entender isso?

## 9. Erros comuns

| Erro | Efeito |
|---|---|
| Escolher por "marca" e não por problema | Cerimônia sem benefício |
| Copiar a estrutura sem respeitar a regra de dependência | Pastas bonitas, acoplamento igual |
| Misturar três nomenclaturas no mesmo projeto | Confusão no time |
| Entidade do ORM no domínio | Seta apontando para fora |
| "Domain Services" virando depósito de lógica | Modelo anêmico (COD-02) |
| Não verificar a regra automaticamente | Erosão |

## Exercícios

1. Converta a estrutura Clean da seção 5 para Onion, listando cada pasta e o que muda de nome.
2. Converta a versão Hexagonal para Clean, adicionando DTOs de entrada e saída.
3. Para a prescrição (seção 6), desenhe as três organizações em um quadro e aponte o que é **igual** nas três.
4. Escreva uma regra de dependency-cruiser que valide a regra de dependência da Onion (SIS-14).
5. Você precisa convencer um time cético: escreva um argumento de 5 linhas **contra** adotar qualquer uma delas num painel administrativo, e outro **a favor** no módulo de transferências.

## Para memorizar

- Hexagonal = **fronteiras**; Onion = **camadas em volta do domínio**; Clean = **camadas com casos de uso**.
- As três = **dependências para dentro**; o resto é nome e ênfase.
- Interface de repositório fica **dentro**; implementação **fora**.
- Escolha pelo **problema e pelo time**, documente em ADR, verifique por código.
- Em CRUD simples, nenhuma delas compensa.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar: o novo sistema é um monolito modular (SIS-28) com módulos Engenharia, Validação, PCP e Logística.

- **Dentro de cada módulo**, adote **uma** nomenclatura (sugestão: Hexagonal para o vocabulário de portas, porque há muita integração: comercial, transportadora, CAD).
- **Domínio puro** em Validação (comercial × engenharia) e PCP, onde as regras são ricas.
- **Logística** tende a ser mais de adaptadores (transportadora, etiqueta, nota): pouca regra, muita integração.
- **Cadastro de clientes** pode ser CRUD simples, sem camadas extras.
- A regra de dependência entra como **fitness function** no CI (SIS-14).

Próximo: COD-06 · DDD + Hexagonal juntos e Event Storming (caso prático)
