# OPS-10 · Observabilidade e confiabilidade

> **Resumo:** em produção você não vê o sistema, você vê **sinais** dele. Observabilidade é ter sinais suficientes (logs, métricas, traces) para responder "o que está acontecendo e por quê?" sem mexer no código. Confiabilidade é transformar essa visão em **metas** (SLO), **alertas úteis** e **aprendizado** com incidentes.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-02 sobre medir -ilities e OPS-03).

## Glossário

| Termo | Em português claro |
|---|---|
| **Log** | Registro de um evento ("o pedido 123 falhou") |
| **Métrica** | Número medido ao longo do tempo (requisições/s, % de CPU) |
| **Trace** | O caminho de **uma** requisição passando por vários sistemas |
| **Span** | Um trecho dentro do trace (ex.: a consulta ao banco) |
| **Observabilidade** | Capacidade de entender o estado interno pelos sinais externos |
| **SLI** | Indicador medido (ex.: % de requisições bem-sucedidas) |
| **SLO** | Meta para o SLI (ex.: 99,9% em 30 dias) |
| **SLA** | Compromisso contratual com consequência (multa, crédito) |
| **Orçamento de erro** | Quanto de falha o SLO permite |
| **MTTR** | Tempo médio para restaurar |
| **Runbook** | Passo a passo para tratar um problema conhecido |
| **Postmortem** | Análise do incidente, sem culpados, para aprender |

## 1. Monitoramento × observabilidade

**Analogia do carro:** o painel com luz de "óleo baixo" é **monitoramento** (você sabia que podia falhar). Quando o carro faz um barulho estranho e o mecânico consegue descobrir a causa conectando um scanner, isso é **observabilidade** (investigar o que você **não** previu).

Em sistemas simples, monitoramento básico basta. Quanto mais sistemas conversando (comercial → engenharia → PCP → expedição), mais você precisa de observabilidade para achar **onde** a ordem travou.

## 2. Os três pilares

| Pilar | Responde | Exemplo | Custo |
|---|---|---|---|
| **Logs** | "O que aconteceu?" | `ordem 4521 rejeitada: material sem estoque` | Alto em volume |
| **Métricas** | "Quanto? Com que tendência?" | `ordens_rejeitadas_total` por hora | Baixo |
| **Traces** | "Onde a requisição gastou tempo?" | Pedido: API 40 ms → engenharia 800 ms → PCP 90 ms | Médio |

Use em conjunto: a **métrica** avisa, o **trace** localiza, o **log** explica.

## 3. Logs estruturados e correlação

Log em texto livre é difícil de pesquisar. Use **JSON** com campos fixos e um **identificador de correlação** (request-id) que acompanha a requisição por todos os sistemas.

```ts
// logger.ts: log estruturado em JSON com request-id de correlação.
// Nunca registre dados pessoais completos (CPF, telefone, endereço), segredos ou tokens.
type Nivel = "debug" | "info" | "warn" | "error";

export function registrar(
  nivel: Nivel,
  mensagem: string,
  contexto: Record<string, unknown> = {},
) {
  // Uma linha JSON por evento: fácil de coletar, filtrar e agregar.
  console.log(
    JSON.stringify({
      ts: new Date().toISOString(),       // data/hora em ISO 8601
      nivel,
      servico: "pcp-api",
      mensagem,
      ...contexto,                        // ex.: requestId, ordemId, duracaoMs
    }),
  );
}

// Uso: o requestId vem do cabeçalho X-Request-Id (ou é gerado na entrada).
registrar("error", "Falha ao reservar material", {
  requestId: "b7f3-...",                  // o mesmo id aparece nos outros sistemas
  ordemId: "OP-4521",
  motivo: "estoque_insuficiente",
});
```

Regras:
- **Propague o `X-Request-Id`** (ou o cabeçalho `traceparent` do OpenTelemetry) entre sistemas.
- **Níveis coerentes:** `error` só para o que exige ação; `warn` para anomalia tolerada; `info` para eventos de negócio relevantes.
- **Mascare dados pessoais** (ex.: `***.456.789-**`) e **nunca** registre senhas, tokens ou dados de cartão.
- Defina **retenção** de logs (ex.: 30 a 90 dias) para custo e LGPD.

## 4. Golden signals (o que medir primeiro)

| Sinal | Pergunta | Exemplo |
|---|---|---|
| **Latência** | Quanto demora? (use percentis p95/p99, não média) | p95 do cálculo de roteiro < 800 ms |
| **Tráfego** | Quanta demanda? | Requisições/s, pedidos/hora |
| **Erros** | Quanto falha? | % de respostas 5xx e de ordens rejeitadas |
| **Saturação** | Quão cheio está? | CPU, memória, disco, conexões do banco, tamanho da fila |

**Por que percentis?** A média esconde o sofrimento: se 95 pedidos levam 1 s e 5 levam 30 s, a média parece boa, mas 5% dos usuários estão sofrendo.

Métricas de **negócio** também contam: ordens de produção criadas/hora, tempo entre "pedido aprovado" e "ordem liberada", etiquetas impressas, transferências concluídas.

## 5. SLI, SLO e orçamento de erro

```
SLI  = % de requisições bem-sucedidas e rápidas        (o que medimos)
SLO  = 99,9% em 30 dias                                (a meta)
Orçamento de erro = 100% - 99,9% = 0,1%                (quanto pode falhar)
```

Em 30 dias (43.200 minutos), 0,1% = **cerca de 43 minutos** de falha permitida.

| SLO | Indisponibilidade permitida por mês (aprox.) |
|---|---|
| 99% | 7 h 12 min |
| 99,5% | 3 h 36 min |
| 99,9% | 43 min |
| 99,99% | 4 min 19 s |

Como usar:
1. Escolha poucos SLIs que **o usuário percebe** (ex.: "gerar ordem de produção funciona e em < 2 s").
2. Defina o SLO **junto com o negócio**, considerando custo (cada "9" a mais custa muito).
3. Acompanhe o **consumo do orçamento**. Orçamento sobrando → pode arriscar e entregar mais rápido. Esgotado → foco em estabilidade.

> 100% é um alvo errado: é caro, impossível e trava a evolução.

## 6. Alertas úteis × ruído

**Analogia do alarme de incêndio:** se ele toca toda hora por causa de torrada, ninguém reage quando houver fogo.

| Bom alerta | Mau alerta |
|---|---|
| Baseado em **sintoma** que afeta o usuário (erro alto, latência alta, fila crescendo) | Baseado em **causa** isolada (CPU em 85% por 1 minuto) |
| **Acionável**: há algo a fazer agora | "Só informar" |
| Tem **runbook** linkado | Ninguém sabe o que fazer |
| Severidade clara | Tudo "crítico" |

Níveis sugeridos:
- **Página (acordar alguém):** usuários impactados agora, SLO em risco.
- **Ticket (resolver no horário comercial):** disco a 80%, certificado vencendo em 15 dias.
- **Dashboard (só observar):** tendências.

Se um alerta é ignorado repetidamente, **conserte ou apague**.

## 7. Health checks

| Tipo | Pergunta | Uso |
|---|---|---|
| **Liveness** | O processo está vivo? | O orquestrador reinicia se falhar |
| **Readiness** | Pode receber tráfego? (banco ok, cache ok) | O balanceador tira da rotação |
| **Dependências** | O provedor/serviço externo responde? | Alerta, não reinício |

```ts
// Endpoint de saúde simples: não faça lógica pesada aqui.
app.get("/saude", async (_req, res) => {
  const bancoOk = await verificarBanco();          // ex.: SELECT 1
  res.status(bancoOk ? 200 : 503).json({ banco: bancoOk });
});
```

## 8. Dashboards

Um bom dashboard conta uma história em 5 segundos.
- **Topo:** os golden signals e o SLO (verde/amarelo/vermelho).
- **Meio:** negócio (ordens/hora, filas).
- **Baixo:** recursos (CPU, memória, disco, banco).
- Um dashboard **por serviço** e um **visão geral do fluxo** ponta a ponta.
- Evite 40 gráficos: se ninguém olha, não existe.

## 9. On-call e gestão de incidentes

### On-call (plantão) saudável
- Escala com **rodízio**, mais de uma pessoa e **compensação** definida.
- Alertas **acionáveis** e runbooks.
- Passagem de turno com contexto.
- Em empresa com um só time pequeno, defina o que é **crítico** (para a produção parar) e o que **espera** até a manhã.

### Ciclo de um incidente

| Fase | O que fazer |
|---|---|
| **Detectar** | Alerta ou relato do usuário |
| **Classificar** | Severidade (SEV1 para produção parada, SEV2 degradado, SEV3 menor) |
| **Coordenar** | Um **comandante do incidente** e canal único de comunicação |
| **Mitigar** | **Primeiro estancar** (rollback, desligar flag, desviar tráfego), depois investigar |
| **Comunicar** | Atualizações regulares ao negócio/usuários |
| **Aprender** | Postmortem |

### Template de postmortem sem culpa

```markdown
# Postmortem: <título> (DD/MM/AAAA)

- Severidade: SEV_
- Duração: início HH:MM, fim HH:MM (total X min)
- Impacto: quem/quantos foram afetados e o que deixou de funcionar

## Linha do tempo
- HH:MM detecção ...
- HH:MM ação ...
- HH:MM restauração ...

## Causa raiz (e fatores contribuintes)
O que permitiu que isso acontecesse? (processo, ferramenta, teste ausente)

## O que funcionou
## O que não funcionou
## Ações (com responsável e prazo)
| Ação | Responsável | Prazo |
```

Princípio: **sem culpa**. Pergunte "por que o sistema permitiu o erro?", não "quem errou?". Pessoas que temem punição escondem problemas.

## 10. Runbooks

Documento curto, **testado**, com: sintoma, como confirmar, passos de mitigação, quem acionar, como verificar a recuperação.

Exemplo de título: "Fila de ordens de produção parada". Corpo: verificar se o consumidor está vivo (`systemctl status`), checar logs filtrando por `requestId`, reiniciar com procedimento seguro, validar que o tamanho da fila está caindo.

## 11. Teste de caos (conceito)

Provocar falhas **controladas** para descobrir fragilidades antes que o acaso o faça. Exemplos: derrubar uma instância, simular banco lento, cortar a internet da fábrica por 10 minutos.

Comece pequeno: em **homologação**, com horário combinado, com hipótese ("o app mobile continua registrando pedidos offline") e plano de retorno. Só depois considere produção.

## 12. Ferramentas (conceitos, não receitas)

| Função | Ferramentas comuns |
|---|---|
| **Instrumentação padrão** | **OpenTelemetry** (padrão aberto para logs, métricas e traces) |
| **Métricas** | Prometheus (coleta), Grafana (visualização) |
| **Logs** | Loki, Elasticsearch/OpenSearch |
| **Traces** | Tempo, Jaeger |
| **Alertas** | Alertmanager, Grafana Alerting |
| **Tudo-em-um (SaaS)** | Datadog, New Relic, Grafana Cloud, serviços nativos da cloud |

Decisão típica: time pequeno → **SaaS ou serviço da cloud** (menos manutenção). Custos de volume de logs e métricas crescem rápido (veja FinOps em OPS-02). Instrumente com **OpenTelemetry** para poder trocar de ferramenta sem reescrever.

## Erros comuns

| Erro | Efeito |
|---|---|
| Só monitorar CPU/RAM | Não vê o que o usuário sente |
| Média no lugar de percentil | Esconde a lentidão |
| Alerta para tudo | Fadiga e alertas ignorados |
| Logs com dados pessoais ou senhas | Vazamento e problema LGPD |
| Sem `request-id` | Impossível seguir uma ordem entre sistemas |
| SLO de 100% | Nenhuma mudança é possível |
| Postmortem que procura culpado | Erros passam a ser escondidos |
| Runbook nunca testado | Falha na hora do incidente |

## Exercícios

1. Defina 3 SLIs e SLOs para o sistema de PCP. Quanto vale o orçamento de erro em minutos por mês?
2. Reescreva este alerta ruim ("CPU > 80%") como um alerta baseado em sintoma, com runbook.
3. Para o fluxo comercial → engenharia → PCP → expedição, descreva como um `request-id` ajudaria a descobrir onde uma ordem travou.
4. Escreva um postmortem fictício de uma fintech que debitou duas vezes em uma transferência.
5. Liste 5 métricas de negócio do chão de fábrica que fariam sentido em um dashboard.

## Para memorizar

- Logs explicam, métricas avisam, traces localizam.
- Meça os **golden signals** e use **percentis**.
- SLO é negociado com o negócio; **orçamento de erro** orienta o ritmo.
- Alerta bom = sintoma + acionável + runbook.
- Mitigue primeiro, investigue depois; postmortem **sem culpa**.
- Instrumente com padrão aberto (OpenTelemetry).

Próximo: OPS-11 · OpenTelemetry e telemetria
