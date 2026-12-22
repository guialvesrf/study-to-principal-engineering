# GES-02 · Comunicação, design docs e RFCs

> **Resumo:** arquitetura que não é comunicada não existe. Seu trabalho é transformar decisões técnicas em **documentos curtos, claros e discutíveis**, e traduzir características de arquitetura em **risco, custo e prazo** para quem decide o orçamento. Quem escreve bem conduz a conversa.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-01 e SIS-03).

## Glossário

| Termo | Em português claro |
|---|---|
| **Design doc** | Documento que descreve **como** uma solução será construída e por quê |
| **RFC (Request for Comments)** | Proposta aberta para receber críticas antes de decidir |
| **ADR** | Registro curto da decisão final (ver SIS-03) |
| **Stakeholder** | Quem é afetado ou decide sobre o projeto (diretoria, áreas, usuários) |
| **HiPPO** | *Highest Paid Person's Opinion*: a opinião de quem manda pesa mais que os dados |
| **Escrita assíncrona** | Comunicar por texto, sem exigir reunião ao vivo |
| **One-pager** | Resumo de uma página para decisão executiva |
| **Trade-off** | Ganhar algo custa outra coisa (ver SIS-01) |

## 1. Por que escrever (e não só falar)

**Analogia da planta do prédio:** ninguém constrói só descrevendo o prédio em uma reunião. A planta obriga a pensar, permite revisão e vira referência.

| Falar | Escrever |
|---|---|
| Rápido, mas some | Lento, mas **permanece** |
| Quem fala mais alto domina | Todos têm a mesma chance de contribuir |
| Difícil de revisar | Dá para comentar linha a linha |
| Esquece-se o porquê | O **contexto** fica registrado |

**Efeito colateral bom:** escrever força você a descobrir que não entendeu algo. Melhor descobrir no texto do que em produção.

## 2. Qual documento usar

| Documento | Quando | Tamanho |
|---|---|---|
| **ADR** | Registrar uma decisão já tomada | 1 página |
| **RFC / Design doc** | Propor algo grande e coletar crítica | 3 a 8 páginas |
| **One-pager** | Pedir decisão a executivos | 1 página |
| **Diagrama + texto** | Explicar fluxo entre sistemas | 1 a 2 páginas |
| **Post-mortem** | Aprender com um incidente | 2 a 3 páginas |

## 3. Template de Design Doc / RFC (copie e use)

```markdown
# RFC-NNN: <título curto e específico>

- Autor: <nome>
- Data: DD/MM/AAAA
- Status: Rascunho | Em revisão | Aprovada | Rejeitada
- Revisores: <áreas e pessoas>
- Prazo para comentários: DD/MM/AAAA

## 1. Resumo (3 a 5 linhas)
O problema, a proposta e o resultado esperado, em linguagem simples.

## 2. Contexto e problema
- O que acontece hoje (com números, se houver).
- Quem sofre com isso e quanto custa.
- Por que agora.

## 3. Objetivos e não objetivos
- Objetivos: o que precisa ser verdade ao final.
- Não objetivos: o que **não** vamos resolver neste documento.

## 4. Características de arquitetura prioritárias
| Característica | Medida | Meta |
|---|---|---|
| Disponibilidade | % mensal | 99,5% |
| Consistência | divergência de dados | 0 |

## 5. Proposta
Descrição da solução, com diagrama (C4 nível 1 e 2).
Fluxos principais, contratos de dados, componentes e responsabilidades.

## 6. Alternativas consideradas
| Alternativa | Prós | Contras | Por que (não) escolhida |
|---|---|---|---|
| A: <proposta> | | | |
| B: <alternativa simples> | | | |
| C: não fazer nada | | | |

## 7. Trade-offs e riscos
- O que ganhamos e o que aceitamos perder.
- Riscos (probabilidade × impacto) e mitigação.

## 8. Plano de entrega
Marcos, equipe, dependências, fatias verticais (MVP primeiro).

## 9. Como validamos
Critérios de sucesso, protótipo ou teste, métricas e **gatilho de revisão**.

## 10. Custos
Esforço, infraestrutura, licenças, custo de manutenção (ver GES-03).

## 11. Questões em aberto
Perguntas que ainda precisam de resposta (e quem responde).

## 12. Apêndice
Glossário, referências, dados de apoio.
```

**Dica:** escreva primeiro as seções **1, 2, 3 e 6**. Se elas estiverem sólidas, o resto flui.

## 4. Como escrever para quem não é técnico

**Analogia do mecânico honesto:** ele não explica "o conjunto do eixo de comando", ele diz "se não trocar agora, o carro pode parar na estrada e a conta fica três vezes maior".

| Em vez de... | Escreva... |
|---|---|
| "Vamos desacoplar com mensageria assíncrona" | "Se o sistema de PCP cair, os pedidos continuam sendo recebidos e são processados quando ele voltar" |
| "Precisamos de alta disponibilidade" | "O sistema pode ficar fora do ar no máximo 4 horas por mês. Hoje já ficou 10" |
| "Há dívida técnica no módulo X" | "Cada nova regra de comissão leva 3 semanas em vez de 3 dias" |
| "Idempotência" | "Se o mesmo pedido chegar duas vezes, ele só é criado uma vez" |

Regras de ouro:
1. **Comece pela conclusão** (pirâmide invertida): decisão e recomendação nas 3 primeiras linhas.
2. **Uma ideia por parágrafo.**
3. **Números em contexto:** "R$ 12 mil por mês" fala mais que "custo alto".
4. **Defina cada sigla** na primeira vez.
5. **Use exemplos do dia a dia** da fábrica ("pedido", "ordem de produção", "romaneio").

## 5. Traduzir característica de arquitetura em risco, custo e prazo

Diretoria entende **dinheiro, risco e tempo**. A sua tradução:

| Característica | Pergunta para o negócio | Tradução |
|---|---|---|
| **Disponibilidade** | "Quanto custa uma hora parado?" | Linha parada = R$ por hora; 99,5% permite ~3,6 h fora por mês |
| **Consistência** | "O que acontece se dois sistemas discordarem?" | Pedido produzido errado = retrabalho e material perdido |
| **Escalabilidade** | "Quanto vamos crescer em 2 anos?" | Dobrar pedidos sem dobrar a equipe |
| **Manutenibilidade** | "Quanto tempo leva mudar uma regra?" | Prazo para atender nova exigência comercial |
| **Segurança** | "Que dado é sensível?" | Exposição de dados de clientes = risco legal e de imagem (validar com o jurídico) |
| **Desempenho** | "Quem espera, e quanto custa?" | Vendedor esperando 20 s para consultar preço perde venda |

**Fórmula:** *"Se não fizermos X, o risco é Y, com impacto estimado de Z, e a correção custa W."*

## 6. One-pager para decisão executiva

```markdown
# Decisão: <título em uma linha>

**Recomendação:** <o que fazer, em uma frase>
**Decisão necessária até:** DD/MM/AAAA   **Quem decide:** <nome/cargo>

## Problema (2 linhas)
<situação atual e custo>

## Opções
| | Opção A (recomendada) | Opção B | Não fazer |
|---|---|---|---|
| Custo (R$) | | | |
| Prazo | | | |
| Risco principal | | | |
| O que aceitamos perder | | | |

## Por que recomendo a A (3 linhas)
<motivos com números>

## Próximos passos
1. <passo, responsável, data>
```

## 7. Apresentando trade-offs (sem parecer indeciso)

1. Diga **qual característica** está priorizando e por quê.
2. Mostre **2 ou 3 opções reais** (inclusive a mais simples).
3. Para cada uma: o que ganha, o que perde.
4. **Dê uma recomendação.** Apresentar só opções devolve o problema para o outro.
5. Diga o que muda a recomendação ("se o volume passar de X, revisamos").

> **Frase útil:** "Recomendo A porque prioriza consistência, que é o que mais custa errar. O preço é um prazo 3 semanas maior. Se o prazo for crítico, a B é a alternativa, aceitando mais retrabalho."

## 8. Reuniões de decisão

| Antes | Durante | Depois |
|---|---|---|
| Envie o documento **2 dias antes** | Comece com 5 min de resumo, não leitura do doc | Envie a decisão por escrito em até 24 h |
| Defina quem decide | Registre objeções e responda uma a uma | Crie ou atualize o ADR |
| Pergunte o que cada área precisa | Feche com "decidido / adiado / precisa de dados" | Marque revisão se houver gatilho |

**Modelo de pauta (30 min):** 5 min contexto · 10 min proposta · 10 min perguntas e objeções · 5 min decisão e responsáveis.

## 9. Discordar com dados (sem briga)

| Postura fraca | Postura forte |
|---|---|
| "Isso não vai funcionar" | "Qual critério mostraria que funciona? Eu testaria assim." |
| "Eu acho melhor microsserviços" | "Qual problema microsserviços resolvem aqui que o monolito modular não resolve?" |
| Discutir tecnologia | Discutir **características e medidas** |
| Ganhar o debate | **Descobrir o que seria verdade** se eu estivesse errado |

Método: **concorde no objetivo, discorde no meio, proponha um teste.** Exemplo: *"Concordamos que precisamos de alta disponibilidade. Discordo que precisa ser distribuído. Posso medir o monolito sob a carga prevista até sexta?"*

## 10. Lidando com HiPPO e opiniões fortes

| Situação | O que fazer |
|---|---|
| Executivo decide por preferência | Pergunte pelo **objetivo** por trás; traduza em risco e custo; ofereça o piloto barato |
| Colega apaixonado por uma tecnologia | Peça o **problema**, não a solução; compare com os mesmos critérios |
| Discussão circular | Escreva a decisão em um ADR com "o que mudaria minha opinião" |
| Opinião sem dado | "Que dado nos faria mudar de ideia?" e combine como obtê-lo |

Dica: **separe pessoas de ideias.** Critique o desenho, nunca a pessoa. Reconheça o que é bom na proposta alheia antes de apontar riscos.

## 11. Escrita assíncrona (boas práticas)

- Título que diz o que se pede: "Decisão até 10/01: banco do sistema de PCP".
- Primeira linha: **o que preciso de você e até quando.**
- Links para o contexto, em vez de repetir.
- Um assunto por mensagem.
- Use tabelas e listas curtas; evite parágrafos de 10 linhas.
- Mensagens longas em chat viram documento (links permanentes).

## 12. Storytelling com números

Estrutura simples: **situação → problema → impacto → proposta → resultado esperado.**

Exemplo (fictício): *"Hoje, validar um pedido entre comercial e engenharia leva 2 dias por troca de e-mails. Em 100 pedidos por mês, são cerca de 200 dias-pessoa de espera. A proposta automatiza a validação e reduz para 2 horas, com custo único de 6 semanas de desenvolvimento."*

Regras: use **um número forte** por ideia; mostre a **fonte e a incerteza** ("estimativa; medir no piloto"); prefira comparação ("antes × depois").

## 13. Como pedir feedback (e receber bem)

1. Seja específico: "Os riscos da seção 7 estão completos? Falta alguma dependência?"
2. Defina prazo e quem revisa.
3. Peça **crítica**, não aprovação: "Onde isso pode quebrar?"
4. Agradeça e responda a cada comentário (aceito / recusado + motivo).
5. Registre mudanças no próprio documento.

## Erros comuns

| Erro | Efeito |
|---|---|
| Documento enorme sem resumo | Ninguém lê |
| Só uma opção apresentada | Parece decisão já tomada |
| Jargão para a diretoria | Perde a confiança e a decisão |
| Sem recomendação | Devolve o problema ao decisor |
| Sem "não objetivos" | Escopo cresce sem controle |
| Usar dados internos ou de pessoas em exemplos públicos | Risco de confidencialidade e de LGPD |

## Exercícios

1. Reescreva "precisamos migrar para uma arquitetura orientada a eventos" em duas frases para um diretor industrial.
2. Preencha as seções 1, 2, 3 e 6 de um RFC para "integrar o sistema comercial ao de engenharia".
3. Monte um one-pager para a decisão "monolito modular × microsserviços" do conjunto de sistemas internos, com custo e prazo estimados (mesmo aproximados, marcando a incerteza).
4. Escolha uma opinião forte que você ouviu e escreva 3 perguntas que a transformam em hipótese testável.
5. Peça feedback sobre um documento seu a duas áreas diferentes e compare os comentários.

## Para memorizar

- Escreva para decidir, não para impressionar.
- Conclusão primeiro; números em contexto; sempre uma recomendação.
- Traduza característica em **risco, custo e prazo**.
- Discorde propondo um teste, não um debate.

Próximo: GES-03
