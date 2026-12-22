# GES-07 · Business case e negociação

> **Resumo:** boas decisões técnicas não se aprovam sozinhas: elas precisam de **orçamento, prazo e apoio**. O **business case** traduz a proposta em dinheiro, risco e prazo para quem decide. A **negociação** transforma "não há verba" em um acordo viável. Para o Staff/Principal, essas duas habilidades vão do "a gente precisa refatorar" ao "aqui está o retorno de investir R$ X em Y".

**Tempo estimado:** 2h30 · **Pré-requisito:** nenhum (ajuda ter lido GES-02 e GES-03).

## Glossário

| Termo | Em português claro |
|---|---|
| **Business case** | Documento que justifica um investimento: problema, opções, custos, benefícios, riscos |
| **CAPEX** | Investimento inicial (compra de equipamento, desenvolvimento) |
| **OPEX** | Custo recorrente de operar (licenças, nuvem, suporte, pessoas) |
| **Benefício hard** | Ganho **mensurável em dinheiro** (custo evitado, receita) |
| **Benefício soft** | Ganho real, mas difícil de converter em dinheiro (satisfação, risco reduzido) |
| **ROI** | Retorno sobre o investimento |
| **Payback** | Tempo para recuperar o investimento |
| **VPL (NPV)** | Valor Presente Líquido: benefícios futuros trazidos a valor de hoje, menos o investimento |
| **TIR (IRR)** | Taxa interna de retorno: a taxa que zera o VPL |
| **Taxa de desconto** | Quanto "vale" o dinheiro no tempo (custo de capital, definido com o financeiro) |
| **Custo do atraso** | Quanto custa **cada mês** sem a entrega |
| **BATNA** | Sua melhor alternativa se a negociação **não** der acordo |
| **ZOPA** | Faixa em que um acordo é possível para os dois lados |
| **Âncora** | Primeiro número dito; influencia a negociação inteira |

## 1. Por que business case

**Analogia do orçamento da reforma:** ninguém aprova "reformar a cozinha" com um "ela está velha". Aprova com: "o fogão antigo gasta R$ 400,00 a mais por mês, para a reforma de R$ 12.000,00 e o ganho em 2 anos e meio". Diretoria não discute tecnologia: discute **retorno, risco e prazo**.

| O que você diz | O que a diretoria ouve |
|---|---|
| "Precisamos migrar para monolito modular" | "Mais um projeto técnico" |
| "Reduz paradas da fábrica em 50%, evitando R$ 72.000,00/ano" | "Isso resolve um problema meu" |

## 2. Estrutura de um business case

| Seção | Pergunta que responde |
|---|---|
| **1. Problema** | O que dói hoje? Quanto custa? (com dado) |
| **2. Oportunidade** | O que ganhamos resolvendo? |
| **3. Opções** | O que podemos fazer? (inclua **não fazer nada** e a opção mais barata) |
| **4. Custos** | CAPEX e OPEX, por opção |
| **5. Benefícios** | Hard e soft, com premissas |
| **6. Riscos** | O que pode dar errado, probabilidade, impacto e mitigação |
| **7. Premissas** | O que estamos supondo? (e como validar) |
| **8. Cronograma** | Marcos e entregas intermediárias |
| **9. Recomendação** | Qual opção, e por quê |
| **10. Próximo passo** | A decisão pedida, com data |

> **Sempre inclua "não fazer nada" como opção.** Ela tem custo (o problema continua) e dá o ponto de comparação.

## 3. Custos: CAPEX, OPEX e TCO

| Tipo | Exemplos |
|---|---|
| **CAPEX** | Desenvolvimento inicial, equipamentos, migração, treinamento inicial |
| **OPEX** | Nuvem, licenças, suporte, manutenção, monitoramento, tempo do time |
| **Custos escondidos** | Integração, migração de dados, retrabalho, parada durante a troca, risco de fornecedor |

**TCO** (custo total de propriedade, em 3 a 5 anos) = CAPEX + OPEX acumulado (ver GES-03).

## 4. Métricas financeiras com exemplo

### Cenário (fictício): automatizar a liberação de projetos da engenharia para o PCP

| Item | Valor |
|---|---|
| Investimento inicial (CAPEX) | R$ 240.000,00 |
| OPEX anual (suporte, nuvem) | R$ 30.000,00 |
| Benefício anual (retrabalho e paradas evitadas) | R$ 150.000,00 |
| Horizonte | 3 anos |
| Taxa de desconto (dada pelo financeiro) | 12% ao ano |

Benefício líquido anual = R$ 150.000,00 - R$ 30.000,00 = **R$ 120.000,00**.

| Métrica | Como se calcula | Resultado |
|---|---|---|
| **Payback simples** | Investimento ÷ benefício líquido anual | 240.000 ÷ 120.000 = **2 anos** |
| **ROI (3 anos)** | (benefícios líquidos totais - investimento) ÷ investimento | (360.000 - 240.000) ÷ 240.000 = **50%** |
| **VPL (12% a.a.)** | Soma de cada fluxo ÷ (1,12)^ano, menos o investimento | ≈ **R$ 48.220,00** |
| **TIR** | Taxa que zera o VPL | ≈ **23% ao ano** |

Cálculo do VPL: 120.000 ÷ 1,12 + 120.000 ÷ 1,2544 + 120.000 ÷ 1,4049 ≈ 107.143 + 95.663 + 85.414 ≈ 288.220; menos 240.000 = **48.220**.

**Leitura:** VPL positivo e TIR maior que a taxa de desconto indicam que o projeto **cria valor** nas premissas dadas.

### Cuidados (a parte que mais importa)

- O resultado é tão bom quanto as **premissas**. "Benefício de R$ 150.000,00" precisa de memória de cálculo.
- **Taxa de desconto**, tributos e depreciação: alinhe com o financeiro/contabilidade (informação geral; validar com o setor responsável).
- Não esconda custo para "fechar a conta". A confiança perdida custa mais.

## 5. Custo do atraso (cost of delay)

Quanto custa **esperar um mês**?

| Entrega | Custo do atraso por mês (hipótese) |
|---|---|
| Automação da liberação de projetos | R$ 12.500,00 (R$ 150.000,00 ÷ 12 de benefício adiado) |
| Correção de risco de segurança | Impossível converter: usar **probabilidade × impacto** |
| Compromisso regulatório com data | Multa/penalidade, validar com jurídico |

Use o custo do atraso para **priorizar** (a entrega com maior custo do atraso por esforço vem primeiro).

## 6. Análise de sensibilidade (3 cenários)

| Cenário | Benefício anual | Payback | VPL (12%, 3 anos) |
|---|---|---|---|
| **Pior** (benefício -40%) | R$ 90.000,00 | 4 anos (60.000 líquido) | **negativo** |
| **Provável** | R$ 150.000,00 | 2 anos | ≈ R$ 48.220,00 |
| **Melhor** (benefício +30%) | R$ 195.000,00 | ≈ 1,5 ano | positivo e alto |

Mostrar os três mostra **honestidade** e prepara a conversa: "o projeto só dá prejuízo se o benefício for 40% menor do que a medição atual".

## 7. Traduzir benefício técnico em dinheiro

| Benefício técnico | Como converter em R$ |
|---|---|
| **Menos incidentes** | Horas de parada × custo/hora + horas do time na correção |
| **Menos retrabalho** | Horas de retrabalho/mês × custo da hora × 12 |
| **Lead time menor** | Receita/entrega antecipada; capital parado liberado |
| **Risco evitado** | Probabilidade × impacto (valor esperado) |
| **Menos suporte manual** | Horas × custo da hora |
| **Segurança** | Probabilidade de incidente × custo de um incidente (multa, parada, reputação) |

### Exemplo: fábrica parada (hipótese a validar com o PCP)

| Dado | Valor |
|---|---|
| Custo de uma hora de linha parada | R$ 8.000,00 |
| Incidentes/ano por falha de integração | 6 |
| Duração média | 3 horas |
| Custo anual | 6 × 3 × R$ 8.000,00 = **R$ 144.000,00** |
| Redução esperada com a solução (50%) | **R$ 72.000,00/ano** de benefício |

## 8. Planilha-modelo (copie)

| Linha | Ano 0 | Ano 1 | Ano 2 | Ano 3 | Total |
|---|---|---|---|---|---|
| CAPEX | (240.000,00) | | | | (240.000,00) |
| OPEX | | (30.000,00) | (30.000,00) | (30.000,00) | (90.000,00) |
| Benefício hard | | 150.000,00 | 150.000,00 | 150.000,00 | 450.000,00 |
| **Fluxo líquido** | (240.000,00) | 120.000,00 | 120.000,00 | 120.000,00 | 120.000,00 |
| Fator de desconto (12%) | 1,000 | 0,893 | 0,797 | 0,712 | |
| **Valor presente** | (240.000,00) | 107.142,86 | 95.663,27 | 85.413,63 | **48.219,76** |

Adicione colunas para **cenários** e uma aba de **premissas** com fonte de cada número.

## 9. Negociação: princípios (método Harvard)

| Princípio | Em prática |
|---|---|
| **Separe pessoas do problema** | Seja duro com o problema, gentil com a pessoa |
| **Foque em interesses, não em posições** | Posição: "quero 3 devs". Interesse: "entregar PCP antes da parada de fim de ano" |
| **Crie opções de ganho mútuo** | Escopo reduzido, entrega por etapas, mudança de prazo |
| **Use critérios objetivos** | Benchmarks, dados históricos, contratos |
| **Conheça seu BATNA** | O que você faz se não houver acordo? |

**Analogia da feira:** quem sabe o preço de três bancas (BATNA) negocia com calma. Quem só conhece uma, aceita qualquer preço.

### ZOPA

Seu mínimo aceitável e o máximo do outro lado definem a faixa de acordo. Se não há sobreposição, **mude o pacote** (prazo, escopo, forma de pagamento), não só o preço.

## 10. Preparação

| Etapa | Perguntas |
|---|---|
| **Interesses deles** | O que o diretor financeiro teme? E o de operações? |
| **Seus interesses** | O que é inegociável? O que é flexível? |
| **BATNA** | Plano B (e o dele) |
| **Dados** | Números que sustentam seu pedido |
| **Concessões** | O que você pode dar em troca de algo |
| **Pessoa decisora** | Quem decide de fato? Quem influencia? |

## 11. Negociar o triângulo: escopo × prazo × custo × qualidade

| Alavanca | Cedendo | Risco |
|---|---|---|
| **Escopo** | Entrega menor primeiro (MVP) | Funcionalidade que o negócio considera essencial |
| **Prazo** | Mais tempo, menos custo | Custo do atraso |
| **Custo** | Mais verba, mais gente | Lei de Brooks: mais gente nem sempre acelera |
| **Qualidade** | Cortar testes/segurança | **Evite**: vira dívida que cobra juros |

**Regra do Staff:** qualidade e segurança **não são moeda de troca**; escopo e prazo são.

## 12. Situações comuns

### Com a diretoria

- Chegue com **uma recomendação** e **duas alternativas**, não com um catálogo.
- Fale de **risco, retorno e prazo**.
- Dê **opções de investimento escalonado** ("começamos com R$ 80.000,00 e decidimos o restante em 90 dias").

### Com fornecedores (ERP, SaaS, nuvem)

| Ponto | Cuidado |
|---|---|
| **Preço e reajuste** | Tetos de reajuste, índices (validar com financeiro/jurídico) |
| **SLA** | Meta, medição, **créditos** por descumprimento |
| **Saída** | Exportação de dados, portabilidade, prazo de encerramento (evitar *lock-in*) |
| **Suporte** | Horário compatível com a operação (turnos) |
| **Segurança e LGPD** | Cláusulas de dados pessoais; **valide com jurídico/DPO** |
| **Alternativas** | Tenha ao menos 2 cotações (seu BATNA) |

### Com times pares

- Negocie **contratos de integração** (formato, prazo de resposta, versionamento).
- Troque **favores explícitos**: "eu entrego a API até dia X, você aprova o formato até dia Y".

## 13. Técnicas e armadilhas

| Tema | Como lidar |
|---|---|
| **Âncora** | Quem diz primeiro o número influencia. Prepare-se; se o outro ancorar baixo, **reancore** com dados |
| **Urgência falsa** | "Preciso de resposta hoje" → "Qual a consequência real de decidirmos na sexta?" |
| **"Não tem verba"** | "Qual é o orçamento disponível? Posso ajustar escopo para caber?" |
| **Objeção de custo** | Troque custo por **custo do atraso** e **risco** |
| **Silêncio** | Não preencha com concessões; deixe a pessoa pensar |
| **"Bom policial/mau policial"** | Reconheça e volte aos critérios objetivos |
| **Pressão por prazo irreal** | Mostre o **cone de incerteza** e ofereça entrega por etapas (GES-04) |

## 14. Exemplo: negociar orçamento de infraestrutura

**Situação:** você precisa de R$ 60.000,00/ano para observabilidade e backup testado; a diretoria quer cortar 50%.

| Etapa | Fala |
|---|---|
| **Interesse** | "O objetivo é não parar a produção por mais de 1 hora e conseguir restaurar dados em 4 horas." |
| **Dado** | "Hoje, cada hora parada custa cerca de R$ 8.000,00; tivemos 6 incidentes de 3 horas no último ano." |
| **Opção A** | R$ 60.000,00: cobre monitoramento, alertas, backup com teste mensal. |
| **Opção B** | R$ 40.000,00: monitoramento e backup, **sem** teste automatizado; risco de restaurar mal. |
| **Opção C** | R$ 30.000,00 em duas fases: monitoramento agora, backup testado em 6 meses. |
| **Recomendação** | "A opção A tem payback de ~5 meses nos números atuais; a C é o mínimo que não aceito reduzir." |
| **Pedido** | "Podemos decidir até sexta (DD/MM/AAAA)?" |

## 15. Exemplo: adiar uma funcionalidade para pagar dívida técnica

| Etapa | Fala |
|---|---|
| **Problema** | "Toda mudança na integração comercial↔PCP leva 3× o tempo normal." |
| **Interesse do negócio** | "Entregar a regra de comissão nova até março." |
| **Proposta** | "Faço a regra nova em duas entregas: a parte de maior valor em março; em paralelo, 3 semanas na camada de integração, que reduz o tempo das próximas mudanças pela metade." |
| **Alternativa** | "Se precisar de tudo em março, entregamos, mas com risco X e dívida registrada (TD-01) para pagar em abril." |
| **Critério** | "Medimos o lead time das duas próximas mudanças." |

## 16. Script de conversa (copie e adapte)

1. **Abra com o objetivo comum:** "Queremos [objetivo do negócio], certo?"
2. **Mostre o problema com número:** "Hoje [dado]."
3. **Apresente opções:** "Vejo três caminhos: A, B e C."
4. **Recomende:** "Eu recomendo B, porque [critério]."
5. **Explique o trade-off:** "O que perdemos é [X]; o que ganhamos é [Y]."
6. **Peça a decisão:** "Podemos fechar até [data]?"
7. **Registre:** e-mail resumindo a decisão e o ADR (SIS-03).

## 17. Template de business case de 2 páginas

```markdown
# Business case: <título> (DD/MM/AAAA)
Autor: <nome> · Patrocinador: <nome/cargo> · Decisão pedida até: DD/MM/AAAA

## 1. Resumo executivo (5 linhas)
Problema, solução recomendada, investimento, retorno, prazo.

## 2. Problema (com números)
- Hoje: <dado, fonte>
- Custo do problema: R$ <valor> por <período>

## 3. Opções
| Opção | Descrição | CAPEX | OPEX/ano | Prazo |
|---|---|---|---|---|
| 0. Não fazer nada | | | | |
| A. | | | | |
| B. | | | | |

## 4. Benefícios (hard e soft) e memória de cálculo
## 5. Indicadores: payback, ROI, VPL (taxa X%), TIR
## 6. Cenários: pior / provável / melhor
## 7. Riscos e mitigação (probabilidade × impacto)
## 8. Premissas e como validá-las (protótipo, piloto)
## 9. Cronograma com marcos e entregas intermediárias
## 10. Recomendação e próximo passo
```

## Erros comuns

- Falar de tecnologia, não de **dinheiro, risco e prazo**.
- Business case sem a opção "não fazer nada".
- Premissa otimista sem fonte; uma única estimativa sem cenários.
- Negociar **posições** ("quero 3 devs") em vez de **interesses**.
- Ceder qualidade e segurança como moeda de troca.
- Esquecer de **registrar** o que foi acordado.

## Exercícios

1. Monte um business case de 1 página para um projeto que você defenderia, com 3 opções e dados.
2. Calcule payback, ROI (3 anos) e VPL (taxa de 10%) para: investimento R$ 100.000,00; benefício líquido de R$ 50.000,00 por ano durante 3 anos.
3. Converta em R$ um benefício técnico seu (menos incidentes, retrabalho ou lead time), com memória de cálculo.
4. Escreva seu BATNA e três interesses da pessoa com quem negociará um orçamento.
5. Ensaie (com um colega) o script da seção 16 para pedir tempo de refatoração.

## Para memorizar

- Diretoria compra **retorno, risco e prazo**, não tecnologia.
- Sempre inclua **não fazer nada**, três cenários e premissas com fonte.
- Interesses, BATNA e critérios objetivos; qualidade e segurança não se negociam.
- Escalone o investimento: decisões menores e reversíveis passam mais fácil.
- Taxa de desconto e tributos: alinhe com o financeiro/contabilidade.

## Aplicação ao cenário industrial (hipótese)

- Os argumentos mais fortes no fluxo comercial → engenharia → PCP → logística são **custo de linha parada**, **retrabalho por erro de projeto** e **prazo de entrega ao cliente**; todos exigem dados do PCP e da produção (a validar).
- A decisão **monolito modular × microsserviços** (SIS-05, SIS-28) rende um business case com **TCO** de 3 anos e opções de custo operacional.
- Para o sistema comercial pronto, a opção "integrar" tende a ter payback mais curto que "reescrever" (a validar).
- Negocie **entregas por etapas** (walking skeleton → módulos) para liberar verba conforme os marcos.
- Hipótese a validar: o custo de uma hora de fábrica parada e a taxa de desconto adotada pelo financeiro.

Próximo: GES-08 · Apresentações executivas e influência estratégica
