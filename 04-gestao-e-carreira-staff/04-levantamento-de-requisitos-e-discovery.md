# GES-04 · Levantamento de requisitos e discovery técnico em indústria

> **Resumo:** arquitetura boa começa com **entender o processo real**, não com escolher tecnologia. Discovery é o trabalho de ouvir pessoas, mapear o fluxo (como é e como deveria ser), descobrir requisitos funcionais e não funcionais, priorizar, estimar com incerteza e fatiar a entrega. É a base para todas as outras decisões desta trilha.

**Tempo estimado:** 2h30 · **Pré-requisito:** nenhum (ajuda ter lido SIS-01 e SIS-02).

## Glossário

| Termo | Em português claro |
|---|---|
| **Discovery** | Fase de descobrir o problema e o contexto antes de construir |
| **As-is / To-be** | Como o processo **é hoje** / como **deveria ser** |
| **BPMN** | Notação de desenho de processos (raias, tarefas, decisões) |
| **SIPOC** | Quadro Fornecedor, Entrada, Processo, Saída, Cliente |
| **VSM** | Mapa de fluxo de valor: onde o tempo é gasto e onde espera |
| **Event storming** | Workshop para mapear eventos de negócio com post-its |
| **RF / RNF** | Requisito funcional (o que faz) / não funcional (como precisa ser) |
| **MoSCoW** | Must, Should, Could, Won't: priorização por necessidade |
| **RICE** | Reach, Impact, Confidence, Effort: pontuação de prioridade |
| **MVP** | Menor versão que gera valor e aprendizado |
| **Fatia vertical** | Entrega fina que atravessa todas as camadas e funciona de ponta a ponta |
| **Premissa** | Algo que assumimos como verdade, mas ainda não confirmamos |

## 1. Por que discovery vem antes da arquitetura

**Analogia do médico:** ninguém prescreve antes de examinar. Arquitetar sem entender o processo é receitar sem diagnóstico.

O que o discovery evita:
- Construir o sistema perfeito para o processo errado.
- Descobrir no meio do projeto que o chão de fábrica trabalha de outro jeito.
- Requisitos "não funcionais" ignorados (disponibilidade, offline, desempenho) que explodem depois.

**Resultado esperado:** um conjunto de documentos curtos: mapa do processo, lista de requisitos priorizados, riscos e premissas, e uma proposta de MVP.

## 2. Entrevistas com usuários e chão de fábrica

### Princípios

1. **Vá ao local** (gemba): observe o trabalho real. O que as pessoas fazem difere do que dizem fazer.
2. **Pergunte sobre fatos**, não opiniões: "me mostre a última vez que isso aconteceu".
3. **Escute mais do que fale.** Evite sugerir soluções na entrevista.
4. **Entreviste vários papéis:** operador, supervisor, analista, gestor.
5. **Peça artefatos reais:** planilhas, formulários, relatórios, etiquetas, prints de telas (sem dados pessoais de clientes).
6. **Registre dores e atalhos informais.** Planilhas paralelas indicam necessidades não atendidas.

### Roteiro curto de entrevista (45 min)

```markdown
1. Apresentação e objetivo (5 min): quero entender como o trabalho acontece, não avaliar ninguém.
2. Papel (5 min): qual é sua função? O que você entrega e para quem?
3. Dia típico (10 min): me conte a última vez que fez [processo]. O que veio antes? O que veio depois?
4. Dores (10 min): onde perde tempo? Onde há retrabalho? O que acontece quando dá errado?
5. Ferramentas (5 min): que sistemas, planilhas, papéis e mensagens usa? Quais não pode ficar sem?
6. Exceções (5 min): o que foge do normal? Com que frequência?
7. Encerramento: quem mais devo ouvir? Posso ver um exemplo real?
```

**Boas perguntas:** "E depois?", "Quem mais participa?", "O que acontece se isso falhar?", "Quanto tempo leva?", "Com que frequência?"

## 3. Mapa de processo: as-is e to-be

### SIPOC (visão geral em 5 colunas)

| Fornecedor (S) | Entrada (I) | Processo (P) | Saída (O) | Cliente (C) |
|---|---|---|---|---|
| Vendedor | Pedido com especificação | Validar viabilidade técnica | Pedido validado | PCP |
| Engenharia | Desenho 2D/3D e lista de materiais | Gerar ordem de produção | Ordem de produção | Produção |
| PCP | Ordem + estoque | Programar produção | Plano de produção | Chão de fábrica |
| Logística | Produto pronto | Expedir e entregar | Romaneio e entrega | Cliente final |

### BPMN simples (raias)

Use **raias por área** (Comercial, Engenharia, PCP, Logística) e mostre:
- Início → tarefas → decisões (losango) → fim.
- Passagens entre áreas: **onde há espera, planilha ou e-mail**.

```
Comercial:  [Fecha pedido] ──▶ (aguarda validação) ───────────────────────┐
Engenharia:                      [Valida desenho/viabilidade] ─▶ <OK?> ────┤
                                         └── não: [Pede ajuste] ──▶ Comercial
PCP:                                                         [Programa produção]
Logística:                                                              [Expede]
```

Faça **dois mapas**:
- **As-is:** como é hoje (com tempos e problemas).
- **To-be:** como deveria ser (sem esquecer exceções).

## 4. Mapeamento de fluxo de valor (VSM)

Para cada etapa, anote:

| Etapa | Tempo de trabalho (T) | Tempo de espera (E) | Retrabalho (%) | Observações |
|---|---|---|---|---|
| Fechar pedido | 20 min | 2 dias | 10% | Espera por validação |
| Validar na engenharia | 1 h | 1 dia | 25% | Faltam dados no pedido |
| Programar produção | 30 min | 4 h | 5% | Planilha manual |

**Insight clássico:** na maioria dos processos o **tempo de espera supera em muito o tempo de trabalho**. Sistemas bem arquitetados atacam a **espera** (integração, automação), não só a velocidade de cada tarefa.

## 5. Event storming aplicado a processo

Workshop de 2 a 3 horas com representantes de cada área.

1. **Eventos** (laranja): fatos no passado. `PedidoFechado`, `DesenhoAprovado`, `OrdemDeProducaoGerada`, `ProducaoConcluida`, `PedidoExpedido`.
2. **Comandos** (azul): ações que causam eventos. `Fechar pedido`, `Aprovar desenho`.
3. **Atores** (amarelo): quem executa.
4. **Políticas** (lilás): "sempre que X acontecer, fazer Y". Ex.: "sempre que o desenho for aprovado, gerar a ordem de produção".
5. **Sistemas externos** (rosa): ERP, e-mail, planilhas, máquinas.
6. **Dúvidas** (vermelho): pontos de conflito ou desconhecimento.
7. **Agrupe** eventos relacionados: eles sugerem **contextos** e fronteiras (ver COD-01 e SIS-05).

**Valor:** os eventos e as políticas viram, quase direto, **o contrato de integração** entre sistemas.

## 6. Perguntas por área (checklist para entrevistas)

### Comercial
- Como nasce um pedido? Que dados são obrigatórios? Onde ficam hoje?
- Como a comissão é calculada e quando muda? Quem aprova exceções?
- O que o vendedor precisa fazer **em campo** (offline, catálogo, preço, estoque)?
- Que erros mais geram devolução ou retrabalho?

### Engenharia (2D/3D)
- Que formatos de arquivo usa (DWG, STEP, PDF)? Qual o tamanho típico?
- Como o desenho é versionado? Quem aprova?
- O que a engenharia precisa receber do comercial para validar? O que devolve?
- Existe lista de materiais (BOM) estruturada? Em qual sistema?

### PCP
- Como programa a produção hoje (planilha, ERP, papel)?
- Quais restrições entram: capacidade, estoque, prazo, lote mínimo?
- Com que frequência o plano muda? O que dispara a replanejamento?
- Que dados de chão de fábrica retornam (apontamento, parada, refugo)?

### Logística e expedição
- Como é feito romaneio, carregamento e roteirização?
- Que documentos fiscais e de transporte acompanham a carga (validar requisitos legais com o fiscal)?
- Como o cliente acompanha o status?
- O que acontece com devoluções e avarias?

### Financeiro / Fiscal
- Que informações precisam fluir para faturamento e comissão?
- Que relatórios e prazos são obrigatórios (validar com o setor fiscal/contábil)?
- Como o custo de produção é apurado?

### TI e segurança
- Que sistemas existem hoje (ERP, planilhas, bancos)? Quem mantém?
- Que integrações já existem? Em que formato?
- Infraestrutura: servidores, rede da fábrica, internet, backups.
- Quem pode acessar o quê? Há requisitos de LGPD e auditoria?

## 7. Requisitos funcionais × não funcionais

| | Requisito funcional (RF) | Requisito não funcional (RNF) |
|---|---|---|
| Pergunta | O que o sistema faz? | Como precisa ser? |
| Exemplo | "Validar pedido contra a lista de materiais" | "Validação em até 5 s; disponível em horário de produção" |
| Origem | Processo e usuários | Contexto, risco e características de arquitetura |
| Risco se faltar | Sistema incompleto | **Sistema inutilizável** (lento, instável, inseguro) |

**Ponte para a arquitetura:** cada RNF crítico vira uma **característica de arquitetura com medida** (ver SIS-01 e SIS-02).

### Exemplos de RNF em indústria

| RNF | Exemplo |
|---|---|
| Offline | App do vendedor funciona sem internet e sincroniza depois |
| Disponibilidade | PCP disponível nos turnos de produção (definir janelas) |
| Desempenho | Abrir lista de materiais em < 3 s |
| Integridade | Pedido nunca pode ser produzido com versão desatualizada do desenho |
| Auditoria | Registrar quem aprovou cada alteração de desenho |
| Segurança | Perfis de acesso por área; dados pessoais protegidos (LGPD, validar com jurídico) |
| Volume de arquivos | Armazenar desenhos 3D de centenas de MB com versionamento |

## 8. Critérios de aceite

Torne cada requisito **verificável**. Formato Dado/Quando/Então:

```markdown
**Requisito:** Validar pedido com engenharia
**Dado** um pedido com itens e especificações
**Quando** a engenharia aprova ou reprova a validação
**Então** o comercial vê o resultado em até 1 minuto, e o PCP só recebe pedidos aprovados.

**Dado** um pedido reprovado
**Quando** o vendedor corrige e reenvia
**Então** a validação anterior fica registrada no histórico.
```

Se não dá para testar, o requisito está mal escrito.

## 9. Priorização

### MoSCoW

| Categoria | Significado | Exemplo |
|---|---|---|
| **Must** | Sem isso não funciona | Validação comercial → engenharia |
| **Should** | Importante, mas há contorno | Notificação automática |
| **Could** | Desejável | Painel de indicadores |
| **Won't (agora)** | Fora desta fase | Integração com transportadora X |

### Valor × esforço

| | Esforço baixo | Esforço alto |
|---|---|---|
| **Valor alto** | **Faça primeiro** | Planeje em fatias |
| **Valor baixo** | Faça se sobrar tempo | **Evite** |

### RICE (pontuação)

```
RICE = (Alcance × Impacto × Confiança) ÷ Esforço
Alcance: pessoas/pedidos afetados por mês
Impacto: 0,25 (mínimo) a 3 (massivo)
Confiança: 50% a 100%
Esforço: pessoas-mês
```

Priorizar com **todas as áreas na sala** evita a "lista de desejos" de quem grita mais alto.

## 10. Riscos e premissas

| Premissa | Como validar | Risco se falsa |
|---|---|---|
| "A engenharia já tem lista de materiais estruturada" | Ver o arquivo real | Integração inviável sem retrabalho de dados |
| "Chão de fábrica tem rede estável" | Teste de cobertura e latência | Apontamento perdido |
| "O sistema comercial expõe API" | Spike (SIS-11) | Atraso e custo de integração |

Registre também: **riscos** (probabilidade × impacto, ver GES-03), **dependências** (outras equipes, fornecedores) e **restrições** (prazo, orçamento, normas).

## 11. Estimativa com incerteza

**Cone de incerteza:** no início, a estimativa pode errar por fator de 2 a 4; ela só se estreita conforme você aprende.

| Fase | Faixa típica de erro |
|---|---|
| Ideia | 0,25× a 4× |
| Discovery concluído | 0,5× a 2× |
| Desenho detalhado e protótipo | 0,8× a 1,25× |

Boas práticas:
- Use **faixas**, não números únicos: "8 a 14 semanas, com 70% de confiança".
- Estime por **fatias pequenas** e some.
- Separe **trabalho** (esforço) de **prazo** (calendário, dependências).
- Inclua **buffer** para integração e testes com usuários.
- **Reestime** a cada marco com o que aprendeu.

## 12. MVP e fatiamento vertical

**Errado (horizontal):** primeiro todo o banco, depois todas as APIs, depois todas as telas. Nada funciona até o fim.
**Certo (vertical):** cada fatia entrega **um fluxo completo**, fino, que funciona.

Exemplo para o conjunto de sistemas:

| Fatia | Entrega | Aprendizado |
|---|---|---|
| 1 | Pedido fechado → validação simples da engenharia → registro | Contrato de dados comercial ↔ engenharia |
| 2 | Pedido validado → ordem de produção no PCP (manual no início) | Regras reais de programação |
| 3 | Produção concluída → expedição e romaneio | Interface com logística |
| 4 | Painel de status ponta a ponta | Valor para a gestão |

**Walking skeleton:** a Fatia 1 mínima de ponta a ponta já valida a arquitetura (ver SIS-11).

## 13. Roadmap por horizontes

| Horizonte | Foco | Certeza |
|---|---|---|
| **Agora (0-3 meses)** | MVP do fluxo principal; decisões de arquitetura; integração mínima | Alta |
| **Próximo (3-9 meses)** | Ampliar fluxos; automatizações; observabilidade | Média |
| **Depois (9-18 meses)** | Otimizações; novos canais; indicadores avançados | Baixa |

Roadmap é um **plano de aprendizado**, não promessa de data. Comunique a incerteza.

## 14. Templates

### Documento de visão (1 a 2 páginas)

```markdown
# Visão: <nome da iniciativa>

- Autor: <nome>   Data: DD/MM/AAAA   Status: Rascunho

## Problema
Quem sofre, como, com que frequência e custo (com números e fonte).

## Objetivo e resultado esperado
Resultado de negócio e métrica de sucesso.

## Usuários e áreas envolvidas
Papéis, necessidades principais.

## Escopo (agora) e fora de escopo
- Dentro: ...
- Fora: ...

## Características de arquitetura prioritárias
(3 a 5, com medida)

## Restrições, premissas e riscos
...

## Marcos e MVP
...
```

### Registro de requisitos

| ID | Tipo (RF/RNF) | Requisito | Origem (área/pessoa) | Prioridade (MoSCoW) | Critério de aceite | Status |
|---|---|---|---|---|---|---|
| RF-001 | RF | Validar pedido com a engenharia | Comercial/Engenharia | Must | Resultado visível em até 1 min | Aberto |
| RNF-001 | RNF | App funciona offline | Comercial | Must | Sincroniza em até 5 min após voltar o sinal | Aberto |

## Erros comuns

| Erro | Efeito |
|---|---|
| Ouvir só a gestão | Perde o processo real do chão de fábrica |
| Perguntar "o que você quer?" | Respostas são soluções, não necessidades |
| Ignorar requisitos não funcionais | Sistema funciona na demo e falha na fábrica |
| Mapear só o processo ideal | Exceções quebram o sistema em produção |
| Estimativa em número único | Falsa precisão; perda de confiança |
| Construir por camadas, não por fatias | Valor só aparece no fim |
| Coletar dados pessoais de clientes nos exemplos | Risco de LGPD; use dados fictícios ou anonimizados |

## Exercícios

1. Monte o SIPOC do fluxo comercial → engenharia → PCP → logística usando o que você sabe hoje, e marque o que ainda **não** sabe.
2. Escreva 10 perguntas para uma entrevista com um programador de produção (PCP), sem sugerir solução.
3. Faça o mapa as-is de um processo real com tempos de trabalho e de espera. Onde está a maior espera?
4. Escreva 3 requisitos não funcionais para o app do vendedor, cada um com **medida** e critério de aceite.
5. Fatie o projeto inteiro em 4 fatias verticais e justifique a ordem.

## Para memorizar

- Veja o trabalho acontecer; perguntas sobre fatos, não opiniões.
- O tempo de **espera** costuma ser o grande vilão, não a velocidade de cada tarefa.
- RNF vira característica de arquitetura com medida.
- Estime em faixas e reestime a cada marco.
- Entregue **fatias verticais**, não camadas.

Próximo: GES-05
