# SIS-11 · Prototipar decisões técnicas (spike, walking skeleton, fitness function)

> **Resumo:** antes de cravar uma decisão de arquitetura, **teste-a barato**. Um protótipo bem escolhido responde "isso funciona para o nosso caso?" em horas, não em meses.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (mais proveitoso após SIS-03 e COD-03/COD-04).

## Glossário

| Termo | Em português claro |
|---|---|
| **Spike** | Experimento curto e descartável para **aprender**, não para entregar |
| **Prova de conceito (PoC)** | Mostra que a ideia é viável tecnicamente |
| **Walking skeleton** | Versão mínima que atravessa **todas as camadas** de ponta a ponta |
| **Fitness function** | Teste automatizado que vigia uma característica de arquitetura |
| **Time-box** | Limite de tempo fixo para o experimento |
| **Critério de sucesso** | O que precisa ser verdade para aprovar a decisão |

## 1. Por que prototipar

**Analogia do test-drive:** ninguém compra um carro só pelo catálogo. Você dirige, vê como se comporta no seu trajeto.

Protótipo evita:
- Escolher tecnologia por hype e descobrir o limite em produção.
- Debate de opinião sem evidência.
- Decisão cara e difícil de reverter.

## 2. Tipos de protótipo

| Tipo | Pergunta que responde | Destino |
|---|---|---|
| **Spike** | "Esta biblioteca/provedor faz X?" | Descartar |
| **PoC** | "Esta abordagem é viável para o nosso volume?" | Descartar ou virar base |
| **Walking skeleton** | "A arquitetura se encaixa de ponta a ponta?" | **Base do projeto** |
| **Teste de carga** | "Aguenta 1.000 req/s?" | Descartar |

## 3. Receita de um spike (checklist)

1. **Pergunta única** (ex.: "o provedor Pix aceita 500 req/s com p95 < 300 ms?").
2. **Critério de sucesso** escrito *antes* (número).
3. **Time-box** (ex.: 1 dia).
4. **Código descartável**: sem polir, sem arquitetura.
5. **Resultado registrado** (ADR com os dados medidos).
6. **Jogue o código fora** (ou o isole em pasta `spikes/`).

### Exemplo: medir um provedor de pagamento

```ts
// spike/medir-provedor.ts: descartável. Mede latência de 200 chamadas.
const latencias: number[] = [];

for (let i = 0; i < 200; i++) {
  const t0 = performance.now();
  await fetch(process.env.PROVEDOR_URL!, {          // URL vem de variável de ambiente
    headers: { Authorization: `Bearer ${process.env.PROVEDOR_TOKEN}` }, // nunca no código
  });
  latencias.push(performance.now() - t0);
}

latencias.sort((a, b) => a - b);
const p95 = latencias[Math.floor(latencias.length * 0.95)];
console.log(`p95 = ${p95.toFixed(0)} ms (meta: < 300 ms)`);
```

**Credenciais nunca vão no código**: use variáveis de ambiente.

## 4. Walking skeleton (para validar a arquitetura)

Implemente **um** caso de uso fino, atravessando todas as camadas, para provar que a estrutura funciona.

```
HTTP (controller) ─▶ Caso de uso ─▶ Entidade ─▶ Porta ─▶ Adaptador (memória → Postgres)
```

Passos:
1. Escolha o caso mais simples e relevante (ex.: "consultar saldo").
2. Implemente com **adaptador em memória**.
3. Escreva um teste que roda **sem infra**.
4. Troque para o adaptador real (Postgres) sem alterar domínio e caso de uso.
5. Se precisou alterar o núcleo, a fronteira está errada. **Descubra agora**, não no mês 6.

## 5. Protótipo comparativo (lado a lado)

Para decidir entre duas abordagens, implemente **a mesma funcionalidade pequena** nas duas e compare com critérios.

| Critério | Camadas simples | Hexagonal |
|---|---|---|
| Linhas / arquivos | ? | ? |
| Teste da regra sem banco | ? | ? |
| Tempo para trocar o adaptador | ? | ? |
| Facilidade para um dev novo entender | ? | ? |

Preencha com **números medidos**, não impressão.

## 6. Fitness functions (a decisão não se perde)

Depois de decidir, **automatize** a verificação.

### Regra de dependência (domínio não importa infra)

```ts
// teste/arquitetura.test.ts: quebra o build se o domínio importar camada externa.
import { readdirSync, readFileSync } from "node:fs";
import { join } from "node:path";

const dir = "src/domain";
for (const arq of readdirSync(dir).filter(a => a.endsWith(".ts"))) {
  const conteudo = readFileSync(join(dir, arq), "utf8");
  const viola = /from\s+["'](\.\.\/)+(infra|application)\//.test(conteudo);
  console.assert(!viola, `Violação: ${arq} importa camada externa`);
}
```

(Ferramentas como `dependency-cruiser` ou `ArchUnit` fazem isso de forma robusta.)

### Desempenho de caminho crítico

```ts
import { performance } from "node:perf_hooks";

const t0 = performance.now();
for (let i = 0; i < 10_000; i++) calcularTarifa({ valorCentavos: 100_00, tipo: "PIX" });
const mediaMs = (performance.now() - t0) / 10_000;
console.assert(mediaMs < 0.1, `Cálculo lento: ${mediaMs}ms`);
```

## 7. Como fechar o ciclo (protótipo → decisão)

1. Rodou o protótipo e coletou **números**.
2. Comparou com o **critério de sucesso**.
3. Registrou em **ADR** (contexto, alternativas, resultado medido, consequências).
4. Criou **fitness function** para vigiar.
5. Definiu **gatilho de revisão** (ex.: "revisar se passar de 5.000 req/s").

## 8. Erros comuns

| Erro | Efeito |
|---|---|
| Spike sem critério de sucesso | Vira opinião |
| Spike que "vira produção" sem refatorar | Dívida técnica escondida |
| Prototipar com dados reais de clientes | Risco LGPD. Use dados **fictícios** |
| Prototipar tudo | Gasto sem necessidade. Prototipe só o **risco** maior |
| Medir só o caminho feliz | Teste também falha, timeout e carga |

## Exercícios

1. Escreva a **pergunta** e o **critério de sucesso** de um spike para escolher entre fila (SQS/RabbitMQ) e chamada direta na integração com um laboratório (medtech).
2. Desenhe o **walking skeleton** de "consultar extrato" em uma fintech: quais camadas ele atravessa?
3. Implemente o exemplo de adaptador em memória e troque por outro (arquivo JSON, por exemplo) sem alterar o caso de uso.
4. Escreva uma fitness function que garanta que `domain/` não importa `express`.
5. Monte a tabela comparativa da seção 5 para o seu caso e preencha com números.

## Para memorizar

- Prototipe o **maior risco**, com **critério** e **time-box**.
- Spike se descarta; walking skeleton vira base.
- Decisão fecha com **ADR + fitness function + gatilho de revisão**.
- Dados de teste sempre **fictícios**; credenciais sempre em **variáveis de ambiente**.

Próximo: SIS-12 · ATAM e análise de trade-offs
