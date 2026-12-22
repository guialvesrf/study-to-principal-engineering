# SIS-28 · Caso aplicado: fluxo de sistemas internos da Comber (monolito ou distribuído?)

> **Resumo:** este é o estudo de caso que junta tudo. Você parte do que foi levantado (app de vendedores, comercial com comissão, cadastro de clientes, engenharia 2D/3D, validação comercial↔engenharia, PCP, logística/expedição) e chega a **hipóteses de arquitetura defensáveis**, com perguntas para validar, diagrama, ADRs e um plano de protótipo. **Tudo aqui é hipótese a validar com o time**: não tenho os números reais da Comber.

**Tempo estimado:** 3h (fazendo os exercícios) · **Pré-requisito:** SIS-01 a SIS-11. Referências: COD-01 (DDD estratégico), OPS-01 a OPS-15, GES-04.

## Glossário (do caso)

| Termo | Significado aqui |
|---|---|
| **Fluxo de valor** | Caminho do pedido: venda → projeto → validação → produção → expedição |
| **Contexto** | Parte do sistema com modelo e regras próprios (ver COD-01) |
| **Sistema legado/pronto** | O comercial com comissão, que já funciona |
| **Handoff** | Passagem de um pedido de um contexto para o próximo |
| **Fonte única da verdade** | O lugar que "manda" no dado (ex.: cliente) |

## 1. O problema, em uma frase

Você tem **seis a sete sistemas** que formam **um fluxo único** (do vendedor ao caminhão). A pergunta "monolito ou distribuído?" não se responde com preferência: depende das **características**, do **tamanho do time** e de **onde as fronteiras naturais estão**.

## 2. Mapa do fluxo (hipótese inicial)

```mermaid
flowchart LR
    APP[App mobile<br/>vendedores] --> COM[Comercial<br/>pedidos e comissão<br/>JÁ PRONTO]
    CAD[Cadastro de<br/>clientes] --> COM
    COM -->|pedido aprovado| VAL{Validação<br/>comercial x engenharia}
    ENG[Engenharia<br/>2D / 3D] --> VAL
    VAL -->|projeto liberado| PCP[PCP<br/>planejamento e controle<br/>da produção]
    PCP -->|ordem concluída| LOG[Logística e<br/>expedição]
    LOG -->|status| COM
```

Cada seta é uma **integração** (ver SIS-07). Cada caixa é um **candidato a contexto** (ver COD-01).

## 3. Classificação dos contextos (hipótese)

| Contexto | Tipo provável | Por quê | Tratamento |
|---|---|---|---|
| Engenharia 2D/3D + validação | **Core** (diferencial se a Comber vende produto sob medida/projeto) | Regra complexa, arquivos pesados, erro custa caro | Investir: modelo rico, testes fortes |
| PCP | **Core/Supporting** | Regra complexa (capacidade, sequenciamento), erro para a fábrica | Modelo rico; avaliar ERP/solução pronta (GES-03) |
| Comercial (comissão) | Supporting, **já pronto** | Funciona; mexer tem risco | Não reescrever; **integrar** por fronteira (ACL) |
| Cadastro de clientes | Supporting (ou genérico) | Dado mestre | Fonte única da verdade; simples |
| Logística/expedição | Supporting | Regras moderadas, muita integração (transportadora, etiqueta, nota) | Adaptadores |
| App mobile | Canal (interface) | Não é regra de negócio | Offline-first (OPS-15) |

> Confirme com o negócio: o que realmente diferencia a Comber? Isso muda o que é *core*.

## 4. Características de arquitetura (hipótese a validar)

| Prioridade | Característica | Por quê no contexto | Como medir (ver SIS-02) |
|---|---|---|---|
| 1 | **Consistência do pedido** | Pedido, projeto e ordem de produção não podem divergir | Divergências entre sistemas = 0 por mês |
| 2 | **Rastreabilidade/auditoria** | Quem validou o quê, versão do projeto produzida | 100% das liberações com usuário e versão |
| 3 | **Disponibilidade no chão de fábrica** | Parar a produção custa dinheiro | Meta de horas úteis (ex.: 99,5% no turno; definir com PCP) |
| 4 | **Manutenibilidade/evolução** | Processo ainda em prototipação | Tempo para mudar uma regra |
| 5 | **Simplicidade operacional** | Time pequeno | Nº de componentes a operar |
| Atenção | **Offline no app de vendas** | Vendedor em campo | Funciona sem internet por X horas |
| Atenção | **Armazenamento de arquivos grandes** | CAD 2D/3D | Tamanho médio × versões × anos (SIS-08) |
| Não prioridade | Escala massiva | Sistema interno, usuários na casa de dezenas/centenas | Confirmar com números |

Responda com **números** (usuários, pedidos/dia, tamanho de arquivo). Sem número, é opinião.

## 5. As três arquiteturas candidatas

| Opção | Descrição | Pontos fortes | Pontos fracos |
|---|---|---|---|
| **A. Um monolito único** | Tudo em uma aplicação e um banco | Simples, consistência fácil, barato | Acopla o comercial (pronto) ao resto; um deploy para tudo; risco de "bola de lama" |
| **B. Microsserviços (um por sistema)** | 6-7 serviços, bancos separados | Autonomia, escala independente | **Custo operacional alto para time pequeno**, consistência entre sistemas difícil (saga), muita infra |
| **C. Monolito modular + sistema comercial integrado** | Um novo sistema modular (engenharia, validação, PCP, logística) com **fronteiras de módulo claras**; comercial existente integrado por **API/eventos** | Equilíbrio: simplicidade operacional + fronteiras para extrair depois | Exige disciplina de fronteira e um contrato bom com o comercial |

## 6. Hipótese recomendada (para você levar ao debate)

**Opção C (monolito modular) + integração explícita com o comercial.** Argumentos:

1. **Time pequeno** (confirmar) → microsserviços cobram um custo operacional que o benefício não paga (SIS-05).
2. **Consistência é prioridade 1** → um banco transacional entre validação, PCP e logística é mais simples que sagas entre serviços (SIS-06, SIS-07).
3. **O comercial já está pronto** → não reescreva. Integre por **ACL** (COD-01) e **eventos** (`PedidoAprovado`, `ExpedicaoConcluida`) com **outbox** (SIS-07), para que ele continue evoluindo sozinho.
4. **Fronteiras de módulo = fronteiras de contexto** → se um módulo (ex.: engenharia) ficar pesado, dá para **extrair depois** (strangler, SIS-05).
5. **Arquivos CAD** vão para **object storage** com metadados no banco (SIS-08), e não para o banco.
6. **App mobile** conversa com uma **API** (um BFF simples), com sincronização offline (OPS-15).

### Gatilhos para reavaliar (quando extrair um serviço)

| Gatilho | Reação |
|---|---|
| Um módulo precisa escalar muito mais que os outros | Extrair esse módulo |
| Times diferentes brigam pelo mesmo deploy | Separar por time (Conway, GES-05) |
| Requisito de disponibilidade diferente por módulo | Isolar o crítico |
| Tecnologia diferente é indispensável (ex.: motor de geometria) | Serviço dedicado |

### Diagrama da hipótese C (contêineres)

```mermaid
flowchart TB
    subgraph Canais
        APP[App mobile]
        WEB[Web interna]
    end
    APP --> API[API / BFF]
    WEB --> API
    subgraph "Monolito modular (novo)"
        API --> ENG[Módulo Engenharia]
        API --> VAL[Módulo Validação]
        API --> PCP[Módulo PCP]
        API --> LOG[Módulo Logística]
    end
    ENG --> OBJ[(Object storage<br/>arquivos CAD)]
    ENG --> DB[(PostgreSQL)]
    VAL --> DB
    PCP --> DB
    LOG --> DB
    COM[Sistema Comercial<br/>existente] <-->|API + eventos<br/>via ACL| API
    CLI[(Cadastro de clientes<br/>fonte única)] --> COM
    CLI --> API
```

> Escolha de banco: PostgreSQL é um **ponto de partida** coerente com a stack da equipe (SIS-06), mas confirme volume e o que o comercial atual usa.

## 7. Perguntas que você precisa responder (levantamento)

### Para o negócio
1. Quantos pedidos por dia/mês? Quantos projetos por pedido? Picos (fim de mês)?
2. Quanto custa **uma hora de fábrica parada**? Qual o horário de operação (turnos)?
3. Quais decisões a validação comercial×engenharia precisa tomar? Quem aprova?
4. Um pedido pode mudar depois de liberado? Como se trata a revisão?

### Para engenharia
5. Quais formatos de arquivo (DWG, DXF, STEP, outros)? Tamanho médio? Quantas versões por projeto? Por quantos anos guardar?
6. O sistema 2D/3D é **desenvolvido por vocês** ou é um software comprado que será integrado?

### Para TI/operação
7. Onde rodará: servidor local, nuvem ou híbrido? A fábrica tem internet confiável?
8. Quem opera (suporte, backup, atualização)? Qual o tamanho do time?
9. Quais integrações já existem (ERP, nota fiscal, transportadora, etiquetas)?

### Para o sistema comercial pronto
10. Tem **API**? Qual banco? Dá para publicar eventos ou só ler dados?
11. Quem é a fonte da verdade do **cliente**: cadastro novo ou comercial?

## 8. ADRs que esta decisão vai gerar (modelo em SIS-03)

| ADR | Decisão | Alternativas |
|---|---|---|
| ADR-001 | Estilo: monolito modular + integração com comercial | Monolito único; microsserviços |
| ADR-002 | Banco principal relacional transacional | Documento; múltiplos bancos |
| ADR-003 | Arquivos CAD em object storage + metadados no banco | Arquivos no banco; servidor de arquivos |
| ADR-004 | Integração comercial: API + eventos com outbox | Banco compartilhado; ETL noturno |
| ADR-005 | App mobile offline-first com sincronização | App 100% online |
| ADR-006 | Hospedagem (local, nuvem, híbrido) | Ver OPS-01 e OPS-02 |
| ADR-007 | Fonte única de clientes | Duplicar cadastro |

## 9. Plano de protótipo (SIS-11)

| Passo | O que provar | Critério de sucesso |
|---|---|---|
| 1. **Walking skeleton** | Um pedido atravessa comercial → validação → PCP → expedição com dados fictícios | Fluxo completo rodando |
| 2. **Spike de integração** | Ler/receber pedido do comercial existente | Obtém pedido sem alterar o comercial |
| 3. **Spike de arquivos** | Subir e baixar CAD de 200 MB com URL assinada e versão | Tempo e custo medidos |
| 4. **Spike offline** | Vendedor cria pedido sem rede e sincroniza | Sem perda nem duplicação (idempotência) |
| 5. **Teste de carga simples** | 10× o volume atual | p95 dentro da meta |

Use **dados fictícios**, nunca dados reais de clientes (LGPD, SIS-10).

## 10. Como levar isso ao debate (GES-02)

1. Abra com **a pergunta de negócio** (custo de parar a fábrica, prazo do pedido), não com tecnologia.
2. Apresente **3 opções** e o trade-off de cada (seção 5).
3. Mostre **sua hipótese** e os **gatilhos de revisão** (seção 6).
4. Peça os **números** (seção 7) como condição para fechar.
5. Transforme em **ADR** e **protótipo** com critério de sucesso.

## Erros comuns neste caso

- Escolher microsserviços "porque é moderno", com time pequeno.
- Reescrever o comercial que já funciona.
- Colocar arquivos CAD no banco de dados.
- Ligar os sistemas pelo **banco compartilhado** (acoplamento oculto).
- Esquecer o **offline** do vendedor e o **chão de fábrica sem internet**.
- Decidir sem números.

## Exercícios

1. Preencha a seção 4 com **números reais** da Comber e reordene as prioridades.
2. Defina o **evento** e o **contrato** (campos) de `PedidoAprovado` entre comercial e validação.
3. Desenhe o diagrama C4 nível 2 (contêineres) no Excalidraw (SIS-09), com legenda.
4. Escreva o ADR-001 em uma página, com 3 alternativas e os gatilhos de revisão.
5. Liste 3 riscos do plano e como o protótipo (seção 9) reduz cada um.

## Para memorizar

- Comece pelas **características e números**, não pelo estilo.
- Para time pequeno e consistência forte, **monolito modular** costuma ganhar; distribua **quando um gatilho real aparecer**.
- **Integre** o que já funciona (comercial), não reescreva.
- Arquivos grandes em **object storage**; metadados no **banco**.
- Toda decisão vira **ADR + protótipo + gatilho de revisão**.

Próximo: este é o fechamento da trilha de sistemas; volte ao índice em `00-LEIA-ME-trilha.md`.

## Aprofundamentos (estudos que detalham cada decisão deste caso)

| Decisão do caso | Estudo para aprofundar |
|---|---|
| Avaliar as opções com método (ATAM leve) | SIS-12 |
| Modernizar/integrar o comercial existente (Strangler, ACL) | SIS-15 |
| Se um dia extrair serviços: resiliência e dados por serviço | SIS-16 |
| Contrato da API e dos eventos entre sistemas | SIS-17, SIS-18 |
| Eventos, Outbox, Saga entre pedido, validação, PCP e expedição | SIS-19, SIS-20 |
| Arquivos CAD e dados em escala | SIS-08, SIS-22 |
| Segurança, identidade e LGPD do sistema | SIS-24, SIS-25, SIS-26 |
| Hospedagem, containers e entrega | OPS-01, OPS-02, OPS-04, OPS-09 |
| Observabilidade e SLO do chão de fábrica | OPS-10, OPS-13 |
| Internet instável e edge | OPS-15 |
| Levar a decisão à diretoria (business case e apresentação) | GES-07, GES-08 |
