# SIS-02 · Levantar e medir as características (-ilities)

> **Resumo:** característica de arquitetura sem número é opinião. Este estudo ensina a **perguntar** aos stakeholders, transformar as respostas em **cenários mensuráveis**, priorizá-los (utility tree) e acompanhá-los com **SLI/SLO**. É a base para qualquer escolha de estilo, banco ou nuvem.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-01 (características e trade-offs).

## Glossário

| Termo | Em português claro |
|---|---|
| **Stakeholder** | Quem tem interesse no sistema: operação, comercial, TI, jurídico, cliente |
| **Cenário de qualidade** | Frase estruturada que descreve uma característica de forma testável |
| **Utility tree** | Árvore que quebra "qualidade" em cenários e os prioriza |
| **SLI** | *Indicador*: o que se mede (ex.: % de requisições com sucesso) |
| **SLO** | *Objetivo*: a meta do indicador (ex.: 99,9% em 30 dias) |
| **SLA** | *Acordo*: SLO com consequência contratual (multa, crédito) |
| **Orçamento de erro** | O quanto de falha o SLO permite (100% − SLO) |
| **Percentil (p95, p99)** | Valor abaixo do qual ficam 95% (ou 99%) das medições |
| **Throughput** | Quantidade de trabalho por tempo (req/s, pedidos/hora) |
| **RPO** | Quanto de **dado** posso perder (ex.: no máximo 5 min) |
| **RTO** | Quanto **tempo** posso ficar fora (ex.: voltar em 1 h) |

## 1. Por que levantar com método

**Analogia do médico:** ninguém prescreve antes de perguntar "onde dói, desde quando, quanto?". Arquiteto que escolhe microsserviços sem perguntar "qual falha custa mais?" está prescrevendo no escuro.

Sem levantamento ocorre o clássico: o time discute tecnologia por semanas e ninguém sabe que o requisito real era "não parar a linha de produção por mais de 10 minutos".

## 2. Perguntas para os stakeholders

Não pergunte "quer que seja rápido?" (todos dizem sim). Pergunte **o impacto**.

| Característica | Pergunta que revela o requisito |
|---|---|
| Disponibilidade | "Se o sistema cair às 14h de uma terça, o que para? Quanto custa por hora?" |
| Desempenho | "Qual ação o usuário faz centenas de vezes por dia? Quanto tempo é aceitável?" |
| Escalabilidade | "Quantos usuários/pedidos hoje? E em 12 e 36 meses?" |
| Consistência | "Pode dois setores verem números diferentes por 1 minuto? E por 1 hora?" |
| Segurança | "Que dado seria um desastre vazar? Quem NÃO pode ver o quê?" |
| Auditabilidade | "Já foi preciso provar quem alterou algo? A quem?" |
| Recuperação | "Se perder o dia de hoje, o que acontece? Dá para redigitar?" |
| Manutenibilidade | "Com que frequência as regras mudam? Quem muda?" |
| Operação | "Quem atende às 3h da manhã? Tem time de plantão?" |
| Custo | "Qual orçamento mensal de infraestrutura é aceitável?" |

**Dica:** converse com **quem opera** (chão de fábrica, atendimento), não só com quem pede. A operação conhece as falhas reais.

## 3. Cenário de qualidade (formato testável)

Seis partes. Se faltar alguma, o cenário vira slogan.

| Parte | Pergunta | Exemplo |
|---|---|---|
| **Fonte** | Quem/o quê gera o evento? | Vendedor no app |
| **Estímulo** | O que acontece? | Envia um pedido |
| **Ambiente** | Em que condição? | Pico (200 pedidos/min), rede 4G |
| **Artefato** | Qual parte do sistema? | API de pedidos |
| **Resposta** | O que o sistema faz? | Confirma e persiste o pedido |
| **Medida** | Quanto/quão rápido? | p95 < 800 ms, 0 pedidos perdidos |

**Frase pronta:** "Quando [fonte] [estímulo] em [ambiente], [artefato] [resposta], medido por [medida]."

### Exemplo industrial (ERP / produção)

> Quando o **PCP** libera uma ordem de produção em **horário de pico** (50 ordens/min), o **módulo de ordens** grava a ordem e a envia à fila de expedição, com **p95 < 2 s** e **zero ordens perdidas** mesmo se a expedição estiver fora do ar por até 30 min.

### Exemplo fintech

> Quando o **cliente** envia um Pix **com a conta de destino em outro banco lento**, o **serviço de transferência** responde **"em processamento"** em **< 1 s** e garante **débito único** (idempotência), medido por **0 débitos duplicados em 1 milhão de transações**.

## 4. Utility tree (priorizar)

Quebre a qualidade em cenários e dê **duas notas**: **importância para o negócio** (A/M/B) e **dificuldade técnica** (A/M/B). O que for **A/A** guia a arquitetura.

```
Utilidade do sistema
├── Disponibilidade
│   ├── Linha não pára se a nuvem cair por 30 min        (Neg: A, Téc: A)  ← driver
│   └── Janela de manutenção noturna sem impacto          (Neg: M, Téc: B)
├── Desempenho
│   └── Tela de consulta de ordens < 1 s (p95)            (Neg: M, Téc: M)
├── Consistência
│   └── Estoque nunca negativo                            (Neg: A, Téc: M)  ← driver
└── Segurança
    └── Só engenharia vê projetos de clientes             (Neg: A, Téc: B)
```

**Regra:** no máximo 3 a 5 *drivers* (A/A ou A/M). Eles decidem o estilo arquitetural (ver SIS-04).

## 5. SLI, SLO e SLA

**Analogia do pão de queijo:** SLI é o peso medido de cada pão; SLO é "95% pesam entre 28 e 32 g"; SLA é "se menos de 90% atenderem, devolvo o dinheiro".

| Característica | SLI (o que medir) | SLO (meta) |
|---|---|---|
| Disponibilidade | Requisições com sucesso ÷ total | 99,9% em 30 dias |
| Latência | p95 do tempo de resposta | < 500 ms |
| Frescor do dado | Idade da última sincronização | < 5 min |
| Durabilidade | Arquivos recuperáveis ÷ total | 99,999999% |

### Quanto vale cada "nove" (disponibilidade em 30 dias)

| SLO | Indisponibilidade permitida / mês | Observação |
|---|---|---|
| 99% | ~7 h 12 min | Sistema interno não crítico |
| 99,9% | ~43 min | Padrão para sistemas de negócio |
| 99,95% | ~21 min | Fintech, operação contínua |
| 99,99% | ~4 min | Exige redundância e automação; custo alto |

**Orçamento de erro:** com SLO de 99,9% você "gasta" até 43 min/mês. Se acabou, **congele mudanças arriscadas** e invista em estabilidade.

## 6. Como medir (sem se enganar)

### Média mente, percentil conta

```ts
// Calcula percentis a partir de uma lista de latências (ms).
function percentil(valores: number[], p: number): number {
  const ordenado = [...valores].sort((a, b) => a - b);
  const idx = Math.min(ordenado.length - 1, Math.ceil((p / 100) * ordenado.length) - 1);
  return ordenado[idx];
}

const latencias = [120, 130, 125, 140, 135, 128, 132, 4000]; // um outlier
const media = latencias.reduce((a, b) => a + b, 0) / latencias.length; // ~601 (engana)
console.log({ media, p50: percentil(latencias, 50), p95: percentil(latencias, 95) });
```

Se 1 em cada 100 usuários espera 4 s, o **p99** mostra; a média esconde.

### Outras medidas

| Medida | Como obter |
|---|---|
| **Throughput** | Contagem por janela (req/s, ordens/h) no log ou métrica |
| **Pico × média** | Dimensione para o **pico** (ex.: fechamento de mês), não a média |
| **RPO** | Intervalo entre backups/replicações. Backup diário → RPO de até 24 h |
| **RTO** | Tempo medido em **simulação de recuperação** (teste de restauração) |
| **Taxa de erro** | Respostas 5xx ÷ total |
| **Saturação** | CPU, memória, conexões de banco, fila acumulada |

**RPO/RTO não se declara, se testa:** faça um exercício de restauração e cronometre.

## 7. Planilha-modelo de levantamento

Use este modelo (uma linha por cenário). Pode ser planilha ou tabela no Notion.

| ID | Característica | Cenário (fonte→estímulo→resposta) | Medida | Meta | Prioridade (Neg/Téc) | Dono | Como validar |
|---|---|---|---|---|---|---|---|
| Q-01 | Disponibilidade | Falha da internet na fábrica | Tempo de operação offline | ≥ 4 h | A/A | Operações | Teste desligando o link |
| Q-02 | Desempenho | Consulta de ordens | p95 | < 1 s | M/M | Produto | Teste de carga |
| Q-03 | Consistência | Reserva de estoque | Divergência | 0 | A/M | PCP | Teste de concorrência |
| Q-04 | Recuperação | Perda do servidor | RPO / RTO | 5 min / 1 h | A/M | TI | Simulação semestral |

Preencha com o **dono do negócio**, não só com TI. Meta aprovada por quem sofre se falhar.

## 8. Do levantamento à decisão

1. Levante cenários com stakeholders (seção 2).
2. Escreva-os no formato de 6 partes (seção 3).
3. Priorize na utility tree e fique com 3 a 5 *drivers* (seção 4).
4. Derive SLOs mensuráveis (seção 5).
5. Use os drivers para escolher estilo (SIS-04), banco (SIS-06) e infraestrutura.
6. Registre em ADR (SIS-03) e vigie com fitness functions (SIS-11).

## Erros comuns

| Erro | Efeito |
|---|---|
| "Tem que ser rápido" sem número | Discussão eterna, nunca se sabe se atingiu |
| Medir só a média | Esconde a experiência ruim dos 5% |
| SLO de 99,99% "porque sim" | Custo de redundância sem necessidade real |
| Levantar só com TI | Requisitos reais (operação, jurídico) ficam de fora |
| RPO/RTO nunca testados | No incidente real, a meta é fantasia |
| Priorizar tudo como "alta" | Sem driver, sem arquitetura orientada |

## Exercícios

1. Escreva 3 cenários de qualidade (formato de 6 partes) para um **app de vendedores** que opera com sinal ruim em campo.
2. Monte a utility tree de um **sistema de PCP** e marque os drivers A/A.
3. Calcule quanto de indisponibilidade um SLO de 99,95% permite em 30 dias. E em um ano?
4. Dados `[80, 90, 85, 95, 100, 3000]` ms, calcule média e p95. Qual reflete melhor o usuário?
5. Defina RPO e RTO para o banco de uma **medtech** de prontuário e diga como você validaria cada um.

## Para memorizar

- Pergunte pelo **impacto** da falha, não "se quer".
- Cenário = fonte, estímulo, ambiente, artefato, resposta, **medida**.
- Poucos *drivers* guiam a arquitetura.
- SLI mede, SLO promete, SLA cobra. Orçamento de erro regula o risco.
- Percentil > média. RPO/RTO só valem se testados.

Próximo: SIS-03
