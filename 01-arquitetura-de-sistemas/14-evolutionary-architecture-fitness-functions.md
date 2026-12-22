# SIS-14 · Evolutionary Architecture e fitness functions

> **Resumo:** uma arquitetura **evolutiva** aceita que o futuro é incerto e foi desenhada para **mudar com segurança**. A ferramenta central são as **fitness functions**: verificações automáticas que dizem, a cada mudança, se a arquitetura continua com as características que prometeu (rápida, desacoplada, segura). É governança **por código**, não por reunião.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-01, SIS-02 e SIS-03. Ajuda ter lido SIS-11.

## Glossário

| Termo | Em português claro |
|---|---|
| **Arquitetura evolutiva** | Arquitetura que suporta mudança guiada e incremental ao longo do tempo |
| **Fitness function** | Verificação objetiva de uma característica da arquitetura |
| **Mudança guiada** | A evolução é dirigida por métricas e metas, não por acaso |
| **Quantum arquitetural** | Menor parte implantável de forma independente, com alta coesão funcional |
| **Acoplamento** | Quanto uma parte depende de outra |
| **Coesão** | Quanto os elementos de uma parte pertencem juntos |
| **Erosão arquitetural** | Degradação lenta: o código vai violando a arquitetura desenhada |
| **Drift** | Diferença entre a arquitetura documentada e a real |

## 1. O problema: a arquitetura apodrece sozinha

**Analogia da casa:** você desenhou uma planta ótima. Todo mês alguém abre uma janela, move uma parede, puxa um cabo. Em dois anos, a casa não se parece com a planta. A arquitetura sofre **erosão** do mesmo jeito, uma exceção por vez.

A resposta clássica é "documentar e fazer revisão de código". Funciona mal: revisão humana é inconsistente e cansa. A resposta evolutiva: **automatizar a verificação** do que importa.

## 2. As três ideias do livro-base

| Ideia | Significado | Efeito prático |
|---|---|---|
| **Mudança incremental** | Entregar e mudar em passos pequenos, com pipeline | Menos risco por mudança |
| **Fitness functions** | Teste automático de característica | A arquitetura se defende sozinha |
| **Acoplamento adequado** | Limites onde a mudança deve parar | Mudança local não vira mudança global |

## 3. Quantum arquitetural (a menor peça independente)

Um quantum é algo que pode ser **implantado de forma independente**, com **alta coesão** funcional e acoplamento controlado. Ele define **onde** você pode ter características diferentes.

| Exemplo | Quantum? |
|---|---|
| Monolito modular com um banco | **Um** quantum (tudo implantado junto) |
| Três microsserviços com bancos próprios e comunicação por eventos | **Três** quanta |
| Três serviços que compartilham o mesmo banco | **Um** quantum (acoplados pelo banco) |

**Por quê importa:** um sistema que precisa de **alta escala em uma parte** e **alta consistência em outra** talvez exija quanta diferentes (ver SIS-05).

## 4. Tipos de fitness function

| Eixo | Opção A | Opção B |
|---|---|---|
| **Escopo** | **Atômica**: testa uma característica isolada | **Holística**: testa várias juntas (ex.: carga + segurança) |
| **Gatilho** | **Disparada**: roda por evento (commit, deploy) | **Contínua**: roda sempre (monitoramento em produção) |
| **Dinamismo** | **Estática**: resultado fixo (ex.: dependência proibida) | **Dinâmica**: depende do contexto (ex.: latência sob carga) |
| **Automação** | **Automatizada**: roda no pipeline | **Manual**: revisão periódica (ex.: auditoria) |

> A maior parte do valor está em **atômicas + disparadas + automatizadas** no CI.

## 5. Catálogo de exemplos

| Característica | Fitness function | Onde roda |
|---|---|---|
| **Modularidade** | Domínio não importa infra; sem dependência circular | CI (análise estática) |
| **Fronteiras** | Módulo só acessa outro pela API pública | CI |
| **Desempenho** | p95 do caminho crítico < 300 ms em teste de carga | CI noturno |
| **Disponibilidade** | Orçamento de erro do SLO não esgotado | Monitoramento (contínua) |
| **Qualidade** | Cobertura mínima nas regras de negócio | CI |
| **Entrega** | Tempo de ciclo (commit → produção) < 1 dia | Métricas DORA (OPS-03) |
| **Segurança** | Nenhuma dependência com vulnerabilidade crítica | CI (OPS-09) |
| **Segredos** | Nenhum segredo no repositório | CI (hook e scanner) |
| **Tamanho** | Nenhum módulo com mais de N arquivos/linhas | CI |
| **Dados** | Migração sempre compatível com a versão anterior | CI |

## 6. Implementando no CI: regra de dependência

Ferramenta: **dependency-cruiser** (para JavaScript/TypeScript). Verifica imports contra regras.

### Configuração (`.dependency-cruiser.cjs`)

```js
// Regras de arquitetura verificadas a cada commit.
module.exports = {
  forbidden: [
    {
      // O domínio nunca pode importar aplicação nem infraestrutura
      name: "dominio-nao-importa-fora",
      severity: "error",
      from: { path: "^src/domain" },
      to: { path: "^src/(application|infra)" },
    },
    {
      // Proíbe ciclos entre módulos
      name: "sem-dependencia-circular",
      severity: "error",
      from: {},
      to: { circular: true },
    },
    {
      // Um módulo só pode ser usado por outro através do seu index.ts público
      name: "modulos-so-pela-api-publica",
      severity: "error",
      from: { path: "^src/modulos/([^/]+)/" },
      to: {
        path: "^src/modulos/([^/]+)/",
        pathNot: ["^src/modulos/$1/", "^src/modulos/[^/]+/index\\.ts$"],
      },
    },
  ],
};
```

### Execução no pipeline

```bash
# Falha o build (código de saída diferente de zero) se alguma regra for violada
npx depcruise src --config .dependency-cruiser.cjs
```

> Verifique a sintaxe das regras na documentação da versão atual da ferramenta.

## 7. Implementando no CI: um teste simples de desempenho

```ts
// teste/fitness-desempenho.test.ts
// Fitness function atômica: o cálculo de tarifa precisa continuar rápido.
import { performance } from "node:perf_hooks";
import { calcularTarifa } from "../src/domain/tarifa";

const execucoes = 10_000;
const inicio = performance.now();
for (let i = 0; i < execucoes; i++) {
  calcularTarifa({ valorCentavos: 100_00, tipo: "PIX" });
}
const mediaMs = (performance.now() - inicio) / execucoes;

// Limite acordado no ADR-012: 0,1 ms por cálculo
if (mediaMs > 0.1) {
  console.error(`Fitness violada: média ${mediaMs.toFixed(4)} ms (limite 0,1 ms)`);
  process.exit(1); // quebra o build
}
console.log(`OK: média ${mediaMs.toFixed(4)} ms`);
```

## 8. Fluxo completo: da característica à verificação

```mermaid
flowchart LR
    A["Característica priorizada (SIS-02)"] --> B["Medida definida"]
    B --> C["ADR registra a decisão (SIS-03)"]
    C --> D["Fitness function no CI"]
    D --> E{"Passou?"}
    E -->|sim| F["Deploy segue"]
    E -->|não| G["Build quebra, time decide: corrigir código ou revisar ADR"]
```

**Ponto importante:** quando a fitness quebra, há **duas respostas legítimas**: corrigir o código **ou** revisar a decisão (novo ADR). O erro é **desligar** o teste sem decidir.

## 9. Governança por código

| Governança tradicional | Governança por fitness function |
|---|---|
| Comitê aprova antes | Pipeline verifica durante |
| "Lembre-se de não fazer X" | O build **impede** X |
| Conhecimento na cabeça de quem revisa | Regra escrita, versionada, revisável |
| Auditoria periódica | Verificação a cada commit |

Isso libera o arquiteto de ser "o fiscal" e permite **autonomia dos times dentro de guardrails** (ver GES-05 e GES-06).

## 10. Como não criar fitness function inútil

- Ligue **cada função a uma característica priorizada**. Sem característica, sem função.
- **Meça algo que muda o comportamento**: se ninguém age quando falha, é decoração.
- Comece com **3 a 5**, não 50.
- Evite **limites arbitrários**: derive o número do SLO ou de um ADR.
- Cuide dos **falsos positivos**: teste instável é ignorado e depois desligado.
- **Revise** os limites a cada trimestre.

## 11. Erros comuns

| Erro | Efeito |
|---|---|
| Fitness function sem dono | Ninguém conserta quando quebra |
| Desligar a regra para "passar o build" | Erosão volta |
| Só métricas de vaidade (linhas de código) | Não protege nenhuma característica |
| Testes de desempenho instáveis no CI | Perde-se a confiança |
| Esperar arquitetura "perfeita" de início | Evolutiva significa **aprender e ajustar** |
| Confundir evolutiva com "sem planejamento" | Planeja-se o suficiente e verifica-se o resto |

## Exercícios

1. Liste 5 fitness functions para uma **medtech** (ex.: dados de paciente nunca saem do módulo X) e classifique cada uma pelos quatro eixos da seção 4.
2. Escreva a regra do dependency-cruiser que impeça o módulo `faturamento` de importar `prontuario` diretamente.
3. Dado o ADR "Monolito modular com módulos Engenharia, PCP e Logística", defina duas fitness functions que protejam as fronteiras.
4. Explique, com um exemplo, a diferença entre **corrigir o código** e **revisar o ADR** quando uma fitness quebra.
5. Descreva um quantum arquitetural no sistema onde você trabalha e diga se há quanta demais ou de menos.

## Para memorizar

- Arquitetura evolutiva = **mudança guiada** + **verificação automática**.
- Fitness function = teste de **característica**, não de funcionalidade.
- Priorize **atômicas, disparadas, automatizadas** no CI.
- Quebrou? **Corrija o código ou revise o ADR**, nunca silencie.
- Poucas, úteis, ligadas a ADRs e SLOs.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar: o novo sistema (engenharia, validação, PCP, logística) é um monolito modular (SIS-28).

- **Fronteira de módulos:** `Engenharia`, `PCP` e `Logística` só se falam por interface pública (regra `modulos-so-pela-api-publica`).
- **Integração com o comercial:** nenhum módulo importa o formato do sistema comercial diretamente, só o adaptador (ACL).
- **Rastreabilidade:** teste garante que toda liberação de projeto grava **usuário e versão** do arquivo.
- **Disponibilidade no turno:** SLO medido em horário produtivo, com alerta quando o orçamento de erro acabar (OPS-13).
- **Gatilho de extração:** se um módulo precisar escalar diferente, a fitness de acoplamento mostra o custo de separá-lo (SIS-15).

Próximo: SIS-15 · Modernização de legado: Strangler Fig e roadmap técnico
