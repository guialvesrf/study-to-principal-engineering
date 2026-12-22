# COD-08 · Qualidade de software: pirâmide de testes, TDD e BDD

> **Resumo:** qualidade não é "ter testes", é ter a **combinação certa de testes baratos e rápidos na base e poucos testes caros no topo**, ligada às características de arquitetura que importam (SIS-01, SIS-02). TDD ajuda a **projetar** o código; BDD ajuda a **combinar o comportamento** com o negócio antes de codar.

**Tempo estimado:** 2h30 · **Pré-requisito:** COD-02 e COD-03 (ajudam a entender onde a regra de negócio mora e como trocar adaptadores).

## Glossário

| Termo | Em português claro |
|---|---|
| **Teste de unidade** | Testa uma regra isolada (classe ou função), sem banco nem rede |
| **Teste de integração** | Testa a conversa entre duas partes reais (ex.: código + banco) |
| **Teste E2E (ponta a ponta)** | Percorre o sistema como o usuário (tela → API → banco) |
| **Teste de aceitação** | Confirma que o sistema atende a um critério do negócio |
| **TDD** | Escrever o teste **antes** do código, em ciclos curtos |
| **BDD** | Descrever comportamento em linguagem do negócio (Dado/Quando/Então) |
| **Test double** | Objeto "de mentira" que substitui uma dependência no teste |
| **Flaky test** | Teste que ora passa, ora falha, sem mudança no código |
| **Cobertura** | Percentual de linhas/ramos executados pelos testes |

## 1. Estratégia de qualidade (antes dos testes)

**Analogia da fábrica:** inspeção na entrada da matéria-prima é barata; descobrir o defeito com o produto já no cliente é caríssimo. Teste de unidade é a inspeção na entrada; E2E é a auditoria final.

Pergunte primeiro: **o que não pode falhar?** (característica prioritária, SIS-02).

| Característica prioritária | Tipo de teste que mais protege |
|---|---|
| Consistência de saldo/pedido | Unidade da regra + integração com banco real |
| Contrato entre sistemas | Teste de contrato (COD-09) |
| Desempenho | Teste de carga e fitness function (SIS-14) |
| Segurança | Análise estática, testes de autorização (COD-10, SIS-24) |
| Manutenibilidade | Testes de arquitetura (COD-10) |

## 2. Pirâmide de testes × troféu × sorvete

```
        /\          E2E (poucos, lentos, caros)
       /  \
      /----\        Integração (alguns)
     /      \
    /--------\      Unidade (muitos, rápidos, baratos)
```

| Modelo | Ideia | Quando faz sentido |
|---|---|---|
| **Pirâmide** | Muita unidade, pouca integração, pouquíssimo E2E | Regra de negócio rica (domínio, COD-02) |
| **Troféu** | Foco em **integração**; unidade e estática na base, E2E no topo | Aplicações com pouca regra e muita cola (APIs, front-end) |
| **Sorvete (anti-padrão)** | Muito E2E manual, pouca unidade | Nunca: lento, frágil, caro |

Regra prática: **quanto mais regra de negócio, mais unidade; quanto mais integração, mais teste de integração**. O que importa é o custo de achar o erro.

## 3. O que testar em cada nível

| Nível | Testa | Não testa | Velocidade |
|---|---|---|---|
| Unidade | Regras do domínio, cálculos, validações | Banco, HTTP, filas | milissegundos |
| Integração | Repositório com banco real, adaptador com provedor fake | Interface completa | segundos |
| Contrato | Formato de mensagens entre sistemas (COD-09) | Regras internas | segundos |
| E2E | 3 a 5 jornadas críticas (ex.: criar pedido → liberar) | Todas as variações | minutos |

## 4. TDD: o ciclo red → green → refactor

**Analogia do alfaiate:** ele marca o tecido antes de cortar. O teste é a marcação: define o resultado esperado antes do corte.

1. **Red:** escreva um teste que falha.
2. **Green:** escreva o **mínimo** de código para passar.
3. **Refactor:** limpe, mantendo os testes verdes.

### Exemplo passo a passo: "transferência não pode exceder o saldo"

**Passo 1 (red):**

```ts
// conta.test.ts
import { describe, it, expect } from "vitest";
import { Conta } from "./conta";

describe("Conta", () => {
  it("rejeita débito maior que o saldo", () => {
    const conta = new Conta("A", 10_000); // saldo em centavos (R$ 100,00)
    expect(() => conta.debitar(10_001)).toThrow("Saldo insuficiente");
  });
});
// Falha: a classe Conta ainda não existe.
```

**Passo 2 (green, o mínimo):**

```ts
// conta.ts
export class Conta {
  constructor(readonly id: string, private saldo: number) {}
  debitar(valor: number): void {
    if (valor > this.saldo) throw new Error("Saldo insuficiente");
    this.saldo -= valor;
  }
}
```

**Passo 3 (outro red):** um débito válido reduz o saldo.

```ts
it("reduz o saldo em um débito válido", () => {
  const conta = new Conta("A", 10_000);
  conta.debitar(2_500);
  expect(conta.saldoEmCentavos).toBe(7_500); // falha: getter não existe
});
```

**Passo 4 (green + refactor):** adicione `get saldoEmCentavos()`; depois, no refactor, troque `number` por um objeto de valor `Dinheiro` (COD-02) **sem mudar o comportamento** — os testes garantem isso.

**Passo 5 (borda):** valor zero ou negativo.

```ts
it.each([0, -1])("rejeita valor inválido (%i)", (valor) => {
  const conta = new Conta("A", 10_000);
  expect(() => conta.debitar(valor)).toThrow("Valor inválido");
});
```

**Benefício real do TDD:** força um código **testável**, ou seja, com dependências injetadas e regra isolada (a mesma ideia de COD-03 e COD-04).

**Limites do TDD:** não é obrigatório em tudo. Funciona muito bem em regras de negócio; rende menos em interface gráfica e em código exploratório (spike, SIS-11).

## 5. Test doubles: dublês de teste

| Tipo | O que faz | Exemplo | Quando usar |
|---|---|---|---|
| **Dummy** | Só preenche um parâmetro | Um logger que não faz nada | Parâmetro obrigatório sem uso |
| **Stub** | Devolve respostas fixas | `buscarPorId` sempre devolve a conta A | Controlar a entrada do teste |
| **Spy** | Registra como foi chamado | Guarda quantos e-mails foram enviados | Verificar efeitos colaterais |
| **Mock** | Stub + expectativa verificada | "deve chamar `enviar` 1 vez" | Verificar interação, com moderação |
| **Fake** | Implementação simples e funcional | Repositório em memória | **Preferido** em arquitetura hexagonal |

Em arquitetura hexagonal (COD-03), o **fake** é o melhor amigo: um `ContaRepositoryMemoria` age como o banco real e deixa o teste de caso de uso rápido e legível. Mock demais gera testes frágeis, que quebram a cada refactor.

```ts
// Teste do caso de uso com fake (sem banco, sem rede)
it("transfere entre contas", async () => {
  const repo = new ContaRepositoryMemoria();
  await repo.salvar(new Conta("A", 10_000));
  await repo.salvar(new Conta("B", 0));

  await new TransferirDinheiro(repo).executar("A", "B", 2_500);

  expect((await repo.buscarPorId("B"))!.saldoEmCentavos).toBe(2_500);
});
```

## 6. BDD: comportamento em linguagem do negócio

**Analogia do contrato de obra:** antes de construir, arquiteto e cliente assinam a planta. O BDD é a "planta" do comportamento, escrita em português claro.

### Gherkin (Dado / Quando / Então)

```gherkin
# language: pt
Funcionalidade: Liberar pedido para produção

  Cenário: Pedido com projeto validado é liberado
    Dado um pedido aprovado com projeto de engenharia validado
    Quando o PCP solicita a liberação do pedido
    Então o pedido fica com status "LIBERADO"
    E uma ordem de produção é criada

  Cenário: Pedido sem projeto validado não é liberado
    Dado um pedido aprovado sem projeto de engenharia
    Quando o PCP solicita a liberação do pedido
    Então a liberação é recusada com o motivo "Projeto pendente de validação"
```

### Cucumber (conceito)

Ferramentas como o **Cucumber** leem o arquivo `.feature` e ligam cada frase a uma função de teste ("step definition"). Ganho: o texto vira **documentação viva** e teste executável. Custo: manter a cola. Use BDD **onde há conversa com o negócio**, não em todo teste de unidade.

### Three Amigos e specification by example

| Prática | Como funciona |
|---|---|
| **Three Amigos** | Negócio, desenvolvimento e teste conversam **antes** de codar |
| **Specification by example** | A regra é explicada por **exemplos concretos** (os cenários), não por texto abstrato |
| **Regra de ouro** | Se o cenário só o dev entende, não é BDD, é teste com sintaxe diferente |

## 7. Testes de aceitação

Respondem: "entregamos o que o negócio pediu?". Cada **critério de aceite** (GES-04) vira um cenário. Rodam no nível de **caso de uso** (rápidos, com fakes) sempre que possível, e só alguns no nível E2E.

## 8. Outras técnicas (resumo)

| Técnica | Em uma frase | Quando vale |
|---|---|---|
| **Teste de propriedade** | Em vez de exemplos, declara uma regra geral e a ferramenta testa centenas de entradas (ex.: fast-check) | Cálculos financeiros (somar e subtrair centavos nunca perde valor) |
| **Teste de mutação** | A ferramenta altera o código (ex.: `>` vira `>=`) e vê se algum teste falha (Stryker) | Medir se os testes realmente pegam erro |
| **Teste de snapshot** | Compara saída com uma versão salva | Com cuidado: vira "aceitar tudo" |

```ts
// Teste de propriedade (conceito, com fast-check): somar e subtrair nunca perde centavos
import fc from "fast-check";
it("subtrair o que somou devolve o valor original", () => {
  fc.assert(fc.property(fc.nat(1_000_000), fc.nat(1_000_000), (a, b) => {
    return Dinheiro.deCentavos(a).somar(Dinheiro.deCentavos(b)).subtrair(Dinheiro.deCentavos(b)).centavos === a;
  }));
});
```

## 9. Flaky tests (testes instáveis)

Teste que falha "às vezes" destrói a confiança: o time passa a ignorar o vermelho.

| Causa comum | Correção |
|---|---|
| Dependência de horário (`new Date()`) | Injete um relógio falso |
| Ordem entre testes / estado compartilhado | Isole dados; limpe após cada teste |
| Espera fixa (`sleep`) | Espere a condição, não o tempo |
| Rede externa real | Use fake ou container local (COD-09) |
| Concorrência | Torne determinístico ou isole |

Regra: **teste flaky é bug**. Corrija em até uma semana ou **quarentene** (separe) e registre como dívida (COD-10).

## 10. Cobertura: o que mede e o que não mede

| Mede | **Não** mede |
|---|---|
| Quais linhas/ramos foram **executados** | Se as asserções são **boas** |
| Áreas sem nenhum teste | Se a regra certa foi testada |
| Tendência ao longo do tempo | Qualidade do design |

- 100% de cobertura **não** garante ausência de bugs (teste sem `expect` cobre e não verifica nada).
- Meta útil: **cobertura em código novo** (ex.: acima de um piso combinado pelo time) e **mutação** nas regras críticas.
- Use a cobertura para achar **buracos**, não como troféu.

## 11. Custo × benefício

| Teste | Custo para escrever | Custo para manter | Valor |
|---|---|---|---|
| Unidade de regra | Baixo | Baixo | Alto |
| Integração com container | Médio | Médio | Alto |
| E2E | Alto | **Alto** | Alto, mas só nas jornadas críticas |
| Teste que replica a implementação | Baixo | Alto (quebra a cada refactor) | Baixo |

Teste o **comportamento**, não a implementação: se um refactor interno quebra o teste sem mudar o resultado, o teste está acoplado demais.

## 12. Exemplo de pipeline de testes

```yaml
# .github/workflows/qualidade.yml (esboço)
name: qualidade
on: [pull_request]
jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: ".nvmrc", cache: npm }
      - run: npm ci
      - run: npm run lint            # análise estática barata primeiro (COD-10)
      - run: npm run test:unit       # rápido: falha cedo
      - run: npm run test:integration # com containers (COD-09)
      - run: npm run test:contract    # contratos (COD-09)
      # E2E: só jornadas críticas, em etapa separada ou noturna
```

Ordem: **do mais barato ao mais caro**, para falhar cedo. Verifique as versões das ações na documentação oficial.

## Erros comuns

| Erro | Efeito |
|---|---|
| Pirâmide invertida (sorvete) | Pipeline lento, testes frágeis |
| Mock em tudo | Testes que quebram em todo refactor |
| TDD dogmático em código exploratório | Perde tempo |
| BDD escrito só por devs | Vira burocracia sem valor de negócio |
| Perseguir 100% de cobertura | Testes vazios para "bater a meta" |
| Ignorar teste flaky | O time para de confiar no pipeline |
| Dados reais de clientes nos testes | Risco de LGPD (use dados fictícios) |

## Exercícios

1. Faça TDD da regra "transferência acima de R$ 5.000,00 exige confirmação": escreva o teste vermelho, o mínimo verde e o refactor.
2. Classifique em dublê (dummy, stub, spy, mock, fake): um repositório em memória; um e-mail "contador" que conta envios; um objeto que devolve sempre a mesma taxa.
3. Escreva um cenário Gherkin em português para "validar projeto de engenharia contra o pedido".
4. Dado um sistema com 10 testes E2E, 5 de integração e 20 de unidade, ele é pirâmide, troféu ou sorvete? O que você mudaria?
5. Liste 3 causas de um teste flaky no seu projeto e como eliminar cada uma.

## Para memorizar

- **Muita unidade, alguma integração, poucos E2E**; o objetivo é achar erro barato.
- **TDD** = red → green → refactor; ajuda a projetar código testável.
- **BDD** = combinar comportamento com o negócio em Dado/Quando/Então.
- **Fake** > mock em arquitetura hexagonal.
- **Cobertura** acha buracos; não prova qualidade.
- **Flaky é bug.**

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, a regra mais cara de errar provavelmente é a **liberação de pedido para produção** (um erro vira material cortado errado). Hipótese: cubra essa regra com **unidade + BDD** (cenários combinados com PCP e engenharia), use **fakes** para o comercial e para o storage de arquivos CAD, e reserve **E2E** para 3 jornadas (vendedor cria pedido → engenharia valida → PCP libera). Valide com o time quais regras o negócio considera críticas.

Próximo: COD-09 · Testes de contrato e de integração (Pact, Testcontainers)
