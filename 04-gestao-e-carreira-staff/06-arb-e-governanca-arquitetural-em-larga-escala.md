# GES-06 · ARB e governança arquitetural em larga escala

> **Resumo:** quando a empresa cresce, decisões de arquitetura deixam de caber em uma conversa. É preciso **governança**: quem decide o quê, com que critério e como isso é registrado. O **ARB** (*Architecture Review Board*) é o fórum mais conhecido, e pode ser um **acelerador** ou um **cartório que trava tudo**. Este estudo ensina a desenhar governança que **guia sem travar**, a gerir **dívida técnica** como carteira e a montar um **roadmap de modernização** de legados.

**Tempo estimado:** 2h30 · **Pré-requisito:** nenhum (ajuda ter lido GES-05, SIS-03 e SIS-14).

## Glossário

| Termo | Em português claro |
|---|---|
| **ARB** | Fórum que revisa e aconselha sobre decisões arquiteturais relevantes |
| **Governança arquitetural** | Regras de quem decide, como se decide e como se acompanha |
| **Gate (portão)** | Aprovação obrigatória antes de seguir |
| **Advice process** | Quem decide aconselha-se com os afetados e especialistas, decide e registra (ver GES-05) |
| **Guardrail** | Proteção automática que guia sem esperar reunião |
| **Princípio arquitetural** | Frase curta que orienta decisões ("integrar por contrato, nunca por banco compartilhado") |
| **Tech radar** | Mapa de tecnologias: Adotar, Testar, Avaliar, Segurar |
| **Decisão de mão única / duas vias** | Difícil de reverter × fácil de reverter (ver GES-03) |
| **Fitness function** | Teste automatizado que verifica uma característica de arquitetura (SIS-14) |
| **Dívida técnica** | Atalho que "empresta" velocidade agora e cobra **juros** depois |
| **EA (Enterprise Architecture)** | Arquitetura corporativa: visão que liga negócio, dados, aplicações e tecnologia |

## 1. Por que governança (e por que ela falha)

**Analogia do plano diretor da cidade:** sem regras, cada um constrói onde e como quer, e a cidade vira um labirinto. Com regras demais, ninguém constrói. O plano diretor bom define **zonas, alturas e saneamento**, e deixa cada dono projetar sua casa.

| Sem governança | Com governança pesada | Com governança leve |
|---|---|---|
| 5 formas de autenticar | Fila de 3 semanas para aprovar | Poucos padrões e verificação automática |
| Decisões perdidas | Contorno às escondidas | Decisões registradas e reversíveis |
| Dívida invisível | Reunião de aprovação virou ritual | Fórum aconselha e ensina |

## 2. Tipos de ARB

| Tipo | Como funciona | Vantagem | Risco |
|---|---|---|---|
| **Portão (gate)** | Nada avança sem aprovação | Controle | **Gargalo**, burocracia |
| **Consultivo** | Time apresenta, ARB aconselha; time decide | Aprendizado, rapidez | Conselhos ignorados |
| **Advice process** | Qualquer um decide, após aconselhar-se e registrar | Velocidade e autonomia | Exige cultura de escrita e confiança |
| **Híbrido** (recomendado) | Gate **só** para decisões de mão única e alto risco; consultivo para o resto | Equilíbrio | Precisa de critério claro de "o que vai ao ARB" |

### Quando vai ao ARB (critério objetivo)

| Vai ao ARB | Não vai |
|---|---|
| Mão única e caro de reverter (banco principal, fornecedor de ERP, nuvem) | Escolha de biblioteca dentro de um módulo |
| Afeta vários times ou contratos entre sistemas | Padrão já definido nos princípios |
| Impacta segurança, dados pessoais (LGPD) ou regulatório (**envolver jurídico/compliance**) | Mudança local e reversível |
| Foge de um padrão do tech radar ("Segurar") | Ajuste de configuração |
| Custo acima de um limite combinado | Refatoração interna |

## 3. Composição e rito

| Papel | Quem | Função |
|---|---|---|
| **Presidente/facilitador** | Staff/Principal | Conduz, garante o tempo e as decisões registradas |
| **Membros fixos** | 3 a 5: arquitetura, segurança, dados, operação | Aconselham |
| **Convidados** | Time proponente, negócio | Contexto |
| **Escriba** | Rotativo | Registra decisão |

### Rito de 45 minutos

| Minuto | Etapa |
|---|---|
| 0-5 | Contexto e decisão pedida (já lida antes) |
| 5-15 | Apresentação do proponente (máx. 3 slides ou o RFC) |
| 15-35 | Perguntas e alternativas (foco em **trade-offs**) |
| 35-42 | Parecer: aprovar, aprovar com condições, pedir mais evidência, rejeitar |
| 42-45 | Próximos passos e quem registra o ADR |

**Regra:** pré-leitura obrigatória 48 h antes. Quem não leu, não opina.

### Template de submissão (1 página)

```markdown
# Submissão ao ARB: <título>
- Data: DD/MM/AAAA · Responsável: <nome/time>
- Decisão pedida: <uma frase>
- Contexto e característica(s) em jogo: <SIS-01/02>
- Alternativas consideradas (mín. 2): <A, B, C com prós e contras>
- Recomendação e justificativa:
- Custo (CAPEX/OPEX) e prazo:
- Riscos e como mitigar:
- Reversibilidade: mão única ou duas vias?
- Impactos: outros sistemas, segurança, LGPD, operação
- Critério de validação (protótipo/métrica) e gatilho de revisão:
```

### Template de parecer

```markdown
# Parecer do ARB: <título> (DD/MM/AAAA)
- Resultado: Aprovado | Aprovado com condições | Mais evidência | Rejeitado
- Justificativa (3 linhas):
- Condições e prazo:
- Risco aceito e quem aceitou:
- ADR registrado em: <link/ID>
- Revisão agendada para: DD/MM/AAAA
```

## 4. Níveis de decisão

| Nível | Exemplos | Quem decide |
|---|---|---|
| **Equipe** | Biblioteca, estrutura interna do módulo | Time (ADR leve) |
| **Domínio / sistema** | Estilo do sistema, contratos entre módulos | Tech lead + aconselhamento |
| **Empresa** | Nuvem, banco corporativo, identidade, integração entre sistemas | ARB |

Regra: **decida no nível mais baixo possível** (subsidiariedade). Tudo no topo vira gargalo.

## 5. Padrões, guardrails e exceções

| Ferramenta | Uso |
|---|---|
| **Princípios** | 5 a 8 frases que orientam |
| **Padrões** (tech radar) | Lista curta de escolhas recomendadas |
| **Guardrails automáticos** | Policy as code (OPS-17), fitness functions (SIS-14), templates (OPS-18) |
| **Exceção registrada** | Pode fugir do padrão, **com justificativa, dono e prazo** |

### Como escrever princípios bons

Um princípio bom tem **enunciado, motivo e implicação**:

| Princípio | Por quê | Implicação |
|---|---|---|
| **Integrar por contrato, não por banco compartilhado** | Banco compartilhado acopla e esconde dependências | APIs/eventos documentados (SIS-07, SIS-17) |
| **Dados pessoais só onde há necessidade** | Reduz risco e LGPD | Revisão de campos (SIS-26) |
| **Compre o genérico, construa o diferencial** | Foco do time | Análise build × buy (GES-03) |
| **Toda decisão relevante tem ADR** | Memória do time | Pull request com ADR (SIS-03) |

### Tech radar (exemplo)

| Anel | Significado | Exemplo (fictício) |
|---|---|---|
| **Adotar** | Padrão recomendado | PostgreSQL, TypeScript, Docker |
| **Testar** | Em piloto controlado | Argo CD (OPS-19) |
| **Avaliar** | Estudar, sem uso em produção | Event Sourcing (SIS-20) |
| **Segurar** | Não usar em novos projetos | Banco compartilhado entre sistemas |

Revise o radar a cada 6 meses; é um **mapa vivo**, não um decreto.

## 6. Arquitetura corporativa (TOGAF, Zachman): resumo e crítica prática

| Modelo | O que é | Crítica prática |
|---|---|---|
| **TOGAF** | Método para desenvolver arquitetura corporativa (fases, artefatos) | Útil como **vocabulário e checklist**; seguir à risca em empresa pequena vira burocracia |
| **Zachman** | Matriz que organiza descrições (o quê, como, onde, quem, quando, por quê) por perspectiva | Bom para **lembrar o que documentar**, não é método |

Recomendação: **pegue ideias**, não o processo inteiro. Em empresa pequena, o essencial é: **mapa de sistemas, donos, contratos entre eles e ADRs**.

## 7. Fitness functions como governança

Em vez de **reunião para checar**, **teste que verifica** (SIS-14):

| Característica | Fitness function |
|---|---|
| Fronteiras de módulo | Teste falha se `modulo-pcp` importa `modulo-engenharia` direto (COD-10) |
| Desempenho | Teste de carga com p95 < meta no pipeline |
| Segurança | Pipeline falha com dependência crítica sem exceção (OPS-16) |
| Custo | Alerta se custo do ambiente passar do orçamento (OPS-02) |
| Padrão de logs | Verificação de logs estruturados |

Governança madura **troca reunião por automação** sempre que a regra é objetiva.

## 8. Revisões estratégicas periódicas

| Cadência | O que revisar |
|---|---|
| **Quinzenal** | Decisões novas (ARB leve) |
| **Trimestral** | Dívida técnica, tech radar, riscos arquiteturais, indicadores |
| **Anual** | Estratégia: arquitetura ainda serve ao negócio? (novos produtos, fusões, regulação) |

## 9. Dívida técnica como carteira

**Analogia financeira:** dívida tem **principal** (esforço para corrigir) e **juros** (custo extra a cada mês convivendo com ela). Quem ignora os juros descobre tarde.

### Inventário (planilha-modelo)

| ID | Dívida | Sistema | Tipo | Principal (esforço) | Juros (custo/mês) | Risco | Dono | Decisão |
|---|---|---|---|---|---|---|---|---|
| TD-01 | Integração comercial↔PCP por banco compartilhado | PCP | Arquitetura | 20 dias | 4 incidentes/trim. | Alto | Fulano (fictício) | Pagar no Q2 |
| TD-02 | Sem testes automatizados no cálculo de comissão | Comercial | Qualidade | 15 dias | Medo de mexer | Médio | — | Monitorar |
| TD-03 | Biblioteca de PDF sem manutenção | Logística | Dependência | 5 dias | Risco de segurança | Médio | — | Pagar já |

Tipos: **arquitetura, código, testes, dependências, infraestrutura, documentação, dados**.

### Priorizar

| Critério | Pergunta |
|---|---|
| **Juros altos** | Está custando incidentes/retrabalho agora? |
| **Risco** | Pode causar parada de fábrica, vazamento ou multa? |
| **Bloqueio** | Impede uma entrega estratégica? |
| **Barato de pagar** | Ganho rápido? |

### Orçamento fixo

Reserve uma fração **constante** da capacidade (por exemplo, **15% a 20%** por ciclo; ajuste ao seu contexto) para dívida e plataforma. Negociar a cada sprint é perder sempre; ver GES-07 para o **business case** da dívida.

## 10. Roadmap de modernização de legados

Ligado ao **Strangler Fig** e à migração incremental (SIS-15).

### Horizontes

| Horizonte | Foco | Exemplo (hipótese) |
|---|---|---|
| **H1 (0-3 meses)** | Estabilizar e enxergar | Inventário, monitoramento, backup testado, catálogo (OPS-18) |
| **H2 (3-9 meses)** | Isolar e contratar | Criar camada anticorrupção, expor API do legado, eventos principais |
| **H3 (9-24 meses)** | Substituir por partes | Extrair módulo a módulo; desligar partes do legado |

### Critérios de priorização

| Critério | Peso sugerido |
|---|---|
| Risco operacional (parada, segurança) | Alto |
| Valor de negócio desbloqueado | Alto |
| Custo de manutenção atual (juros) | Médio |
| Dependências (o que bloqueia o quê) | Médio |
| Capacidade do time | Restrição |

### Comunicação

- **Para o negócio:** "reduz risco de parada", "acelera entrega X", não "troca de tecnologia".
- **Para o time:** o que muda, quando, e o que **não** vai mudar.
- **Marcos visíveis:** a cada trimestre, algo que o negócio percebe.

## 11. Indicadores de saúde da arquitetura

| Indicador | Sinal saudável |
|---|---|
| Lead time para mudar uma regra | Estável ou caindo |
| Frequência de deploy e taxa de falha (DORA) | Alta frequência, falha baixa |
| Incidentes por mudança de integração | Caindo |
| % de decisões relevantes com ADR | Alto |
| Dívida: juros estimados | Estáveis ou caindo |
| Cobertura de fitness functions críticas | Crescente |
| Tempo médio de uma decisão no ARB | Dias, não semanas |

## 12. Antipadrões

| Antipadrão | Sintoma | Correção |
|---|---|---|
| **ARB-cartório** | Carimba e atrasa | Critério claro do que vai; prazo máximo de resposta |
| **Governança de papel** | Documentos que ninguém lê | Princípios curtos + automação |
| **Torre de marfim** | ARB sem quem constrói | Incluir quem opera e desenvolve |
| **Exceção eterna** | Padrão ignorado "só dessa vez" | Prazo e dono nas exceções |
| **Decisão sem registro** | Mesma discussão a cada 6 meses | ADR obrigatório |
| **Arquiteto-gargalo** | Tudo passa por uma pessoa | Advice process, formar outros |

## 13. Modelo leve para empresa pequena

**Fórum quinzenal de 45 minutos**, com no máximo 5 pessoas:

| Elemento | Definição |
|---|---|
| **Frequência** | A cada 15 dias (cancelável se não houver pauta) |
| **Pauta** | 2 a 3 decisões, enviadas 48 h antes |
| **Critério** | Só decisão de mão única, entre sistemas ou de segurança/dados |
| **Saída** | ADR atualizado e comunicado no canal do time |
| **Revisão trimestral** | 30 min: dívida, tech radar, riscos |
| **Métrica** | Tempo médio para decisão (meta: ≤ 5 dias úteis) |

## Erros comuns

- ARB que **não** responde em prazo.
- Governança desenhada para a empresa que você **gostaria** de ser.
- Dívida técnica sem dono nem custo de juros.
- Modernização "big bang" sem entrega intermediária.
- Esquecer que **a pessoa Staff** deve formar decisores, não ser o único.

## Exercícios

1. Defina o critério de "o que vai ao ARB" para a sua empresa em 5 linhas.
2. Preencha o inventário de dívida com 5 itens reais (sem dados pessoais) e calcule os "juros" qualitativos.
3. Escreva 3 princípios arquiteturais no formato **enunciado, motivo e implicação**.
4. Desenhe o roadmap H1/H2/H3 para o sistema legado que você mais conhece.
5. Transforme uma regra do ARB em fitness function ou política automática.

## Para memorizar

- Governança **guia sem travar**: poucos princípios, guardrails automáticos e ARB só para mão única.
- Decida no nível mais baixo possível; exceção tem dono e prazo.
- Dívida técnica é carteira: **principal e juros**; reserve orçamento fixo.
- Modernização é incremental, com marcos visíveis ao negócio.

## Aplicação ao cenário industrial (hipótese)

- Decisões de mão única do fluxo comercial → engenharia → PCP → logística (estilo arquitetural, banco, hospedagem, integração com o comercial legado) são **candidatas ao ARB**; o resto fica com os times.
- Um **fórum quinzenal de 45 minutos** com TI, engenharia, PCP e logística costuma bastar enquanto houver poucos times.
- O sistema comercial "pronto" entra no **inventário de dívida** como risco de integração (juros: retrabalho a cada mudança) e como candidato a **H2** (camada anticorrupção, SIS-15).
- Princípio sugerido: **"integrar por contrato, nunca por banco compartilhado"**, verificado por fitness function.
- Hipótese a validar: quem hoje decide estas escolhas? Mapeie antes de criar um fórum.

Próximo: GES-07 · Business case e negociação
