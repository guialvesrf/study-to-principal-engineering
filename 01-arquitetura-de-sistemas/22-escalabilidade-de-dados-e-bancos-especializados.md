# SIS-22 · Escalabilidade de dados e bancos especializados

> **Resumo:** quando um banco único não aguenta mais, você precisa **escalar dados**: ler de réplicas, particionar (*sharding*), cachear ou usar bancos especializados (wide-column, grafo, cache). Cada passo troca **simplicidade por capacidade**, e o Teorema CAP/PACELC explica o que se perde. Este estudo aprofunda SIS-06 com a mecânica de escala, três bancos especializados (Cassandra, Neo4j, Redis) e a regra de ouro do *polyglot persistence*: **só adicione um banco quando a dor for medida**.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-06 (escolher banco) e SIS-02 (medir características).

## Glossário

| Termo | Em português claro |
|---|---|
| **Réplica de leitura** | Cópia do banco que atende só consultas, aliviando o principal |
| **Sharding** | Dividir os dados em pedaços (shards) distribuídos em vários servidores |
| **Chave de partição** | Campo que decide em qual shard um registro vai |
| **Consistent hashing** | Técnica que distribui chaves entre nós e minimiza remanejamento ao adicionar/remover nós |
| **Hot partition** | Partição que recebe tráfego desproporcional e vira gargalo |
| **CAP** | Em caso de partição de rede, escolha entre consistência e disponibilidade |
| **PACELC** | Estende o CAP: sem partição, escolha entre latência e consistência |
| **Quórum** | Maioria de réplicas que precisa concordar numa leitura/escrita |
| **Wide-column** | Banco de colunas largas, modelado por consulta (ex.: Cassandra) |
| **Grafo** | Banco de nós e relações, bom para conexões (ex.: Neo4j) |
| **Cache-aside** | A aplicação consulta o cache e, se faltar, busca no banco e preenche o cache |
| **Polyglot persistence** | Usar bancos diferentes para necessidades diferentes |

## 1. A escada da escalabilidade de dados

**Analogia da biblioteca:** primeiro você arruma melhor as estantes (índices), depois abre uma sala de leitura com cópias (réplicas), depois divide o acervo entre prédios (sharding). Cada passo custa mais.

| Degrau | O que faz | Custo/complexidade | Quando |
|---|---|---|---|
| 0. Otimizar | Índices, queries, `EXPLAIN`, paginação | Baixo | **Sempre primeiro** |
| 1. Escalar verticalmente | Máquina maior | Baixo | Enquanto couber e fizer sentido financeiro |
| 2. Cache | Redis/memória na frente do banco | Médio | Leitura repetitiva |
| 3. Réplicas de leitura | Consultas vão para cópias | Médio | Leitura >> escrita |
| 4. Separar leitura de relatório (OLAP) | Banco/réplica analítico (SIS-23) | Médio | Relatórios pesados atrapalham o operacional |
| 5. Particionamento (partições na mesma instância) | Divide tabela grande por faixa/data | Médio | Tabelas gigantes, expurgo por período |
| 6. Sharding | Divide dados entre servidores | **Alto** | Escrita ou volume além de um nó |
| 7. Banco especializado | Cassandra, grafo, série temporal | Alto (operar +1 tecnologia) | Padrão de acesso que o relacional não atende bem |

> Regra de Staff: **meça antes de subir de degrau**. Muitas empresas chegam ao degrau 6 sem ter passado pelo 0.

## 2. Réplicas, particionamento e sharding

### 2.1 Réplicas de leitura

- **Replicação assíncrona:** a réplica pode estar **atrasada** (*replication lag*). Uma leitura logo após uma escrita pode ver o dado antigo.
- **Armadilha clássica:** o usuário grava e, ao recarregar, não vê o dado. Soluções: ler do primário logo após escrever (*read-your-writes*) ou aceitar o atraso onde for tolerável.
- **Alta disponibilidade ≠ escala:** réplica também serve para *failover* (OPS-14), mas são objetivos diferentes.

### 2.2 Sharding: escolher a chave é a decisão mais cara

| Estratégia | Como | Ponto forte | Ponto fraco |
|---|---|---|---|
| **Por faixa** | `A–M` no shard 1, `N–Z` no 2 | Consultas por faixa | Risco de *hot partition* |
| **Por hash** | `hash(chave) mod N` | Distribuição uniforme | Remanejamento caro ao mudar N |
| **Consistent hashing** | Anel de hash com nós virtuais | Adicionar nó move pouca coisa | Mais complexo |
| **Por diretório** | Tabela diz onde cada chave está | Flexível | Ponto único de consulta |
| **Por tenant/cliente** | Cada cliente num shard | Isolamento e conformidade | Clientes grandes desbalanceiam |

**Boa chave de partição:** alta cardinalidade, distribuição uniforme e presente nas consultas mais frequentes.
**Má chave:** data atual (toda escrita cai no mesmo shard), status (poucos valores), ou um cliente gigante.

### 2.3 O custo do sharding (o que deixa de existir)

- JOINs entre shards viram **trabalho da aplicação**.
- Transações entre shards exigem *saga* ou 2PC (SIS-20).
- Mudar a chave depois é uma **migração dolorosa**.
- Consultas globais (agregações) precisam de outro caminho (SIS-23).

## 3. CAP e PACELC na prática

### 3.1 CAP sem mistério

Quando a rede **entre nós se parte** (inevitável em sistemas distribuídos), você escolhe:

| Escolha | Comportamento | Exemplo prático |
|---|---|---|
| **CP** (consistência) | Recusa responder se não tem certeza | Saldo bancário: prefere erro a mostrar valor errado |
| **AP** (disponibilidade) | Responde sempre, talvez com dado velho | Contador de curtidas, catálogo de produtos |

> "CA" não existe em sistema distribuído com rede real: partição acontece. CAP não é "escolha 2 de 3" permanente; é o que fazer **durante a falha**.

### 3.2 PACELC: o que acontece quando tudo está bem

**P**artition → **A**vailability ou **C**onsistency; **E**lse (sem partição) → **L**atency ou **C**onsistency.
Mesmo sem falha, consistência forte exige coordenar réplicas, o que **custa latência**.

| Sistema (comportamento típico, verifique a versão/configuração) | Em partição | Sem partição |
|---|---|---|
| PostgreSQL com réplica síncrona | CP | Consistência (latência maior) |
| Cassandra (consistência ajustável) | AP por padrão | Latência (ajustável para consistência) |
| DynamoDB (leitura eventual padrão) | AP | Latência |
| Banco distribuído "NewSQL" | CP | Consistência |

### 3.3 Níveis de consistência

| Nível | Significado | Exemplo |
|---|---|---|
| **Forte (linearizável)** | Toda leitura vê a última escrita | Saldo, estoque reservado |
| **Eventual** | Réplicas convergem depois de um tempo | Feed, contadores, busca |
| **Quórum** | Maioria (R + W > N) garante ver a última escrita | Cassandra com `QUORUM` |
| **Causal / sessão** | Respeita ordem de causa e efeito / do próprio usuário | "Leia suas escritas" |

**Regra prática:** consistência **por dado**, não por sistema. O saldo é forte; o contador de visitas é eventual.

## 4. Wide-column: Cassandra

**Analogia do arquivo por gaveta:** cada gaveta (partição) guarda tudo que você consulta junto, ordenado. Você desenha as gavetas **a partir das perguntas**, não dos dados.

### 4.1 Modelo mental

| Conceito | Significado |
|---|---|
| **Partition key** | Define o nó/partição; todas as linhas com a mesma chave ficam juntas |
| **Clustering key** | Ordena as linhas **dentro** da partição |
| **Modelagem orientada à consulta** | Uma tabela por consulta (duplicar dado é normal) |
| **Escrita rápida** | *Write path* em memória + log, depois flush; ótima para ingestão |
| **Consistência ajustável** | `ONE`, `QUORUM`, `ALL` por operação |

```cql
-- Eventos de sensores de máquinas (fictício): consulta = "últimas leituras de uma máquina".
CREATE TABLE leituras_por_maquina (
  maquina_id   text,            -- chave de partição: agrupa por máquina
  dia          date,            -- parte da chave: limita o tamanho da partição
  ts           timestamp,       -- chave de clustering: ordena por tempo
  temperatura  double,
  vibracao     double,
  PRIMARY KEY ((maquina_id, dia), ts)
) WITH CLUSTERING ORDER BY (ts DESC);

-- Consulta atendida diretamente (sem JOIN, sem varredura):
-- SELECT * FROM leituras_por_maquina WHERE maquina_id = ? AND dia = ? LIMIT 100;
```

### 4.2 Quando usar e quando evitar

| Use | Evite |
|---|---|
| Altíssimo volume de **escrita** (telemetria, eventos, logs, histórico) | Consultas ad hoc e relatórios variados |
| Disponibilidade multi-datacenter | Transações multi-linha e JOINs |
| Padrões de acesso conhecidos e estáveis | Time sem experiência (operação é exigente) |
| Dados com TTL | Volume pequeno (um Postgres resolve) |

## 5. Grafos: Neo4j

**Analogia do mapa de metrô:** o valor está nas **conexões** e em perguntas como "quantas paradas até lá?". Em SQL isso vira JOINs encadeados lentos; no grafo é navegar relações.

| Conceito | Significado |
|---|---|
| **Nó** | Entidade (Pessoa, Conta, Peça) |
| **Relação** | Ligação com tipo e direção (`TRANSFERIU_PARA`, `COMPOE`) |
| **Propriedades** | Atributos de nós e relações |
| **Cypher** | Linguagem de consulta por padrões visuais |

### Caso 1: antifraude (fintech)

```cypher
// Contas que compartilham o mesmo dispositivo com uma conta sinalizada (até 2 saltos).
MATCH (c:Conta {id: $contaId})-[:USOU]->(d:Dispositivo)<-[:USOU]-(outra:Conta)
WHERE outra.id <> c.id
RETURN DISTINCT outra.id AS contaRelacionada, count(d) AS dispositivosEmComum
ORDER BY dispositivosEmComum DESC
LIMIT 20;
```

### Caso 2: estrutura de produto (BOM), indústria

```cypher
// Todas as peças (em qualquer nível) que compõem o produto "$produtoId".
MATCH (p:Produto {id: $produtoId})-[:COMPOE*1..10]->(peca:Peca)
RETURN peca.codigo, peca.descricao
ORDER BY peca.codigo;
```

Também serve para **"onde é usado"** (impacto de trocar uma peça), recomendação e dependências entre sistemas.
**Atenção:** o grafo costuma ser **derivado** de uma fonte da verdade (relacional); parâmetros (`$produtoId`) evitam injeção, como no SQL parametrizado. Para BOM de poucos níveis, o PostgreSQL com consultas recursivas (`WITH RECURSIVE`) frequentemente basta: **prove a dor antes**.

## 6. Cache: Redis

### 6.1 Estruturas úteis

| Estrutura | Uso |
|---|---|
| **String** com TTL | Cache de resposta, sessão |
| **Hash** | Objeto com campos |
| **Lista / Stream** | Filas leves, eventos (atenção à durabilidade) |
| **Set / Sorted Set** | Unicidade, ranking, janelas de tempo |
| **Contadores** (`INCR`) | Limite de requisições (rate limit, SIS-18) |

### 6.2 Estratégias de cache

| Estratégia | Como funciona | Vantagem | Risco |
|---|---|---|---|
| **Cache-aside** | App lê o cache; se faltar, lê o banco e grava no cache | Simples, resiliente | Primeira leitura lenta; dado pode ficar velho |
| **Write-through** | Escreve no cache e no banco juntos | Cache sempre atual | Escrita mais lenta |
| **Write-behind** | Escreve no cache e grava no banco depois | Escrita rápida | **Pode perder dado** se o cache cair |

```ts
// cache-aside com TTL e proteção simples contra "stampede" (muitos pedidos ao mesmo tempo).
async function buscarProduto(id: string): Promise<Produto> {
  const chave = `produto:${id}`;
  const emCache = await redis.get(chave);
  if (emCache) return JSON.parse(emCache);

  // Lock curto: só uma requisição recarrega; as outras esperam e releem o cache.
  const travou = await redis.set(`lock:${chave}`, "1", { NX: true, EX: 10 });
  if (!travou) { await dormir(100); return buscarProduto(id); }

  try {
    const produto = await repositorio.buscarPorId(id);      // consulta parametrizada no banco
    await redis.set(chave, JSON.stringify(produto), { EX: 300 }); // TTL de 5 min
    return produto;
  } finally {
    await redis.del(`lock:${chave}`);
  }
}
```

### 6.3 Invalidação (o problema difícil)

- **TTL curto:** simples, aceita pequena defasagem.
- **Invalidar na escrita:** apague a chave ao atualizar o dado.
- **Evento:** publique "ProdutoAlterado" e invalide (SIS-19).
- **Nunca** dependa do cache como única cópia de um dado importante.

### 6.4 Redis como lock ou fila: cuidado

Locks distribuídos com Redis têm armadilhas (expiração no meio da tarefa, falha de relógio, failover). Para **correção** (ex.: não debitar duas vezes), use **transação/constraint no banco**. Para filas **duráveis**, prefira um broker (RabbitMQ/Kafka/SQS, SIS-19). Redis é excelente para **eficiência**, não como árbitro de verdade.

## 7. Polyglot persistence sem exagero

**Analogia da cozinha:** uma faca de chef resolve 90% das tarefas; ter 12 facas especializadas só vale em restaurante grande, e alguém precisa afiá-las todas.

| Pergunta | Se a resposta é "não", fique no relacional |
|---|---|
| A dor foi **medida** (latência, custo, limite)? | |
| Otimização, índices, cache e réplicas já foram usados? | |
| O padrão de acesso é realmente **incompatível** com SQL? | |
| Há quem **opere** o novo banco (backup, upgrade, incidentes)? | |
| Há **fonte única da verdade** definida e processo para sincronizar derivados? | |

**Custo de operar N bancos:** N× backups (OPS-14), N× monitoramento (OPS-10), N× segurança (SIS-25), N× conhecimento no time e consistência entre eles.

**Regra:** um banco é a **fonte da verdade**; os demais são **derivados** (cache, índice de busca, grafo, analítico), reconstruíveis a partir dela por eventos ou CDC (SIS-20).

## 8. Matriz de decisão por padrão de acesso

| Padrão de acesso dominante | Opção natural | Alternativa |
|---|---|---|
| Transações, relacionamentos, relatórios simples | PostgreSQL | MariaDB/MySQL |
| Leitura repetitiva de dado quase estático | Cache (Redis) na frente | Réplica de leitura |
| Ingestão massiva de eventos com consulta por chave+tempo | Cassandra / série temporal | PostgreSQL particionado |
| Navegar conexões multi-nível | Grafo | `WITH RECURSIVE` no Postgres |
| Busca textual e filtros | Motor de busca (OpenSearch) | `tsvector` no Postgres |
| Análises históricas pesadas | Colunar/lakehouse (SIS-23) | Réplica de leitura |
| Chave-valor com escala horizontal gerenciada | DynamoDB (SIS-21) | Cassandra |

### ADR de exemplo

```markdown
# ADR-031: Manter PostgreSQL como fonte da verdade e adicionar Redis apenas para cache de catálogo

- Data: 22/12/2026 · Status: Proposta
- Contexto: p95 da consulta de catálogo está em 900 ms (meta: 200 ms) com 95% de leituras repetidas.
- Decisão: cache-aside no Redis, TTL de 5 min, invalidação por evento ProdutoAlterado.
- Alternativas: réplica de leitura (rejeitada: não resolve latência por repetição); mover o catálogo para NoSQL (rejeitada: custo de migração alto, sem ganho comprovado).
- Consequências: (+) latência cai; (-) novo componente a operar; (!) dado pode ficar até 5 min defasado no catálogo (aceito pelo negócio).
- Validação: teste de carga com meta p95 < 200 ms; gatilho de revisão se a taxa de acerto do cache ficar < 70%.
```

## Erros comuns

- Fazer *sharding* antes de otimizar índices e consultas.
- Escolher chave de partição que gera *hot partition*.
- Ler de réplica logo após escrever e achar que "o sistema perdeu o dado".
- Tratar Redis como banco de verdade ou como árbitro de locks de correção.
- Adotar Cassandra/Neo4j por curiosidade, sem padrão de acesso que justifique.
- Aplicar consistência forte a tudo, ou eventual a tudo.
- Não definir quem é a fonte da verdade quando há bancos derivados.

## Exercícios

1. Para uma fintech com 5 mil escritas/s, escolha uma chave de partição para transferências e justifique contra *hot partition*.
2. Classifique em CP ou AP, com justificativa: saldo, extrato recente, contagem de acessos, estoque reservado.
3. Modele uma tabela Cassandra para a consulta "pedidos de um cliente nos últimos 30 dias".
4. Escreva a consulta Cypher e a alternativa `WITH RECURSIVE` para "onde esta peça é usada". Qual você escolheria para 3 níveis de estrutura?
5. Escreva um ADR de 5 linhas para adicionar (ou **não** adicionar) um banco especializado no seu cenário.

## Para memorizar

- Escada: **otimizar → cache → réplicas → particionar → sharding → especializado**.
- CAP é o que fazer **durante a falha**; PACELC inclui o custo de consistência **sem falha**.
- Consistência **por dado**, não por sistema.
- Sharding: a **chave** é a decisão mais cara e mais difícil de mudar.
- Polyglot só com **dor medida**, **dono operacional** e **fonte única da verdade**.

## Aplicação ao cenário industrial (hipótese)

Para comercial → engenharia → PCP → logística, o **PostgreSQL** como fonte da verdade tende a bastar com folga para volumes de sistema interno (SIS-28); a escada deve parar nos degraus 0 a 3 até haver números que provem o contrário. Um **grafo** só se justificaria se a estrutura de produto (BOM) ficar profunda e as consultas de "onde é usado" ficarem lentas (antes, teste `WITH RECURSIVE`). **Telemetria de máquinas** do chão de fábrica (se existir) é o candidato natural a série temporal ou wide-column, separado do transacional. **Cache** pode aliviar catálogos e tabelas de preço lidos pelo app de vendedores. Valide com números reais: volume de eventos, tamanho do BOM e usuários simultâneos.

Próximo: SIS-23 · Data Mesh e Lakehouse
