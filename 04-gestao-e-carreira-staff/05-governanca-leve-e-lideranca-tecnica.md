# GES-05 · Governança leve e liderança técnica sem autoridade formal

> **Resumo:** em vez de "comitê de arquitetura que aprova tudo", a abordagem moderna é **governança leve**: decisões registradas (ADR), padrões e guardrails que guiam sem travar, revisão por conselho (*advice process*) e times organizados em torno dos sistemas. Seu papel como Staff/Principal é **criar condições para boas decisões**, não ser o gargalo delas.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-03 e GES-02).

## Glossário

| Termo | Em português claro |
|---|---|
| **Governança** | Como decisões técnicas são tomadas, registradas e acompanhadas |
| **Guardrail** | Proteção que guia sem impedir (ex.: modelo padrão de projeto, verificação automática) |
| **Gate / portão** | Aprovação obrigatória antes de avançar (tende a gerar fila) |
| **Advice process** | Quem decide **pede conselho** a quem é afetado e a especialistas, e decide |
| **Tech radar** | Mapa visual de tecnologias: adotar, testar, avaliar, evitar |
| **Lei de Conway** | A estrutura dos sistemas reflete a estrutura de comunicação da organização |
| **Team Topologies** | Modelo de 4 tipos de time e 3 modos de interação |
| **Ownership** | Responsabilidade clara por um sistema (código, dados, operação) |
| **DORA** | Quatro métricas de entrega: frequência de deploy, lead time, taxa de falha, tempo de restauração |
| **Bus factor** | Quantas pessoas podem sair antes de o conhecimento se perder |

## 1. Governança leve × pesada

**Analogia do trânsito:** semáforo em todo cruzamento (pesada) para tudo e todos esperando; **placas, faixas e rotatórias** (leve) deixam o fluxo andar com segurança.

| | Pesada | Leve |
|---|---|---|
| Decisão | Comitê aprova tudo | Quem executa decide, ouvindo os afetados |
| Padrão | Documento extenso e obrigatório | Poucos princípios + exemplos prontos |
| Controle | Reunião de aprovação | Verificação automática e revisão por amostragem |
| Velocidade | Lenta, fila | Rápida |
| Risco | Burocracia; contorno às escondidas | Inconsistência, se mal comunicada |

**Para uma indústria que está começando seus sistemas internos:** comece **muito leve** (ADR + 3 a 5 princípios) e aumente só quando a dor aparecer.

## 2. ADR como processo (não só como documento)

Fluxo mínimo:

1. Alguém identifica uma decisão de mão única (ver GES-03).
2. Escreve um **ADR em status "Proposta"** (SIS-03).
3. Compartilha com **quem é afetado** e pede comentários por prazo curto (3 a 5 dias).
4. O **responsável pela decisão** decide, registra e muda o status para "Aceita".
5. O ADR vive no **repositório do projeto** (`docs/adr/`), numerado e imutável.
6. Decisões mudam por **novo ADR** que substitui o anterior.

**Regra de ouro:** nenhuma decisão relevante vive apenas em chat ou em reunião.

## 3. Architecture advice process (processo de aconselhamento)

Ideia: **qualquer pessoa pode decidir**, desde que (1) peça conselho a quem será afetado e a quem tem expertise, (2) registre a decisão, (3) assuma a responsabilidade.

| Etapa | Descrição |
|---|---|
| 1. Propor | Autor escreve RFC/ADR curto |
| 2. Aconselhar | Consulta afetados e especialistas (não precisa de consenso, mas precisa **ouvir**) |
| 3. Decidir | O autor decide e registra, explicando como o conselho foi considerado |
| 4. Comunicar | Divulga a decisão amplamente |
| 5. Revisar | Agenda revisão se houver gatilho |

**Vantagem:** decisões rápidas, com mais gente aprendendo. **Exige:** cultura de escrita e confiança.

### Quando ainda usar uma revisão formal

- Decisões de mão única de alto custo (banco principal, fornecedor de ERP).
- Mudanças que afetam segurança, dados pessoais (LGPD) ou obrigações regulatórias: **envolva jurídico/compliance**.
- Contratos entre sistemas usados por muitas áreas.

## 4. Padrões e guardrails em vez de portões

| Em vez de... | Faça... |
|---|---|
| "Todo projeto passa pelo comitê" | **Template de projeto** com estrutura, CI e testes prontos |
| "Documento de 50 páginas de padrões" | **Repositório-exemplo** que mostra o jeito certo |
| Revisão manual de dependências | **Verificação automática** no pipeline |
| "Proibido usar X" | **Tech radar** com recomendação e motivo |
| Checklist de segurança no papel | **Scanner de segredos e dependências** no CI |

Guardrails típicos:
- Template de serviço com logs, métricas e autenticação já configurados.
- Teste de arquitetura que quebra o build se o domínio importar infraestrutura (ver SIS-11).
- Lint e formatação automáticos.
- Variáveis de ambiente e gerenciador de segredos, **nunca credenciais no código**.

## 5. Tech radar

Mapa em 4 anéis:

| Anel | Significado | Exemplo |
|---|---|---|
| **Adotar** | Padrão recomendado | PostgreSQL para dados transacionais |
| **Testar** | Vale piloto controlado | Mensageria para integração entre sistemas |
| **Avaliar** | Estudar, sem uso em produção | Nova ferramenta de workflow |
| **Evitar** | Não usar em projetos novos (com motivo) | Planilhas como integração entre sistemas |

Revisão a cada 6 meses. Cada item tem **responsável** e **motivo**. Um radar simples em uma tabela já resolve.

## 6. Conway e Team Topologies

### Lei de Conway

> "Organizações projetam sistemas que copiam sua própria estrutura de comunicação."

**Analogia:** se comercial e engenharia mal conversam, os sistemas de cada um serão ilhas. Se você quer sistemas bem integrados, precisa de **times e rotinas de conversa** bem integrados.

**Manobra inversa de Conway:** desenhe os times de acordo com a arquitetura desejada (e vice-versa).

### Os 4 tipos de time (Team Topologies)

| Tipo | O que faz | Exemplo industrial |
|---|---|---|
| **Stream-aligned** | Entrega de ponta a ponta um fluxo de valor | Time do fluxo "pedido até entrega" |
| **Platform** | Oferece base reutilizável (infra, autenticação, pipelines) | Plataforma interna de desenvolvimento e dados |
| **Enabling** | Ajuda outros times a evoluir (consultoria temporária) | Especialista em segurança ou arquitetura |
| **Complicated-subsystem** | Cuida de parte muito especializada | Motor de cálculo de engenharia/otimização de corte |

### Os 3 modos de interação

| Modo | Significado |
|---|---|
| **Colaboração** | Trabalham juntos por tempo limitado |
| **X-as-a-Service** | Um consome o serviço do outro com contrato claro |
| **Facilitação** | Um ajuda o outro a aprender |

## 7. Como organizar times em torno de sistemas

Opções para o seu contexto (comercial, engenharia, PCP, logística):

| Modelo | Quando faz sentido | Risco |
|---|---|---|
| **Um time por sistema** | Sistemas independentes e estáveis | Transferências lentas entre times |
| **Um time por fluxo de valor** (pedido até entrega) | Mudanças atravessam áreas | Sistemas compartilhados exigem acordos |
| **Time único (pequeno)** | Poucas pessoas, tudo em fase inicial | Sobrecarga; dependência de poucos |

**Em equipes pequenas:** um time único com **donos nomeados por sistema** costuma ser o melhor começo. Decisões de monolito × distribuído devem refletir esse tamanho: serviços demais para poucas pessoas gera sobrecarga operacional (ver SIS-05).

## 8. Ownership de sistemas

Todo sistema precisa de um **dono claro**:

```markdown
# Ficha do sistema: <nome>

- Dono técnico: <nome/time>   Dono de negócio: <área>
- Propósito (1 frase):
- Características prioritárias (com medidas):
- Dados que possui (fonte da verdade de quê):
- Dependências (consome) / Consumidores (quem usa):
- Como rodar, testar e implantar: <link>
- Onde ver logs e alertas: <link>
- Plano de contingência / contato de plantão:
- ADRs principais: <links>
- Última revisão: DD/MM/AAAA
```

Regras:
- **Fonte da verdade:** cada dado tem **um** sistema dono. Os outros consomem cópias.
- **Contrato entre sistemas** é responsabilidade compartilhada e versionada.
- Sem dono, sistema vira risco.

## 9. Documentação viva

| Princípio | Prática |
|---|---|
| Perto do código | Em `README` e `docs/` no repositório |
| Gerada quando possível | Diagramas em texto (Mermaid), API a partir do código |
| Revisada com mudança | PR que muda o comportamento atualiza o doc |
| Mínima e útil | ADRs, diagrama de contexto, runbooks |
| Datada | "Última revisão" em cada documento |

**Pacote mínimo por sistema:** visão geral (C4 nível 1-2), ADRs, como rodar localmente, runbook de incidentes, contrato de integração.

## 10. Onboarding técnico

Meta: **primeiro commit útil em até 3 dias**.

- Guia "dia 1": ambiente local em 1 comando; dados fictícios.
- Mapa dos sistemas e quem é dono de cada um.
- Lista de leituras (ADRs principais).
- Tarefa inicial pequena, com parceiro (*buddy*).
- Pergunta no 5º dia: "o que está confuso?" e melhore a documentação.

Dados de clientes **reais** não devem ser usados em ambientes de teste; use dados fictícios ou anonimizados (LGPD).

## 11. Dívida técnica e roadmap técnico

- Mantenha um **registro de dívida** (item, impacto, custo de pagar, dono).
- Reserve **capacidade fixa** (por exemplo 15 a 20% por ciclo) para saúde técnica, acordada com o negócio.
- Crie um **roadmap técnico** de 6 a 12 meses, ligado a objetivos de negócio (ex.: "reduzir tempo de mudança de regra de comissão").
- Revise o registro a cada trimestre.

## 12. Métricas de engenharia saudáveis

### DORA (as 4 principais)

| Métrica | Pergunta |
|---|---|
| **Frequência de deploy** | Com que frequência entregamos em produção? |
| **Lead time para mudança** | Do commit ao ar, quanto tempo? |
| **Taxa de falha de mudança** | Que % das mudanças causa incidente? |
| **Tempo de restauração** | Quando falha, em quanto tempo voltamos? |

### Cuidado com métricas de vaidade

| Evite | Por quê | Prefira |
|---|---|---|
| Linhas de código | Não mede valor | Tempo de entrega e qualidade |
| Nº de commits por pessoa | Incentiva ruído | Fluxo de entrega do time |
| Horas trabalhadas | Não mede resultado | Resultado de negócio |
| Cobertura de testes como meta única | Gera testes inúteis | Cobertura das regras críticas |

Meça **times e sistemas**, nunca ranqueie pessoas com essas métricas. Qualquer métrica usada para avaliar desempenho individual **deve passar por RH** e ser validada com o setor responsável.

## 13. Liderar sem autoridade formal

| Tática | Como |
|---|---|
| **Construir confiança** | Cumpra o que promete; avise riscos cedo |
| **Aprender o negócio** | Passe tempo no chão de fábrica, com comercial e logística |
| **Coalizões** | Convença 2 ou 3 pessoas-chave antes da reunião grande |
| **Pequenos pilotos** | Prove com algo pequeno e medido; deixe os resultados falarem |
| **Dar crédito** | Atribua ideias aos outros publicamente |
| **Perguntar antes de afirmar** | "O que precisaria ser verdade para isso funcionar?" |
| **Tornar fácil seguir** | Template, exemplo, ferramenta pronta |
| **Escolher batalhas** | Poupe capital político para decisões de mão única |

**Ciclo de influência:** ouvir → propor pequeno → medir → mostrar → ampliar.

## 14. Conflitos técnicos

| Situação | Abordagem |
|---|---|
| Duas soluções boas, equipe dividida | Defina **critérios** primeiro (ver GES-03), depois pontue |
| Debate vira pessoal | Volte ao **objetivo comum** e aos dados |
| Impasse | Pequeno experimento com **critério de sucesso** e prazo |
| Decisão tomada que você discorda | "**Discordo e me comprometo**": registre sua visão no ADR e apoie a execução |
| Decisão que afeta outra área | Reunião curta com as duas partes e um **mediador** |

## 15. Como dizer não (ou "ainda não")

Fórmula: **reconhecer o objetivo + explicar o custo/risco + oferecer alternativa**.

> "Entendo que queremos mais velocidade de entrega. Dividir em 8 microsserviços agora exige uma equipe de operação que não temos e atrasaria o MVP em meses. Proponho um monolito modular com fronteiras claras, que nos permite extrair serviços depois se os números exigirem."

Dicas:
- "Não" com **dados** e **alternativa** vira "caminho melhor".
- "Ainda não" com **gatilho de revisão** ("quando passarmos de X pedidos/s") dá previsibilidade.
- Nunca diga não só para proteger seu ponto de vista; **explicite o risco**.

## 16. Ética e responsabilidade

Arquitetos tomam decisões com impacto em pessoas:

- **Dados pessoais:** minimize coleta; proteja acesso; registre quem acessa; validar LGPD com jurídico/encarregado.
- **Segurança do trabalhador:** sistemas ligados à produção podem afetar segurança física; qualquer integração com máquinas deve passar por quem responde por segurança do trabalho.
- **Honestidade com incertezas:** não prometa o que não pode medir.
- **Impacto em pessoas:** automatizar processos muda o trabalho de alguém. Envolva essas pessoas cedo.
- **Questões trabalhistas** (avaliação de desempenho, monitoramento): informação geral aqui; validar com RH e jurídico.

## 17. Checklist trimestral do arquiteto

| # | Pergunta | Feito? |
|---|---|---|
| 1 | Todos os sistemas têm ficha e dono atualizados? | ☐ |
| 2 | Decisões de mão única do trimestre têm ADR? | ☐ |
| 3 | Diagrama C4 (níveis 1-2) está atualizado? | ☐ |
| 4 | As características prioritárias ainda estão medidas e dentro da meta? | ☐ |
| 5 | Há fitness functions rodando no CI? | ☐ |
| 6 | Registro de dívida revisado e priorizado com o negócio? | ☐ |
| 7 | Tech radar revisado (adotar/testar/avaliar/evitar)? | ☐ |
| 8 | Incidentes do trimestre geraram post-mortem e ações? | ☐ |
| 9 | Backup e restauração testados (ver OPS)? | ☐ |
| 10 | Bus factor ≥ 2 em cada sistema crítico? | ☐ |
| 11 | Métricas DORA coletadas e discutidas com o time? | ☐ |
| 12 | Conversei com cada área sobre dores e mudanças vindouras? | ☐ |
| 13 | Brag document e plano de carreira atualizados (GES-01)? | ☐ |

## Erros comuns

| Erro | Efeito |
|---|---|
| Comitê de arquitetura como gargalo | Times contornam; decisões ficam escondidas |
| Padrão sem exemplo | Ninguém segue |
| Arquiteto "de torre de marfim" | Desenhos desconectados da realidade |
| Sistema sem dono | Incidentes sem resposta |
| Métricas individuais de engenharia | Comportamento distorcido; risco de questões trabalhistas |
| Microsserviços para um time pequeno | Sobrecarga operacional |
| Documentação que ninguém atualiza | Perde a confiança |

## Exercícios

1. Escreva a ficha (seção 8) de um dos sistemas internos da sua empresa, mesmo que incompleta. O que faltou saber?
2. Monte um tech radar de 8 itens (2 por anel) para a sua realidade, com motivo.
3. Descreva como a Lei de Conway aparece hoje entre comercial, engenharia, PCP e logística. Que sistemas "refletem" os silos?
4. Escreva um "não, mas" para uma proposta sua que você acredita ser exagerada (ex.: Kubernetes para 3 sistemas internos).
5. Rode o checklist trimestral (seção 17) e marque 3 itens para atacar no próximo mês.

## Para memorizar

- Governança leve: **ADR + princípios + guardrails + aconselhamento**; evite portões.
- Conway: a organização molda o sistema; desenhe os dois juntos.
- Todo sistema tem dono, ficha e fonte da verdade clara.
- Meça times e sistemas (DORA), não pessoas.
- Liderar sem autoridade: **ouvir, propor pequeno, medir, mostrar, ampliar.**

Fim da trilha de gestão e carreira (GES). Volte ao GES-01 para revisar seu plano de 12 meses.

Próximo: GES-06 · ARB e governança arquitetural em larga escala
