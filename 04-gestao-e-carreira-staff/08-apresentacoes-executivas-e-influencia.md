# GES-08 · Apresentações executivas e influência estratégica

> **Resumo:** o Staff/Principal Engineer influencia pessoas **sem ter autoridade formal sobre elas**. Isso acontece por **confiança, clareza e evidência**: saber a quem convencer, comunicar a decisão começando pela resposta, traduzir o técnico em impacto para o negócio e apresentar com estrutura, números honestos e preparo. Este estudo fecha a trilha com a habilidade que transforma conhecimento técnico em **decisões aprovadas**.

**Tempo estimado:** 2h30 · **Pré-requisito:** nenhum (ajuda ter lido GES-01, GES-02 e GES-07).

## Glossário

| Termo | Em português claro |
|---|---|
| **Influência sem autoridade** | Mover decisões pelo respeito, dados e relacionamento, não pelo cargo |
| **Stakeholder** | Quem é afetado pela decisão ou pode afetá-la |
| **Patrocinador (sponsor)** | Pessoa com poder que apoia e protege sua iniciativa |
| **Coalizão** | Grupo de apoio construído **antes** da reunião de decisão |
| **Pirâmide de Minto** | Estrutura de comunicação: **resposta primeiro**, argumentos depois |
| **SCQA** | Situação, Complicação, Pergunta, Resposta: roteiro narrativo |
| **HiPPO** | *Highest Paid Person's Opinion*: a opinião de quem manda pesa mais que os dados |
| **One-pager** | Resumo de uma página para decisão |
| **Decision log** | Registro cronológico de decisões e justificativas |
| **Demo** | Demonstração de protótipo funcionando |

## 1. Influência sem autoridade

**Analogia do guia de montanha:** ele não manda no grupo, mas todos o seguem porque **conhece o caminho, é honesto sobre os riscos e já provou ser confiável** em trilhas anteriores.

### Pilares

| Pilar | Como construir |
|---|---|
| **Credibilidade técnica** | Decisões bem fundamentadas, protótipos, ADRs claros (SIS-03, SIS-11) |
| **Confiabilidade** | Cumprir o que promete; admitir "não sei" e voltar com a resposta |
| **Relacionamento** | Conhecer as pessoas e suas pressões; ouvir primeiro |
| **Clareza** | Ideias simples, escritas e faladas |
| **Generosidade** | Ajudar sem esperar retorno; dar crédito publicamente |

### Construir confiança em 5 hábitos

1. **Escute antes de propor:** 1:1s curtos com quem será afetado.
2. **Entregue pequenas vitórias** visíveis cedo.
3. **Compartilhe o crédito:** "isso saiu da ideia do time de PCP".
4. **Seja previsível:** avise cedo sobre riscos e atrasos.
5. **Documente e compartilhe o raciocínio**, não só a conclusão.

## 2. Mapa de stakeholders (poder × interesse)

| Quadrante | Poder | Interesse | Estratégia |
|---|---|---|---|
| **Gerenciar de perto** | Alto | Alto | Envolva desde o início; pré-reuniões individuais |
| **Manter satisfeito** | Alto | Baixo | Resumos curtos; evite surpresas |
| **Manter informado** | Baixo | Alto | Atualizações regulares; ouça feedback |
| **Monitorar** | Baixo | Baixo | Comunicação mínima |

### Exemplo (hipótese): decisão da arquitetura do fluxo industrial

| Stakeholder | Poder | Interesse | O que importa para eles |
|---|---|---|---|
| Diretoria/dono | Alto | Médio | Custo, prazo, risco de parada |
| Gerente de produção/PCP | Alto | Alto | Não parar a fábrica; facilidade de uso |
| Engenharia | Médio | Alto | Fluxo de projetos, arquivos CAD |
| Comercial/vendedores | Médio | Alto | App rápido, comissão correta |
| TI/infraestrutura | Médio | Alto | Operação, segurança, backup |
| Financeiro | Alto | Médio | Orçamento, TCO |

## 3. Coalizões e patrocinadores

**Regra:** **ninguém deve ser surpreendido em reunião de decisão.** O trabalho real acontece **antes**.

| Passo | Ação |
|---|---|
| 1 | Liste quem decide e quem influencia a decisão |
| 2 | Converse **individualmente**, entendendo preocupações |
| 3 | Ajuste a proposta com o que ouviu (e diga que ajustou) |
| 4 | Peça **apoio explícito** de 1 ou 2 pessoas-chave |
| 5 | Na reunião, apresente **como proposta construída com o grupo** |

**Patrocinador:** alguém com poder que defende sua iniciativa em salas onde você não está. Para escolher: quem **ganha com o resultado** e **confia em você**? Mantenha-o informado, nunca o surpreenda.

## 4. Comunicar decisões para o negócio

### Pirâmide de Minto: resposta primeiro

```
Resposta: "Recomendo construir o novo fluxo como monolito modular."
├── Argumento 1: menor custo operacional para o time atual
├── Argumento 2: consistência entre pedido, projeto e produção
└── Argumento 3: caminho aberto para separar módulos se crescer
```

| Evite | Prefira |
|---|---|
| Contar a história cronológica até a conclusão | **Conclusão no primeiro minuto**, depois os porquês |
| Detalhes técnicos como argumento | Impacto em **risco, custo, prazo, cliente** |
| "Acho que..." | "Os dados indicam... e recomendo..." |

### Tradução técnico → impacto (e daí?)

Para cada afirmação técnica, pergunte **"e daí?"** até chegar em impacto de negócio.

| Técnico | E daí? | Impacto de negócio |
|---|---|---|
| "Vamos usar uma fila entre comercial e PCP" | Se o PCP cair, os pedidos não se perdem | **Nenhum pedido perdido** durante instabilidades |
| "Precisamos de backup testado" | Sabemos restaurar em 4 h | **Parada máxima de 4 h** em vez de dias |
| "Banco por serviço aumenta a complexidade" | Mais custo de operação e consistência difícil | **Mais caro e mais lento para o time atual** |

## 5. Estrutura de apresentação executiva

### SCQA

| Etapa | Pergunta | Exemplo |
|---|---|---|
| **Situação** | O que todos já concordam? | "Estamos criando o fluxo único do pedido à expedição." |
| **Complicação** | O que mudou ou está em risco? | "Hoje os sistemas não conversam, e há retrabalho e risco de erro de produção." |
| **Pergunta** | O que precisamos decidir? | "Que arquitetura entrega isso com segurança, no prazo e com o time atual?" |
| **Resposta** | Sua recomendação | "Monolito modular, integrando o comercial existente." |

### Regras de ouro

| Regra | Como |
|---|---|
| **Uma mensagem por slide** | Se tem duas, são dois slides |
| **Título como conclusão** | "Monolito modular reduz custo em 40%" (não "Arquitetura") |
| **Gráficos honestos** | Eixo começa em zero quando se compara tamanho; legenda clara; sem 3D |
| **Poucas palavras** | O slide apoia, **você** explica |
| **Apêndice** | Detalhes técnicos ficam **atrás**, prontos para perguntas |
| **Tempo** | **10 minutos de fala, 3 slides principais + apêndice**; resto é conversa |

### Estrutura mínima (10 minutos)

| Slide | Conteúdo |
|---|---|
| **1. Decisão e recomendação** | O que decidimos hoje; resposta e pedido |
| **2. Por quê** | 3 razões com números |
| **3. Riscos, custo e próximos passos** | O que pode dar errado, quanto custa, o que acontece depois |
| **Apêndice** | Opções descartadas, diagramas (SIS-09), protótipo, memória de cálculo |

## 6. One-pager de decisão executiva (template)

```markdown
# Decisão: <título> · Data: DD/MM/AAAA · Autor: <nome>

**Decisão pedida:** <uma frase> · **Prazo para decidir:** DD/MM/AAAA

**Recomendação:** <opção> porque <1 frase com o motivo principal>

| Opção | Custo (R$) | Prazo | Risco principal |
|---|---|---|---|
| A (recomendada) | | | |
| B | | | |
| Não fazer nada | | | |

**Por que A:** 1) <argumento com número>  2) ...  3) ...
**O que perdemos ao escolher A:** <trade-off honesto>
**Riscos e mitigação:** <2 ou 3 linhas>
**Próximos passos:** <o que acontece nos próximos 30 dias>
**Como saberemos que funcionou:** <métrica e gatilho de revisão>
```

## 7. Perguntas difíceis

| Situação | Como responder |
|---|---|
| **Pergunta que você não sabe** | "Não sei agora. Vou confirmar e respondo até [data]." (nunca invente) |
| **Pergunta hostil** | Agradeça, reformule a pergunta de forma neutra, responda com dado |
| **"Por que não [alternativa]?"** | Mostre que **considerou** (apêndice) e o critério de descarte |
| **"Quanto custa?"** | Dê a faixa, a premissa e o nível de incerteza |
| **"E se der errado?"** | Plano B, gatilho de reversão, perda máxima |
| **Pergunta fora de escopo** | "Boa pergunta, vamos tratar depois para não perder o foco" |
| **Pedido de certeza** | "Tenho confiança alta em X, média em Y. Aqui está como reduzimos a incerteza." |

## 8. Desacordo e HiPPO

**HiPPO:** quando a opinião do mais sênior vence a evidência.

| Tática | Como |
|---|---|
| **Pré-reunião** | Converse antes, em particular, com o decisor |
| **Pergunte pelos critérios** | "Que resultado você espera que aconteça?" Os critérios dele podem diferir dos seus |
| **Traga dados e protótipo** | Evidência concreta reduz o peso da opinião |
| **Reduza o risco da decisão** | "Podemos testar por 4 semanas e decidir com dados?" |
| **Discorde com respeito** | "Entendo o ponto. Minha preocupação é X, o risco é Y. O que acha de Z?" |
| **Registre** | Se for decidido contra sua recomendação, registre **riscos aceitos** e quem os aceitou (decision log) |
| **Siga a decisão** | "Discordar e se comprometer": execute com lealdade, depois de ouvido |

## 9. Demo de protótipo

Um protótipo funcionando vale mais que 30 slides.

| Boas práticas |
|---|
| Mostre **o fluxo ponta a ponta**, não telas soltas (ex.: pedido → validação → PCP → expedição) |
| Use **dados fictícios** (nunca clientes reais) |
| Ensaie; tenha **plano B** (vídeo gravado se a rede falhar) |
| Limite a **3 a 5 minutos** |
| Conecte à decisão: "isto prova que a integração funciona em [X] segundos" |

## 10. Storytelling com números

| Técnica | Exemplo |
|---|---|
| **Comparação** | "R$ 144.000,00 de perda por ano equivale a 18 horas de linha parada" |
| **Antes e depois** | "Liberar um projeto: de 2 dias para 20 minutos" |
| **Um número âncora** | Escolha **um** número-chave e repita |
| **Exemplo concreto** | O caso de um pedido real (anonimizado) que sofreu retrabalho |
| **Honestidade com incerteza** | Faixas em vez de falsa precisão |

## 11. Apresentar risco e incerteza sem alarmismo

| Em vez de | Diga |
|---|---|
| "Pode dar tudo errado" | "O principal risco é X, probabilidade média, impacto alto; mitigamos com Y" |
| "Não sabemos" | "Hoje temos 60% de confiança neste prazo; após o protótipo teremos 85%" |
| "Isso é perigoso" | "Se acontecer, a perda máxima estimada é R$ Z; o gatilho de alerta é W" |

Use sempre o trio **risco, probabilidade/impacto, mitigação**; ofereça **o que você fará** a respeito.

## 12. Comunicação por escrito

### E-mail executivo (modelo)

```
Assunto: Decisão necessária até DD/MM: arquitetura do fluxo de produção

Resumo: recomendo [opção], com custo de R$ X e prazo de Y.
Preciso da sua decisão até [data] para [consequência de atrasar].

Por quê: 1) ... 2) ... 3) ...
O que perdemos: ...
Risco principal e mitigação: ...
Anexo: one-pager e detalhamento técnico.
```

### Status report semanal (5 linhas)

| Campo | Conteúdo |
|---|---|
| **Estado** | Verde/Amarelo/Vermelho (com critério) |
| **Feito** | 2 ou 3 entregas |
| **Próximo** | 2 ou 3 itens |
| **Riscos/bloqueios** | O que precisa de ajuda |
| **Decisões pendentes** | Quem decide, até quando |

### Decision log

| Data | Decisão | Decisor | Alternativas | Motivo | Riscos aceitos | Revisão |
|---|---|---|---|---|---|---|
| DD/MM/AAAA | Monolito modular | Diretoria + TI | Microsserviços | Time pequeno, consistência | Escala futura | DD/MM/AAAA |

## 13. Exemplo completo: levar à diretoria a decisão monolito modular × microsserviços

**Contexto (hipótese):** sistemas internos para comercial, engenharia 2D/3D, PCP e logística.

| # | Slide (título = conclusão) | O que está no slide | O que você diz |
|---|---|---|---|
| **1** | **Recomendo monolito modular integrado ao comercial atual** | A recomendação, o pedido ("aprovar até DD/MM") e o investimento estimado em faixa | "Peço a decisão de hoje; explico em 10 minutos por que é a opção de menor risco para o nosso time." |
| **2** | **Duas razões: risco de parada e custo de operar** | Gráfico simples: custo de operação em 3 anos por opção; ícones de risco | "Microsserviços exigem mais infraestrutura e gente. Com o time atual, isso aumenta o risco de parada, que custa R$ 8.000,00 por hora (dado a validar)." |
| **3** | **Mantém a consistência entre pedido, projeto e produção** | Diagrama simples (SIS-09): fluxo pedido → validação → PCP → expedição | "Um banco transacional evita divergência entre o que foi vendido e o que foi produzido." |
| **4** | **Riscos controlados e caminho para crescer** | Tabela: 3 riscos, mitigação, gatilhos para separar módulos (SIS-05) | "Se um módulo precisar escalar sozinho, o desenho permite separá-lo depois, sem reescrever tudo." |
| **5** | **Próximos 90 dias e como saberemos que funcionou** | Marcos (protótipo, piloto, produção), métricas (lead time, incidentes) e o pedido | "Em 30 dias mostro o protótipo do fluxo completo; decidimos a próxima fase com dados." |

**Apêndice:** opções descartadas, TCO em 3 anos (GES-03, GES-07), ATAM resumido (SIS-12), plano de protótipo (SIS-11), plano de backup/DR (OPS-14), mapa de stakeholders.

## 14. Preparação

| Etapa | Ação |
|---|---|
| **Antes** | Pré-reunião com os decisores-chave; ajuste a proposta; envie o one-pager 24 h antes |
| **Ensaio** | Fale em voz alta; cronometre; grave-se |
| **Perguntas** | Liste 10 perguntas difíceis e responda por escrito |
| **Plano B** | Slides em PDF, vídeo da demo, resumo impresso |
| **Depois** | Resumo por e-mail em 24 h com **decisão, responsáveis e prazos**; atualize o decision log e o ADR |

### Checklist pré-reunião

- [ ] A recomendação está no primeiro slide
- [ ] Cada slide tem uma mensagem e título-conclusão
- [ ] Números têm fonte e premissa
- [ ] Opção "não fazer nada" e riscos estão visíveis
- [ ] Os decisores-chave foram consultados antes
- [ ] Apêndice pronto; respostas às 10 perguntas difíceis escritas
- [ ] Pedido claro: **o que decidir e até quando**
- [ ] Dados fictícios na demo; nada pessoal nos exemplos

## Erros comuns

- Começar pelo contexto histórico em vez da **recomendação**.
- Slides repletos de texto técnico.
- Chegar sem ter conversado com os decisores (surpresa em reunião).
- Defender uma tecnologia, não um **resultado de negócio**.
- Fingir certeza; inventar resposta que não sabe.
- Sair da reunião sem **decisão registrada** e responsáveis.
- Tratar o desacordo como derrota pessoal.

## Exercícios

1. **Ensaio de 3 minutos (grave-se):** apresente a recomendação "monolito modular" a uma diretoria fictícia usando SCQA. Escute e anote 3 pontos de melhoria.
2. Reescreva 5 afirmações técnicas suas no formato "técnico → e daí? → impacto de negócio".
3. Monte o mapa de stakeholders de uma decisão atual sua e defina a estratégia para cada quadrante.
4. Preencha o one-pager de decisão para um tema real, em uma página.
5. Escreva as 10 perguntas mais difíceis que a diretoria poderia fazer e responda por escrito, com "não sei" onde for o caso.

## Plano de 90 dias em influência

| Período | Foco | Ações |
|---|---|---|
| **Dias 1-30** | **Escutar e mapear** | 1:1s de 20 min com 8 pessoas-chave; mapa de stakeholders; descobrir as 3 maiores dores de cada área |
| **Dias 31-60** | **Mostrar valor** | Entregar uma pequena vitória (protótipo, ADR, diagrama que resolve uma dúvida); publicar um decision log |
| **Dias 61-90** | **Liderar uma decisão** | Conduzir uma decisão real do início ao fim: coalizão, one-pager, apresentação, registro; pedir feedback e ajustar |
| **Contínuo** | **Hábito** | Escrever 1 texto curto por mês (RFC, aprendizado); mentorar 1 pessoa; revisar sua rede de apoio |

## Para memorizar

- Influência vem de **confiança, clareza e evidência**, não de cargo.
- **Resposta primeiro**; traduza técnico em impacto ("e daí?").
- Reuniões de decisão não têm surpresas: **pré-reuniões e coalizões**.
- 10 minutos, 3 slides, apêndice; título é a conclusão.
- Admita "não sei"; registre decisões e riscos aceitos.
- Discorde com dados e respeito; depois, **comprometa-se** com a decisão.

## Aplicação ao cenário industrial (hipótese)

- Para o fluxo comercial → engenharia 2D/3D → PCP → logística, **PCP e produção** costumam ser os stakeholders de maior poder e interesse; ganhe-os cedo, com um protótipo mostrando o pedido atravessando o fluxo.
- Traduza as características de arquitetura (SIS-01/02) em **horas de linha parada, retrabalho e prazo de entrega**, que são a linguagem da fábrica e da diretoria.
- Leve a decisão monolito × distribuído (SIS-05, SIS-28) na estrutura da seção 13, com **TCO** e **business case** (GES-07) no apêndice.
- Registre a decisão em **ADR** e no **decision log**, e proponha o **fórum quinzenal** do GES-06 para os próximos temas.
- Hipótese a validar: quem é o decisor final e quem é o patrocinador natural da iniciativa na Comber?

Próximo: este é o último estudo da trilha — volte ao índice 00-LEIA-ME-trilha.md
