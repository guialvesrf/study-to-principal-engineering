# SIS-03 · ADR (Architecture Decision Record)

> **Resumo:** ADR é um documento curto que registra **uma decisão técnica, o porquê e o que foi aceito perder**. Serve para o time não redescobrir, daqui a 1 ano, "por que fizemos assim?".

**Tempo estimado:** 1h · **Pré-requisito:** nenhum (ajuda ter lido SIS-01).

## Glossário

| Termo | Em português claro |
|---|---|
| **ADR** | Registro de uma decisão de arquitetura |
| **Contexto** | A situação e as pressões que levaram à decisão |
| **Decisão** | O que foi escolhido |
| **Consequências** | O que se ganha **e** o que se perde |
| **Status** | Proposta, Aceita, Rejeitada, Substituída (por outro ADR) |

## 1. Por que ADR?

**Analogia do diário de bordo:** o capitão anota por que mudou a rota (tempestade, falta de combustível). Quem assume depois entende e não "corrige" a rota sem saber o motivo.

Problemas que o ADR resolve:
- Decisões perdidas em chats, reuniões e na cabeça de quem saiu do time.
- Discussões repetidas ("por que não usamos X?").
- Onboarding lento.
- Decisão tomada sem registrar as alternativas descartadas.

## 2. O que merece um ADR

| Merece ADR | Não precisa |
|---|---|
| Escolha de banco de dados | Nome de variável |
| Monolito × microsserviços | Biblioteca de formatação de data |
| Estilo de autenticação | Ajuste de CSS |
| Estratégia de integração com provedor de pagamento | Correção de bug simples |

**Teste rápido:** "se eu precisasse reverter, custaria dias/semanas?" Se sim, ADR.

## 3. Modelo (copie e use)

```markdown
# ADR-NNN: <título curto no imperativo>

- Data: DD/MM/AAAA
- Status: Proposta | Aceita | Rejeitada | Substituída por ADR-XXX
- Decisores: <nomes/papéis>

## Contexto
O problema, as restrições e as características de arquitetura em jogo.

## Decisão
O que vamos fazer, em uma ou duas frases.

## Alternativas consideradas
1. <Alternativa A>: prós / contras
2. <Alternativa B>: prós / contras

## Consequências
- (+) o que ganhamos
- (-) o que aceitamos perder
- (!) riscos e como mitigar

## Como validamos
Métrica ou teste que mostra se a decisão está funcionando (fitness function).
```

## 4. Exemplo completo (fintech)

```markdown
# ADR-007: Usar PostgreSQL com transações para o ledger de contas

- Data: 21/12/2026
- Status: Aceita
- Decisores: Tech lead, arquiteto, produto

## Contexto
O saldo das contas nunca pode divergir (característica prioritária: consistência).
Volume atual: 200 transferências/s, previsto 1.000/s em 12 meses.

## Decisão
Usar PostgreSQL com transações ACID e bloqueio por linha para atualizar saldos.

## Alternativas consideradas
1. NoSQL com consistência eventual: escala melhor, mas permite divergência temporária. Rejeitada.
2. Event sourcing completo: auditoria excelente, custo e curva de aprendizado altos agora.

## Consequências
- (+) Consistência forte e auditoria simples.
- (-) Escala vertical primeiro; particionar será necessário acima de ~5.000/s.
- (!) Risco de contenção em contas muito movimentadas. Monitorar tempo de lock.

## Como validamos
Teste de carga de 1.000 transferências/s com divergência de saldo = 0.
```

## 5. Boas práticas

- **Curto:** 1 página. Se passar disso, divida.
- **Imutável:** não edite um ADR aceito. Crie outro e marque o antigo como *Substituída*.
- **Versionado** junto do código (`docs/adr/0007-...md`).
- **Registre as alternativas rejeitadas** e o motivo. É a parte mais valiosa.
- **Sempre escreva o lado negativo** (o que você aceitou perder).

## 6. Erros comuns

| Erro | Efeito |
|---|---|
| ADR só com a decisão, sem contexto | Ninguém entende o motivo depois |
| Sem consequências negativas | Parece propaganda, não decisão |
| ADR escrito meses depois | Memória distorcida |
| Editar ADR antigo | Perde o histórico |

## Exercícios

1. Escreva um ADR para: "medtech vai armazenar exames (imagens grandes) em storage de objetos em vez de no banco".
2. Pegue uma decisão que você já tomou no trabalho e liste 2 alternativas que descartou. Se não lembra o motivo, já viu o valor do ADR.
3. Transforme este texto em ADR: "usamos fila porque o provedor de SMS cai às vezes".
4. Qual seria a "fitness function" do ADR-007 acima?

## Para memorizar

- ADR = decisão + contexto + alternativas + consequências (inclusive as ruins).
- Um ADR por decisão, imutável, versionado com o código.

Próximo: SIS-04 · Estilos arquiteturais (a ordem entre áreas está no 00-LEIA-ME-trilha.md)
