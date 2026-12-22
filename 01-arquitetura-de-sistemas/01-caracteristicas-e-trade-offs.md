# SIS-01 · Características de arquitetura e trade-offs

> **Resumo:** uma arquitetura boa não é a "mais moderna", é a que atende às **características** que importam para o negócio (ex.: segurança, disponibilidade). Toda escolha ganha uma característica e **perde outra**. Debater arquitetura é debater trade-offs.

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum.

## Glossário

| Termo | Em português claro |
|---|---|
| **Requisito funcional** | *O que* o sistema faz (ex.: transferir dinheiro) |
| **Característica de arquitetura** (*-ility*, atributo de qualidade) | *Como* ele precisa ser (ex.: rápido, seguro, disponível) |
| **Trade-off** | Ganhar uma coisa custa outra (ex.: mais segurança, menos velocidade) |
| **SLA / SLO** | Meta de qualidade medida (ex.: 99,95% de disponibilidade) |
| **Fitness function** | Teste automatizado que verifica se a característica continua valendo |

## 1. O que o sistema faz × como ele precisa ser

**Analogia do restaurante:** o cardápio é o requisito funcional (o que se serve). Capacidade do salão, tempo de entrega, higiene e custo são as características. Dois restaurantes com o mesmo cardápio podem ter arquiteturas totalmente diferentes: um food truck e um restaurante de hotel.

| Sistema | O que faz | Como precisa ser |
|---|---|---|
| **Fintech** (Pix) | Transferir dinheiro entre contas | Consistente (saldo nunca errado), seguro, auditável, disponível 24h |
| **Medtech** (prontuário) | Registrar atendimento e prescrição | Seguro (dado sensível, LGPD), confiável, rastreável |
| **App de delivery** | Pedir comida | Escalável em picos, rápido, tolerante a falhas |

## 2. As características mais comuns

| Característica | Pergunta-chave | Exemplo de medida |
|---|---|---|
| **Disponibilidade** | Pode ficar fora do ar? | 99,95% ao mês |
| **Desempenho** | Quão rápido responde? | p95 < 300 ms |
| **Escalabilidade** | Aguenta 10× mais usuários? | 5 mil req/s |
| **Segurança** | Quem acessa o quê? | Criptografia, controle de acesso |
| **Consistência** | Dado pode estar desatualizado? | Saldo sempre exato |
| **Manutenibilidade** | Quão fácil é mudar? | Tempo para mudar uma regra |
| **Testabilidade** | Dá para testar a regra sem infra? | Teste de unidade sem banco |
| **Auditabilidade** | Dá para saber quem fez o quê? | Log imutável de operações |
| **Custo** | Quanto custa operar? | R$/mês |

**Regra prática:** escolha **no máximo 3 a 5** características prioritárias. Quem prioriza tudo não priorizou nada.

## 3. Trade-offs (o coração do debate)

| Se você prioriza... | Costuma custar... | Exemplo |
|---|---|---|
| Consistência forte | Disponibilidade e velocidade | Saldo em banco único e transacional |
| Disponibilidade alta | Consistência imediata (consistência eventual) | Réplicas que atualizam com atraso |
| Flexibilidade (microsserviços) | Simplicidade e custo operacional | Dezenas de serviços para monitorar |
| Velocidade de entrega (MVP) | Manutenibilidade a longo prazo | Atalhos de código |
| Segurança máxima | Experiência do usuário | MFA em toda ação |

> **Lei da arquitetura:** "tudo na arquitetura é um trade-off. Se você acha que achou algo sem trade-off, ainda não o identificou."

## 4. Como escolher as características (passo a passo)

1. Liste os **objetivos de negócio** (ex.: "crescer 3× em 12 meses", "passar auditoria do Banco Central").
2. Traduza cada objetivo em característica (crescer 3× → escalabilidade).
3. Priorize (máximo 5).
4. Dê uma **medida** a cada uma (sem medida, é só opinião).
5. Registre em **ADR** (ver SIS-03) e crie **fitness functions** para vigiar.

### Exemplo: fintech de pagamentos

| Prioridade | Característica | Medida |
|---|---|---|
| 1 | Consistência | Divergência de saldo = 0 |
| 2 | Segurança | Zero acesso sem autenticação forte |
| 3 | Disponibilidade | 99,95% |
| 4 | Auditabilidade | 100% das operações com trilha |
| (não prioritária) | Custo | Aceitamos pagar mais para ter as quatro acima |

## 5. Fitness function (garantir que a característica não se perde)

```ts
// Teste automatizado que quebra o build se a característica for violada.
// Exemplo: desempenho de uma função crítica não pode passar de 50 ms.
import { performance } from "node:perf_hooks";

const inicio = performance.now();
calcularTarifa({ valorCentavos: 100_00, tipo: "PIX" });
const ms = performance.now() - inicio;

console.assert(ms < 50, `Cálculo de tarifa lento: ${ms.toFixed(1)}ms`);
```

## 6. Erros comuns

- Pedir "tudo": escalável, barato, seguro e rápido de entregar, sem aceitar perda em nada.
- Escolher tecnologia antes de definir característica ("vamos de microsserviços" sem saber por quê).
- Característica sem medida ("tem que ser rápido").

## Exercícios

1. Para uma **medtech de telemedicina**, escolha 4 características prioritárias e uma medida para cada.
2. Dê um exemplo de trade-off entre **segurança** e **experiência do usuário** em um app de banco.
3. Reescreva "o sistema precisa ser rápido e confiável" como duas características mensuráveis.
4. Explique por que um MVP de 4 semanas pode aceitar menor manutenibilidade, e o que deve ficar registrado.

## Para memorizar

- Funcional = *o quê*. Característica = *como*.
- Escolha poucas, meça todas.
- Tudo é trade-off. Anote o que você aceitou perder.

Próximo: SIS-02 · Levantar e medir as características
