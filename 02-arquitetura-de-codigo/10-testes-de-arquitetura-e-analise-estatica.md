# COD-10 · Testes de arquitetura (ArchUnit) e análise estática (SonarQube)

> **Resumo:** decisões de arquitetura que vivem só em um documento são esquecidas. **Testes de arquitetura** transformam a regra ("o domínio não importa infraestrutura") em um teste que **quebra o build** se alguém violar. **Análise estática** (SonarQube e similares) lê o código sem executá-lo e aponta bugs, vulnerabilidades, duplicação e dívida técnica. Juntos, mantêm a arquitetura **viva**.

**Tempo estimado:** 2h30 · **Pré-requisito:** COD-03 e COD-04 (regra de dependência) e COD-08 (pirâmide de testes).

## Glossário

| Termo | Em português claro |
|---|---|
| **Teste de arquitetura** | Teste automatizado que verifica regras de estrutura (quem pode importar quem) |
| **ArchUnit** | Biblioteca Java para escrever essas regras como testes |
| **dependency-cruiser** | Ferramenta para JavaScript/TypeScript que valida regras de dependência |
| **Ciclo de dependência** | A depende de B e B depende de A (direta ou indiretamente) |
| **Análise estática** | Examinar o código sem rodá-lo |
| **Code smell** | Sinal de código ruim de manter (não é bug, mas cheira mal) |
| **Complexidade ciclomática/cognitiva** | Medidas de quão difícil é entender uma função |
| **Quality Gate** | Portão de qualidade: critérios que o código novo deve cumprir |
| **Dívida técnica** | Custo futuro de atalhos tomados hoje |
| **Hotspot (segurança)** | Trecho sensível que exige revisão humana |

## 1. Por que automatizar a arquitetura

**Analogia do alvará de obra:** a planta aprovada diz "parede aqui". Sem inspeção, o pedreiro move a parede. O teste de arquitetura é o **fiscal na obra**.

Sem verificação automática, a arquitetura **apodrece**: um `import` apressado, uma exceção "só dessa vez", e em seis meses o domínio depende do banco. O teste de arquitetura é uma **fitness function** (SIS-14) para a estrutura do código.

## 2. Regras típicas

| Regra | Protege |
|---|---|
| `domain` não importa `infra` nem `application` | Isolamento do negócio (COD-03, COD-04) |
| Sem ciclos entre módulos | Possibilidade de extrair um módulo depois (SIS-05) |
| Módulos só conversam pela **API pública** (`index.ts`) | Fronteiras do monolito modular |
| Controllers não acessam repositórios direto | Camadas |
| Convenção de nomes (`*Repository` em `infra`) | Navegação e consistência |
| Ninguém importa de `test` em código de produção | Higiene |

## 3. ArchUnit (Java)

```java
// ArquiteturaTest.java
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(packages = "br.com.exemplo")
class ArquiteturaTest {

  // O domínio não pode depender de infraestrutura nem da camada de aplicação
  @ArchTest
  static final ArchRule dominio_nao_depende_de_infra =
      noClasses().that().resideInAPackage("..domain..")
          .should().dependOnClassesThat().resideInAnyPackage("..infra..", "..application..");

  // Cada módulo de negócio é uma "fatia" e não pode haver ciclos entre elas
  @ArchTest
  static final ArchRule sem_ciclos_entre_modulos =
      slices().matching("br.com.exemplo.modulos.(*)..").should().beFreeOfCycles();

  // Repositórios concretos devem ficar em infra e terminar com "Repository"
  @ArchTest
  static final ArchRule repositorios_em_infra =
      classes().that().haveSimpleNameEndingWith("RepositoryPostgres")
          .should().resideInAPackage("..infra..");
}
```

Se você usa Java/Kotlin, ArchUnit é o padrão. Para outras linguagens existem equivalentes (NetArchTest para .NET, por exemplo).

## 4. Equivalentes em TypeScript

### 4.1 dependency-cruiser (configuração)

```js
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: "dominio-nao-importa-infra",
      comment: "O domínio não pode conhecer infraestrutura nem aplicação",
      severity: "error",
      from: { path: "^src/domain" },
      to: { path: "^src/(infra|application)" },
    },
    {
      name: "sem-ciclos",
      comment: "Ciclos impedem extrair módulos depois",
      severity: "error",
      from: {},
      to: { circular: true },
    },
    {
      name: "modulos-so-via-api-publica",
      comment: "Um módulo só importa outro módulo pelo index.ts dele",
      severity: "error",
      from: { path: "^src/modules/([^/]+)/" },
      to: {
        path: "^src/modules/([^/]+)/",
        pathNot: ["^src/modules/$1/", "^src/modules/[^/]+/index\\.ts$"],
      },
    },
  ],
};
```

```bash
# Roda no CI: sai com erro se houver violação
npx depcruise src --config .dependency-cruiser.cjs
```

### 4.2 ts-arch (como teste)

```ts
// arquitetura.test.ts
import { describe, it } from "vitest";
import { filesOfProject } from "tsarch";
import "tsarch/dist/jest"; // matchers; confirme a integração com seu runner na documentação

describe("Arquitetura", () => {
  it("o domínio não depende de infra", async () => {
    const regra = filesOfProject()
      .inFolder("domain")
      .shouldNot()
      .dependOnFiles()
      .inFolder("infra");
    await expect(regra).toPassAsync();
  });

  it("não há ciclos nas pastas de módulos", async () => {
    const regra = filesOfProject().inFolder("modules").should().beFreeOfCycles();
    await expect(regra).toPassAsync();
  });
});
```

### 4.3 ESLint com boundaries (feedback no editor)

```js
// eslint.config.js (conceito, plugin eslint-plugin-boundaries)
export default [{
  settings: {
    "boundaries/elements": [
      { type: "domain", pattern: "src/domain/*" },
      { type: "application", pattern: "src/application/*" },
      { type: "infra", pattern: "src/infra/*" },
    ],
  },
  rules: {
    "boundaries/element-types": ["error", {
      default: "disallow",
      rules: [
        { from: "domain", allow: [] },
        { from: "application", allow: ["domain"] },
        { from: "infra", allow: ["domain", "application"] },
      ],
    }],
  },
}];
```

Vantagem do ESLint: o erro aparece **no editor**, antes do commit. A ferramenta e as opções mudam; consulte a documentação oficial de cada uma.

| Ferramenta | Melhor para |
|---|---|
| ArchUnit | Java/Kotlin |
| dependency-cruiser | Regras de dependência e ciclos em JS/TS, relatórios e grafos |
| ts-arch | Regras como testes em TS (estilo ArchUnit) |
| ESLint boundaries | Feedback imediato no editor |

## 5. Análise estática

Lê o código **sem executar** e procura padrões problemáticos. É barata e roda a cada commit.

| Categoria | O que aponta | Exemplo |
|---|---|---|
| **Bugs** | Erro provável de lógica | Desreferência de valor nulo |
| **Vulnerabilidades** | Falhas de segurança conhecidas | Concatenar SQL com entrada do usuário |
| **Security hotspots** | Trechos que pedem revisão humana | Uso de criptografia, regex complexa |
| **Code smells** | Dificulta manutenção | Função com 200 linhas |
| **Duplicação** | Código copiado | Mesma regra em 3 lugares |
| **Cobertura** | Importada dos relatórios de teste | Percentual de código novo coberto |

### Complexidade

| Medida | O que conta | Uso |
|---|---|---|
| **Ciclomática** | Número de caminhos independentes (cada `if`, `for`, `case`) | Quantos testes no mínimo a função pede |
| **Cognitiva** | Esforço humano para entender (aninhamento pesa mais) | Legibilidade |

Função com complexidade alta é candidata a divisão. É um **sinal**, não uma sentença.

## 6. SonarQube na prática

### Conceitos

| Conceito | Significado |
|---|---|
| **Quality Gate** | Conjunto de condições; se falhar, o PR não passa |
| **New code × Overall code** | "Código novo" é o que mudou desde uma referência (ex.: última versão); "geral" é o legado inteiro |
| **Clean as You Code** | Exija qualidade no código **novo**; não trave o time tentando consertar todo o legado de uma vez |
| **Dívida técnica estimada** | Tempo estimado para corrigir os problemas encontrados |
| **Ratings A-E** | Notas de confiabilidade, segurança e manutenibilidade (A é o melhor) |

Um quality gate típico exige, sobre o **código novo**: sem novos bugs ou vulnerabilidades, cobertura acima de um piso, duplicação abaixo de um limite e hotspots revisados. Os limites padrão mudam entre versões; verifique a documentação e **ajuste ao seu contexto**.

### Integração no CI (sem segredo no código)

```yaml
# .github/workflows/sonar.yml (esboço)
name: sonar
on:
  pull_request:
  push: { branches: [main] }
jobs:
  analise:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }      # histórico completo: necessário para detectar "código novo"
      - uses: actions/setup-node@v4
        with: { node-version-file: ".nvmrc", cache: npm }
      - run: npm ci
      - run: npm run test -- --coverage   # gera o relatório de cobertura
      - uses: SonarSource/sonarqube-scan-action@v5   # confirme a versão atual na documentação
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}      # segredo do CI, nunca no repositório
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

```properties
# sonar-project.properties (sem credenciais)
sonar.projectKey=modulo-validacao
sonar.sources=src
sonar.tests=src
sonar.test.inclusions=**/*.test.ts
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.exclusions=**/node_modules/**,**/dist/**
```

### Alternativas e complementos

| Ferramenta | Foco |
|---|---|
| **ESLint** | Estilo e erros comuns em JS/TS, rápido no editor |
| **Semgrep** | Regras de padrão de código personalizáveis (bom para segurança) |
| **CodeQL** | Análise profunda de vulnerabilidades (ver OPS-09) |
| **SonarQube** | Painel único de qualidade, dívida e histórico |

Não é preciso todas: comece com ESLint + testes de arquitetura; adicione Sonar quando precisar de **histórico, painel e quality gate** para o time.

## 7. Gestão de dívida técnica

**Analogia do empréstimo:** dívida técnica tem **juros**. Um atalho consciente para entregar no prazo pode ser bom negócio; o erro é não registrar nem pagar.

| Tipo | Exemplo | Postura |
|---|---|---|
| **Deliberada e prudente** | "Entregamos sem cache agora, medimos depois" | Aceitável, **registre** |
| **Inadvertida** | Só percebemos depois que o modelo estava errado | Aprendizado: refatore |
| **Imprudente** | "Não temos tempo para testes" | Evitar |

Prática:
1. **Registrar** cada dívida (ADR curta ou item no backlog, SIS-03) com impacto e custo estimado.
2. **Priorizar** por **juros** (quanto atrapalha hoje) e **risco** (quanto custa se falhar), não por incômodo estético.
3. **Orçamento de dívida:** reserve uma fatia fixa da capacidade (ex.: uma parcela de cada sprint, combinada com a gestão).
4. **Regra do escoteiro:** deixe o código um pouco melhor do que encontrou.
5. **Revisar** periodicamente (GES-05).

## 8. Métricas que enganam

| Métrica | Por que engana |
|---|---|
| **100% de cobertura** | Teste sem asserção cobre e não verifica |
| **Linhas de código** | Menos código nem sempre é melhor; mais não é produtividade |
| **Número de bugs fechados** | Premia o sistema com mais bugs |
| **Dívida em horas (Sonar)** | É estimativa grosseira; use para **tendência** |
| **Complexidade por função isolada** | Esconde o acoplamento entre módulos |

Use métrica como **sinal para conversar**, nunca como meta de desempenho individual (a métrica vira alvo e perde o valor).

## 9. Como apresentar dívida ao negócio (liga a GES-03)

Evite "precisamos refatorar". Traduza em **custo e risco**:

| Em vez de... | Diga... |
|---|---|
| "O módulo de PCP está sujo" | "Cada mudança de regra no PCP leva 3× o tempo previsto; são cerca de X dias por mês" |
| "Falta cobertura de testes" | "Já tivemos N incidentes de liberação errada; o teste dessa regra reduz esse risco" |
| "Precisamos atualizar a biblioteca" | "A versão atual sai de suporte em DD/MM/AAAA; sem atualizar, ficamos expostos a falhas conhecidas" |

Mostre: **custo de manter** × **custo de pagar** × **o que o negócio ganha** (prazo, risco, capacidade).

## 10. Pipeline completo (resumo)

```
commit → ESLint + testes de arquitetura (segundos)
       → testes de unidade (segundos)
       → integração e contrato (COD-09)
       → Sonar (quality gate no código novo)
       → CodeQL/scan de segurança (OPS-09)
       → deploy
```

## Erros comuns

| Erro | Efeito |
|---|---|
| Regra de arquitetura só no wiki | É violada em semanas |
| Teste de arquitetura com exceções demais | Perde o sentido |
| Ligar o Sonar e exigir limpar todo o legado | Time desiste; use "código novo" |
| Meta de cobertura como bônus | Testes vazios |
| Ignorar hotspots de segurança | Falha real passa |
| Token do Sonar no repositório | Vazamento de credencial |
| Dívida sem registro | Ninguém sabe o tamanho nem os juros |

## Exercícios

1. Escreva as 3 regras de dependência do seu projeto e implemente cada uma com dependency-cruiser.
2. Introduza de propósito um `import` do domínio para a infra e veja o build falhar. Depois corrija.
3. Configure um quality gate hipotético para **código novo** e justifique cada limite.
4. Liste 5 dívidas técnicas reais do seu time e priorize por juros × risco.
5. Reescreva "o código está ruim" como uma frase para a diretoria, com custo e risco.

## Para memorizar

- **Teste de arquitetura** = a regra de estrutura que quebra o build.
- **Análise estática** acha bugs, vulnerabilidades, duplicação e smells **sem rodar** o código.
- **Quality gate no código novo** (Clean as You Code).
- **Dívida** tem juros: registre, priorize, reserve orçamento.
- Métrica é **sinal**, não meta.

## Aplicação ao cenário industrial (hipótese)

Se o fluxo comercial → engenharia → PCP → logística for um **monolito modular** (SIS-28), a promessa de "extrair um módulo depois" só vale se as **fronteiras entre módulos forem protegidas**. Hipótese: crie regras de dependência por módulo (engenharia, validação, PCP, logística) e proíba ciclos desde o primeiro dia; sem isso, a modularidade vira ilusão em poucos meses. Use análise estática no código novo e registre a dívida assumida no protótipo (SIS-11) como ADR, para tratá-la antes de ir à produção. Valide com o time que ferramentas já fazem parte da stack.

Próximo: SIS-12 · ATAM e análise de trade-offs arquiteturais
