# GES-01 · Carreira técnica: de dev a Staff / Principal Engineer

> **Resumo:** existe uma trilha de carreira **sem gestão de pessoas** (IC, *individual contributor*) que vai de pleno a sênior, Staff e Principal. A diferença entre os níveis não é "saber mais código": é **escopo, ambiguidade e influência**. Quem cresce nessa trilha escreve decisões, alinha pessoas e resolve problemas que ninguém sabe nomear, sem ter subordinados.

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum.

## Glossário

| Termo | Em português claro |
|---|---|
| **IC (Individual Contributor)** | Profissional técnico que cresce sem gerenciar pessoas |
| **Staff Engineer** | Nível acima de sênior: resolve problemas que cruzam times e orienta decisões técnicas |
| **Principal Engineer** | Nível acima de Staff: influencia a empresa inteira ou o negócio |
| **Escopo** | O tamanho da área em que suas decisões valem (uma tarefa, um time, vários times, a empresa) |
| **Ambiguidade** | Quão mal definido está o problema que você recebe |
| **Influência sem autoridade** | Conseguir que pessoas sigam uma direção sem poder mandar |
| **Glue work** | Trabalho invisível que mantém o time funcionando (alinhar, documentar, onboarding) |
| **Brag document** | Registro pessoal das suas entregas e impactos, para avaliações |
| **Sponsor** | Pessoa sênior que **defende você** em salas onde você não está |
| **RFC / ADR** | Documentos de proposta e de decisão técnica (ver SIS-03 e GES-02) |

## 1. Duas trilhas, o mesmo prestígio

**Analogia do hospital:** há o diretor clínico (gestão) e o cirurgião-chefe (especialista). Os dois são seniores, só que um cuida de pessoas e processos e o outro cuida das decisões mais difíceis da especialidade. Nenhum é "promoção" do outro.

| | Trilha de gestão | Trilha IC (técnica) |
|---|---|---|
| Foco | Pessoas, entrega, orçamento | Decisões técnicas, qualidade, direção |
| Poder | Formal (hierarquia) | Informal (credibilidade e influência) |
| Entregável típico | Time saudável e metas cumpridas | Decisões bem tomadas e sistemas que duram |
| Dia a dia | Reuniões 1:1, contratação, planejamento | Documentos, revisões, protótipos, alinhamentos |

**Ponto de atenção:** em empresas pequenas ou industriais, a trilha IC pode **não estar formalizada**. Nesse caso, você precisa construir o papel na prática e conversar com RH e liderança sobre cargos e critérios. Isso é uma conversa com o setor responsável, não algo que você decide sozinho.

## 2. O que muda a cada nível (escopo e impacto)

| Nível | Escopo | Ambiguidade | Como é medido |
|---|---|---|---|
| **Pleno** | Uma tarefa ou funcionalidade | Baixa: o "o quê" vem pronto | Entrega com qualidade |
| **Sênior** | Um sistema ou time | Média: você refina o "como" | Entrega previsível e eleva o time |
| **Staff** | Vários times ou sistemas | Alta: você descobre o "o quê" | Decisões que destravam vários times |
| **Principal** | A empresa / o negócio | Muito alta: ninguém sabe o problema | Direção técnica de longo prazo |

> **Regra:** subir de nível = **resolver problemas maiores e mais ambíguos**, não escrever mais código. Muitas vezes o maior resultado de um Staff é **código que nunca precisou ser escrito**.

## 3. Arquétipos de Staff (Will Larson)

Staff não é uma coisa só. Os quatro papéis mais citados:

| Arquétipo | O que faz | Quando faz sentido |
|---|---|---|
| **Tech Lead** | Guia um time: direção técnica, qualidade, alinhamento | Time grande ou projeto crítico |
| **Architect** | Responsável por direção e qualidade de uma área técnica; fala com negócio e times | Vários sistemas que precisam conversar (seu caso) |
| **Solver** | Resolve problemas difíceis e ambíguos, e depois passa adiante | Crises, áreas sem dono |
| **Right Hand** | Extensão de um executivo, com visão ampla | Empresas com liderança sobrecarregada |

No seu contexto (vários sistemas internos que precisam se integrar), o arquétipo mais próximo é **Architect**.

## 4. O que Staff faz no dia a dia (na prática)

| Atividade | Exemplo no contexto industrial |
|---|---|
| Escrever propostas | RFC: "Como o sistema comercial valida pedido com a engenharia" |
| Registrar decisões | ADR: "PCP consome eventos do comercial por fila" |
| Revisar desenhos | Ler design doc de outro time e apontar riscos |
| Fazer protótipos | Spike: "o sistema de engenharia exporta lista de materiais por API?" |
| Alinhar áreas | Reunião curta entre comercial, engenharia e PCP para fechar um contrato de dados |
| Orientar pessoas | Mentoria técnica, pairing, revisões de código educativas |
| Dizer "não" ou "ainda não" | Barrar microsserviços sem necessidade |
| Escrever pouco código | O suficiente para manter credibilidade e validar ideias |

**Tempo típico de um Staff:** muito mais **escrevendo e conversando** do que programando.

## 5. Como ser notado sem ser gestor

Credibilidade vem de **fatos observáveis**. Estratégias de baixo risco:

1. **Escreva.** Um documento bom circula e fala por você. Comece por um ADR pequeno de uma decisão já tomada.
2. **Resolva um problema que dói em mais de um time.** Exemplo: padronizar o identificador de cliente entre sistemas.
3. **Faça perguntas boas** em reuniões ("qual característica estamos priorizando?").
4. **Entregue um piloto pequeno** que prove uma ideia, em vez de debater por semanas.
5. **Torne o trabalho dos outros mais fácil:** templates, guias, exemplos.
6. **Seja confiável:** prazos honestos e avisos antecipados de riscos.
7. **Ensine:** uma apresentação interna de 30 minutos vale mais do que 10 mensagens de chat.

## 6. Brag document (seu registro de impacto)

Mantenha um arquivo simples e atualize toda semana. Modelo:

```markdown
# Brag document: 2026

## Q4/2026
- DD/MM/AAAA · Escrevi o ADR-003 (monolito modular para o piloto de PCP). Evitou 2 semanas de debate; aceito pela diretoria.
- DD/MM/AAAA · Protótipo de integração comercial → engenharia. Provou viabilidade; redução estimada de retrabalho de pedidos (medir).
- DD/MM/AAAA · Onboarding de 1 dev novo com guia que eu criei. Primeiro commit em 2 dias.

## Aprendizados
- ...

## Feedback recebido
- (de quem, o quê, quando)
```

**Regra:** registre **impacto** ("o que mudou por causa disso"), não só atividade ("fiz reunião").

## 7. Glue work: valioso, mas perigoso

**Glue work** é tudo que "cola" o time: documentação, onboarding, alinhamento, organizar reunião, acompanhar dependências.

| Ponto | Detalhe |
|---|---|
| Valor | Sem ele, projetos travam |
| Risco | Ser visto como "quem organiza" e não como quem decide tecnicamente |
| Como não se perder | Escolha **conscientemente** o glue work, transforme-o em **artefato visível** (guia, template, ADR) e **compartilhe** a carga com os colegas |
| Teste | "Isso me aproxima de decisões técnicas relevantes ou só de tarefas administrativas?" |

## 8. Mentoria e sponsorship

| | Mentor | Sponsor |
|---|---|---|
| Faz | Aconselha, ensina | **Defende você** em decisões de promoção e projetos |
| Posição | Pode ser qualquer pessoa experiente | Alguém com influência na organização |
| Como conseguir | Peça conselhos específicos | Entregue resultados visíveis para essa pessoa e deixe claro seus objetivos |

Peça uma conversa direta com sua liderança: *"Quero seguir a trilha técnica (Staff). Que tipo de impacto vocês esperam de mim para esse nível aqui?"* Anote a resposta.

## 9. Portfólio de decisões

Seu portfólio profissional **não é** uma lista de tecnologias. É um conjunto de **decisões bem fundamentadas**:

- ADRs (o que, por quê, alternativas, consequências).
- RFCs / design docs (propostas com revisão).
- Protótipos e medições (dados, não opinião).
- Diagramas (C4, ver SIS-09).
- Retrospectivas ("o que decidimos, o que aprendemos").

**Cuidado:** em material fora da empresa (blog, currículo), **não exponha dados confidenciais, nomes de clientes nem números internos**. Generalize.

## 10. Plano de 12 meses: de dev a voz técnica

| Período | Foco | Entregas verificáveis |
|---|---|---|
| **Meses 1-2** | Fundamentos | Estudar trilha SIS-01 a SIS-05; começar o brag document; ler o ambiente atual |
| **Meses 3-4** | Visibilidade | Escrever 2 ADRs de decisões reais; mapear os sistemas atuais em um diagrama C4 |
| **Meses 5-6** | Influência local | Propor e apresentar um RFC (ex.: integração entre sistemas); coletar feedback |
| **Meses 7-8** | Provar com dados | Fazer um spike com critério de sucesso e medir; apresentar resultados |
| **Meses 9-10** | Escopo maior | Liderar tecnicamente uma iniciativa que cruza 2 áreas; definir contrato entre sistemas |
| **Meses 11-12** | Consolidar | Revisão de carreira com liderança; atualizar brag document; definir metas do ano seguinte |

**Métrica de sucesso:** em 12 meses, ser **consultado antes** das decisões de arquitetura, e não só informado depois.

## 11. Fontes de estudo

| Fonte | Para quê |
|---|---|
| *Staff Engineer* (Will Larson) | Arquétipos, caminhos e histórias de Staff |
| *The Staff Engineer's Path* (Tanya Reilly) | Visão, influência e trabalho em escala |
| *Fundamentals of Software Architecture* (Mark Richards, Neal Ford) | Arquitetura de sistemas, características e trade-offs |
| *Designing Data-Intensive Applications* (Martin Kleppmann) | Dados, consistência, sistemas distribuídos |
| *Team Topologies* (Skelton, Pais) | Organização de times e fluxo de entrega |
| *Accelerate* (Forsgren, Humble, Kim) | Métricas de entrega (DORA) baseadas em pesquisa |

> **Ressalva:** confira edição e disponibilidade antes de comprar; as informações acima são do meu conhecimento e podem mudar. Os livros se complementam, **não precisa ler todos antes de agir**.

## Erros comuns

| Erro | Efeito |
|---|---|
| Achar que Staff é "sênior que programa mais" | Estagna; o nível pede escopo e influência |
| Esperar ser promovido sem registrar impacto | Ninguém vê o que você fez |
| Tentar decidir tudo sozinho | Perde apoio; decisões sem adesão não pegam |
| Aceitar todo glue work | Fica sem tempo para decisões técnicas |
| Vender tecnologia, não problema | Negócio não se importa com a ferramenta, e sim com o resultado |

## Exercícios

1. Escreva 3 entradas no seu brag document sobre coisas já feitas, cada uma com **impacto** e não só atividade.
2. Qual arquétipo de Staff mais se aproxima do que sua empresa precisa hoje? Justifique em 5 linhas.
3. Liste 3 problemas que afetam mais de um time na sua empresa e escolha um para propor uma solução em documento.
4. Escreva as perguntas que você faria à sua liderança sobre a trilha técnica (critérios, expectativas, prazos).
5. Marque no plano de 12 meses o que você pode começar **esta semana**.

## Para memorizar

- Subir de nível é **escopo e ambiguidade**, não só código.
- Influência sem autoridade = escrita, dados, confiança e entregas pequenas e visíveis.
- Documente seu impacto; ninguém lembra de tudo que você fez.
- Escolha o glue work, não deixe que ele escolha você.

Próximo: GES-02
