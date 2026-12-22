# SIS-23 · Data Mesh e Lakehouse (arquitetura de dados analíticos)

> **Resumo:** os dados que **operam** o negócio (OLTP) e os dados que **explicam** o negócio (OLAP) têm necessidades diferentes. Este estudo mostra como organizar a parte analítica: *data warehouse*, *data lake* e *lakehouse*; como mover dados (ETL, ELT, CDC, streaming); e o **Data Mesh**, uma proposta organizacional em que cada domínio é dono dos seus dados como **produto**. Também mostra quando Data Mesh é exagero e um roteiro mínimo para uma empresa pequena começar.

**Tempo estimado:** 2h30 · **Pré-requisito:** SIS-06 (banco), SIS-07 (integração) e SIS-22 (escala de dados).

## Glossário

| Termo | Em português claro |
|---|---|
| **OLTP** | Banco do dia a dia: muitas transações pequenas (pedido, pagamento) |
| **OLAP** | Análise: poucas consultas enormes sobre histórico (faturamento por mês) |
| **Data warehouse** | Repositório organizado e modelado para análise (esquema definido antes) |
| **Data lake** | Armazém de dados brutos em vários formatos (arquivos), esquema aplicado na leitura |
| **Lakehouse** | Combina o lake barato com recursos de warehouse (transação, esquema, qualidade) |
| **Formato de tabela aberta** | Camada sobre arquivos que dá transação e versionamento (Delta Lake, Apache Iceberg, Apache Hudi) |
| **Medallion** | Camadas bronze (bruto), prata (limpo), ouro (pronto para negócio) |
| **ETL / ELT** | Extrair-Transformar-Carregar / Extrair-Carregar-Transformar |
| **CDC** | *Change Data Capture*: capturar mudanças do banco operacional |
| **Data product** | Dado tratado como produto: dono, contrato, qualidade, documentação |
| **Data Mesh** | Arquitetura/organização de dados descentralizada, por domínio |
| **Linhagem (lineage)** | Rastro de onde o dado veio e por onde passou |
| **Catálogo de dados** | Inventário pesquisável dos dados disponíveis |

## 1. OLTP × OLAP: por que separar

**Analogia da cozinha e da contabilidade:** a cozinha (OLTP) precisa atender pedidos rápido; a contabilidade (OLAP) revisa o mês inteiro. Se a contabilidade resolver somar tudo no meio do almoço, a cozinha para.

| | OLTP (operacional) | OLAP (analítico) |
|---|---|---|
| Operação | Inserir/atualizar poucos registros | Ler e agregar milhões |
| Latência | Milissegundos | Segundos a minutos |
| Modelo | Normalizado | Desnormalizado/dimensional |
| Usuários | Aplicação | Analistas, BI, ciência de dados |
| Armazenamento | Por linha | Por **coluna** |
| Exemplo | PostgreSQL do sistema de PCP | Warehouse/lakehouse do BI |

**Consequência:** relatórios pesados sobre o banco operacional degradam o sistema (SIS-22, degrau 4). Separe com réplica de leitura no começo e com ambiente analítico quando crescer.

## 2. Warehouse, lake e lakehouse

| | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|
| Dado | Estruturado e modelado | Qualquer formato, bruto | Qualquer formato, com camada de gestão |
| Esquema | Antes de gravar (*schema on write*) | Na leitura (*schema on read*) | Ambos, com evolução controlada |
| Custo de armazenamento | Maior | Baixo (arquivos em object storage) | Baixo |
| Governança/qualidade | Forte | Fraca (risco de "pântano de dados") | Forte (transações, versão, esquema) |
| Bom para | BI e relatórios | Dados brutos, ML, arquivos | Os dois mundos |
| Exemplos de tecnologia | BigQuery, Redshift, Snowflake, ClickHouse | Object storage + arquivos Parquet | Delta Lake, Iceberg, Hudi sobre object storage |

Os **formatos de tabela aberta** (Delta, Iceberg, Hudi) trazem ao lake: transações ACID, *time travel* (consultar versão antiga), evolução de esquema e atualização de linhas. Confirme na documentação o suporte de cada motor de consulta antes de escolher.

### Arquitetura medallion

```mermaid
flowchart LR
    F1[Banco operacional<br/>PostgreSQL] -->|CDC / carga| B[(Bronze<br/>dado bruto, como veio)]
    F2[Arquivos e APIs<br/>externas] --> B
    B -->|limpeza, tipos, deduplicação| S[(Prata<br/>dado confiável)]
    S -->|regras de negócio, agregações| O[(Ouro<br/>tabelas prontas p/ negócio)]
    O --> BI[Painéis de BI]
    O --> ML[Modelos / análises]
```

| Camada | Conteúdo | Regra |
|---|---|---|
| **Bronze** | Cópia fiel da origem | Imutável; permite reprocessar |
| **Prata** | Limpo, tipado, sem duplicata, com chaves | Qualidade verificada por testes |
| **Ouro** | Métricas e tabelas de negócio (ex.: lead time por pedido) | Documentado, com dono e contrato |

## 3. Como mover dados

| Padrão | Como funciona | Vantagem | Cuidado |
|---|---|---|---|
| **ETL** | Transforma **antes** de carregar | Carga já limpa | Transformação em servidor próprio, mais rígido |
| **ELT** | Carrega bruto e transforma **dentro** do analítico | Flexível, reprocessável | Exige poder de processamento no destino |
| **Lote (batch)** | Carga periódica (noturna/horária) | Simples | Dado defasado |
| **CDC** | Lê o log de mudanças do banco (ex.: Debezium, ver SIS-20) | Quase tempo real, sem pesar no operacional | Operação do conector, esquema evolutivo |
| **Streaming** | Fluxo contínuo de eventos (Kafka, ver SIS-19) | Tempo real | Complexidade e custo |

**Regra de Staff:** comece com **lote noturno**. Suba para CDC/streaming quando uma decisão de negócio realmente exigir dado em minutos.

### Exemplo simples de modelo ELT em SQL (transformação prata → ouro)

```sql
-- Tabela ouro: lead time médio por mês (dado fictício). Roda no ambiente analítico.
CREATE TABLE ouro.lead_time_mensal AS
SELECT
  date_trunc('month', p.liberado_em)                         AS mes,
  count(*)                                                   AS pedidos,
  avg(extract(epoch FROM (p.expedido_em - p.aprovado_em)) / 86400.0) AS lead_time_dias
FROM prata.pedidos p
WHERE p.expedido_em IS NOT NULL
GROUP BY 1;
-- Ferramentas como dbt versionam e testam transformações como essa (not_null, unique, relationships).
```

## 4. Data Mesh

### 4.1 O problema que ele ataca

Em empresas grandes, um **time central de dados** vira gargalo: todos os domínios mandam pedidos, ele não conhece o negócio de cada um, e a qualidade piora. Data Mesh (Zhamak Dehghani) propõe **descentralizar com regras comuns**.

### 4.2 Os quatro princípios

| Princípio | Significado | Exemplo |
|---|---|---|
| **1. Propriedade por domínio** | Quem produz o dado é dono dele e responde pela qualidade | O time de Logística é dono dos dados de expedição |
| **2. Dados como produto** | O dado tem usuários, contrato, documentação, SLO e suporte | "Entregas por transportadora" como produto com versão |
| **3. Plataforma de dados self-service** | Plataforma comum que facilita criar e publicar produtos | Ferramentas de ingestão, catálogo e qualidade prontas (ver OPS-18) |
| **4. Governança federada e computacional** | Regras globais (segurança, privacidade, padrões) automatizadas, com representantes dos domínios | Política que bloqueia publicar dado sem classificação LGPD |

### 4.3 O que é um data product

| Elemento | O que deve ter |
|---|---|
| **Dono** | Pessoa/time responsável e canal de suporte |
| **Contrato** | Esquema, semântica de campos, versão e política de mudança (ver SIS-17) |
| **SLO** | Frescor ("atualizado até 6h"), completude, disponibilidade |
| **Qualidade** | Testes automatizados e métricas publicadas |
| **Catálogo** | Descrição, exemplos, classificação, linhagem |
| **Acesso** | Quem pode ver, com base legal quando há dado pessoal |

```yaml
# Contrato de um data product (exemplo ilustrativo, formato livre)
produto: entregas_por_transportadora
versao: 1.2.0
dono: time-logistica
descricao: Entregas concluídas por transportadora e dia.
slo:
  frescor_maximo_horas: 6
  completude_minima_pct: 99
esquema:
  - { campo: data_entrega,      tipo: date,    obrigatorio: true }
  - { campo: transportadora_id, tipo: string,  obrigatorio: true }
  - { campo: entregas,          tipo: integer, obrigatorio: true }
classificacao: interno       # sem dado pessoal
retencao_meses: 36
```

### 4.4 Quando Data Mesh é exagero

| Sinal | Leitura |
|---|---|
| Poucos times, uma só equipe de TI | **Exagero**: um lakehouse simples basta |
| Poucos domínios e fontes de dados | Exagero |
| Sem plataforma nem cultura de dono do dado | Vai virar caos descentralizado |
| Muitos domínios, vários times de dados, gargalo central comprovado | **Candidato** |
| Dados críticos e regulados com ownership claro | Candidato |

> Data Mesh é principalmente **organizacional**, não uma ferramenta. Comprar tecnologia sem mudar responsabilidades não é Data Mesh.

## 5. Governança, catálogo e qualidade

### 5.1 Catálogo e linhagem

- **Catálogo:** inventário pesquisável (o que existe, quem é dono, qual a classificação).
- **Linhagem:** de qual tabela veio cada coluna do relatório; essencial para auditar e para avaliar impacto de uma mudança.
- Ferramentas (conceito): DataHub, OpenMetadata, catálogos da própria nuvem. Avalie pelo que seu time consegue manter.

### 5.2 Qualidade de dados

| Dimensão | Teste típico |
|---|---|
| **Completude** | Campo obrigatório sem nulos |
| **Unicidade** | Sem duplicatas na chave |
| **Validade** | Valores dentro do domínio (status conhecido, valor ≥ 0) |
| **Consistência** | Chave estrangeira existe na tabela referenciada |
| **Frescor** | Última carga dentro do SLO |

**Observabilidade de dados:** alertas quando o volume cai de repente, o frescor estoura ou o esquema muda (mesma lógica de OPS-10, aplicada aos dados).

## 6. LGPD em analytics

Informação geral; **valide com jurídico/DPO** (SIS-26).

- **Minimização:** leve para o analítico só o que a análise precisa.
- **Pseudonimização:** troque identificadores por chaves substitutas; guarde a tabela de correspondência separada e protegida.
- **Anonimização:** quando irreversível, deixa de ser dado pessoal; é difícil de garantir, pois a reidentificação por combinação de campos é possível.
- **Retenção:** defina prazo e expurgo automatizado também no lake (arquivos bronze imutáveis exigem estratégia de eliminação).
- **Controle de acesso por coluna/linha** e mascaramento para quem não precisa ver o dado pessoal.
- **Finalidade:** o uso analítico deve ser compatível com a finalidade informada ao titular.

## 7. Exemplos por setor

| Setor | Pergunta analítica | Dados | Cuidado |
|---|---|---|---|
| **Fintech** | Quais padrões antecedem fraude? | Transações, dispositivos, histórico | Dado pessoal e sigilo bancário; acesso restrito; pseudonimizar |
| **Medtech** | Tempo médio de espera por especialidade | Agenda, atendimentos | Dado de saúde é **sensível**; agregue e anonimize |
| **Indústria** | OEE (eficiência global do equipamento), lead time, rendimento por lote | PCP, apontamentos, expedição | Definir **uma definição única** de cada métrica com o negócio |

## 8. Roteiro mínimo para uma empresa pequena

1. **Liste 5 perguntas de negócio** que hoje custam horas para responder.
2. **Réplica de leitura** do PostgreSQL para relatórios (sem afetar a operação).
3. **Visões SQL** (views) para as 5 perguntas; painel simples de BI.
4. **Carga noturna** para um schema analítico separado (pode ser o mesmo servidor no início).
5. **Testes de qualidade** nas tabelas críticas (não nulo, único, relações) com dbt ou SQL agendado.
6. **Catálogo mínimo:** uma página com tabelas, dono e significado das métricas.
7. Só então avaliar **lakehouse/warehouse gerenciado** e, bem depois, ideias de Data Mesh.

## Erros comuns

- Rodar relatórios pesados no banco operacional.
- Montar um data lake sem governança (pântano de dados).
- Adotar Data Mesh numa empresa de um time só.
- Não ter definição única de métricas ("o que é lead time?" depende de quem responde).
- Levar dado pessoal bruto ao analítico sem necessidade nem controle de acesso.
- Comprar ferramenta antes de definir perguntas de negócio.
- Streaming em tempo real onde um lote diário atenderia.

## Exercícios

1. Escreva a definição formal e a consulta de **lead time** (do pedido aprovado até a expedição) e valide com um colega de negócio.
2. Desenhe (Mermaid) as camadas bronze/prata/ouro para o fluxo de pedidos do seu cenário.
3. Redija o contrato (YAML) de um data product do seu domínio, com SLO de frescor.
4. Liste três sinais que justificariam migrar de lote noturno para CDC.
5. Para dados de saúde (medtech), proponha como pseudonimizar uma análise de tempo de espera.

## Para memorizar

- Separe **OLTP** de **OLAP** para um não atrapalhar o outro.
- Lakehouse = lake barato + garantias de warehouse (transação, esquema, versão).
- Medallion: **bronze** (bruto) → **prata** (confiável) → **ouro** (negócio).
- Data Mesh é **organizacional**: domínio dono, dado como produto, plataforma self-service, governança federada.
- Para empresa pequena: **réplica + views + carga noturna + testes** antes de qualquer malha.

## Aplicação ao cenário industrial (hipótese)

Para comercial → engenharia → PCP → logística/expedição, as perguntas analíticas prováveis são: lead time por etapa, gargalos de validação comercial×engenharia, aderência do plano de PCP, atrasos de expedição e comissão versus margem. O caminho mínimo é uma **réplica de leitura** do banco do novo sistema, mais um schema analítico com **carga noturna** do comercial existente (via API/exportação, SIS-07), unidos por chaves de pedido e cliente. Data Mesh só faria sentido se, no futuro, cada área virar um time com plataforma de dados própria; hoje seria exagero. Pontos a validar: quais decisões precisam de dado em tempo real, quem é o dono de cada métrica e quais dados pessoais de clientes entram no analítico (SIS-26).

Próximo: SIS-24 · Threat modeling (STRIDE), trust boundaries e Zero Trust
