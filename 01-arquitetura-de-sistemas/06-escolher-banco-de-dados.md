# SIS-06 · Escolher banco de dados

> **Resumo:** banco de dados se escolhe pelo **formato do dado, padrão de acesso e garantias exigidas**, não por moda. Para a maioria dos sistemas de negócio, um **relacional** (PostgreSQL) resolve. Este estudo mostra os tipos de banco, os conceitos de consistência (ACID, CAP), uma matriz de decisão e um ADR de exemplo.

**Tempo estimado:** 2h30 · **Pré-requisito:** SIS-02 (características) e SIS-04 (estilos).

## Glossário

| Termo | Em português claro |
|---|---|
| **ACID** | Atomicidade, Consistência, Isolamento, Durabilidade: garantias de uma transação |
| **BASE** | "Basicamente disponível, estado leve, consistência eventual": alternativa ao ACID |
| **CAP** | Em partição de rede, escolha entre Consistência e Disponibilidade |
| **PACELC** | Estende o CAP: sem partição, escolha entre Latência e Consistência |
| **Índice** | Estrutura que acelera buscas (como o índice de um livro) |
| **Esquema (schema)** | A estrutura rígida de tabelas e colunas |
| **Sharding** | Dividir os dados entre vários servidores |
| **Réplica** | Cópia do banco para leitura ou contingência |
| **Polyglot persistence** | Usar bancos diferentes para necessidades diferentes |
| **OLTP / OLAP** | Operação do dia a dia × análise de grandes volumes |

## 1. Pergunte antes de escolher

1. **Que formato tem o dado?** (tabelas relacionadas, documentos, séries no tempo, grafos, arquivos)
2. **Como será acessado?** (por chave, consultas variadas, agregações, busca textual)
3. **Que garantia exige?** (consistência forte? pode atrasar?)
4. **Qual o volume e crescimento?** (MB, GB, TB; leitura × escrita)
5. **Quem opera?** (time conhece? serviço gerenciado existe?)
6. **Qual o custo?** (licença, nuvem, pessoas)

## 2. Os tipos de banco

### 2.1 Relacional (SQL)

Tabelas, linhas, relacionamentos, transações ACID, JOIN.

| Banco | Pontos fortes | Atenção |
|---|---|---|
| **PostgreSQL** | Completo, robusto, JSON nativo, extensões, ótimo para dados críticos | Exige ajuste fino em volume muito alto |
| **MariaDB / MySQL** | Muito difundido, simples, bom em leitura | Menos recursos avançados que o Postgres |
| **SQLite** | Arquivo único, sem servidor; ótimo para app local/embarcado/testes | Pouca concorrência de escrita; não é para servidor com muitos usuários |

- **Serve:** sistema comercial, financeiro, PCP, estoque, cadastros. **Padrão para 80% dos casos.**
- **Custo:** escala de escrita é vertical primeiro; esquema rígido exige migrações.

### 2.2 Documento (MongoDB, etc.)

Registros em JSON, flexíveis, sem JOIN pesado.

- **Serve:** dados semiestruturados e variáveis (catálogo de produtos com atributos distintos, configurações).
- **Custo:** relacionamentos e consistência entre documentos ficam por conta da aplicação.

### 2.3 Chave-valor / cache (Redis)

Busca ultrarrápida por chave, em memória.

- **Serve:** cache, sessões, filas leves, contadores, limite de requisições.
- **Custo:** memória cara, não é "fonte da verdade" por padrão.

### 2.4 Colunar / analítico (ClickHouse, BigQuery, Redshift)

Otimizado para ler e agregar milhões de linhas.

- **Serve:** relatórios, BI, análise histórica.
- **Custo:** ruim para atualizações linha a linha (não é OLTP).

### 2.5 Séries temporais (TimescaleDB, InfluxDB)

Dados indexados por tempo, com retenção e agregação.

- **Serve:** sensores de máquinas, telemetria, métricas de produção, monitoramento.

### 2.6 Grafo (Neo4j)

Entidades e relações como cidadãos de primeira classe.

- **Serve:** redes de relacionamento, detecção de fraude, recomendações, árvores de materiais muito profundas.

### 2.7 Busca (Elasticsearch / OpenSearch)

Índice de texto e filtros complexos.

- **Serve:** busca por texto livre, autocomplete, logs.
- **Custo:** não é banco primário; mantenha a fonte da verdade em outro lugar.

### 2.8 Armazenamento de objetos (S3 e equivalentes)

Arquivos (blobs) com metadados. Não é banco de consulta. Ver SIS-08.

## 3. ACID × BASE, CAP e PACELC

**Analogia do banco (de dinheiro):** transferir R$ 100,00 entre contas deve debitar **e** creditar, ou nenhum dos dois (atomicidade). Nunca "meio-transferido".

| Propriedade ACID | Garante |
|---|---|
| **A**tomicidade | Tudo ou nada |
| **C**onsistência | Regras (constraints) sempre válidas |
| **I**solamento | Transações simultâneas não se atrapalham |
| **D**urabilidade | Confirmado = não se perde |

**BASE:** abre mão de consistência imediata (dados convergem com o tempo) em troca de disponibilidade e escala.

**CAP:** quando a rede entre os nós **particiona**, você escolhe:
- **CP:** mantém consistência, pode recusar requisições (indisponível).
- **AP:** continua respondendo, pode devolver dado desatualizado.

**PACELC:** mesmo **sem** partição existe o dilema **latência × consistência** (replicar de forma síncrona é mais lento).

| Necessidade | Tendência |
|---|---|
| Saldo, estoque, ordem de produção | Consistência forte (ACID, CP) |
| Feed, contador de visualizações, catálogo | Consistência eventual aceitável (AP) |

### Isolamento de transação (o que você pode ver de outras transações)

| Nível | Evita | Custo |
|---|---|---|
| Read committed | Leitura de dado não confirmado | Baixo (padrão do Postgres) |
| Repeatable read | Dado mudar durante a transação | Médio |
| Serializable | Quase todas as anomalias | Maior contenção e possíveis retries |

Use o nível **mais alto necessário** para regras críticas (ex.: reserva de estoque), com tratamento de conflito.

## 4. Modelagem e índices (o mínimo para não sofrer)

- **Normalize** o dado transacional (evita duplicidade); **desnormalize** com critério para leitura.
- Crie **índice** nas colunas usadas em filtro, junção e ordenação; cada índice **custa escrita** e espaço.
- Use **chaves estrangeiras** e **constraints** (o banco defende a regra melhor que o código).
- **Sempre meça** (`EXPLAIN`) antes de "otimizar".

### Consulta parametrizada (nunca concatene valores)

```ts
// Parâmetros ($1, $2) evitam SQL injection e permitem reaproveitar plano.
// A conexão vem de variável de ambiente, nunca do código.
import { Pool } from "pg";
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

export async function buscarOrdensPorStatus(status: string, limite: number) {
  const { rows } = await pool.query(
    "SELECT id, pedido_id, status FROM ordens WHERE status = $1 ORDER BY criada_em DESC LIMIT $2",
    [status, limite],
  );
  return rows;
}
```

### Transação (tudo ou nada)

```ts
export async function transferir(origem: string, destino: string, centavos: number) {
  const cli = await pool.connect();
  try {
    await cli.query("BEGIN");
    // Débito só ocorre se houver saldo (a condição é parte da consulta)
    const deb = await cli.query(
      "UPDATE contas SET saldo_centavos = saldo_centavos - $1 WHERE id = $2 AND saldo_centavos >= $1",
      [centavos, origem],
    );
    if (deb.rowCount !== 1) throw new Error("Saldo insuficiente");
    await cli.query(
      "UPDATE contas SET saldo_centavos = saldo_centavos + $1 WHERE id = $2",
      [centavos, destino],
    );
    await cli.query("COMMIT");
  } catch (e) {
    await cli.query("ROLLBACK"); // desfaz tudo em caso de erro
    throw e;
  } finally {
    cli.release();
  }
}
```

## 5. Matriz de decisão

Pesos: 1 (pouco importante) a 5 (crítico). Notas: 1 a 5. Multiplique e some. Exemplo para um sistema de **PCP/ordens de produção**.

| Critério | Peso | PostgreSQL | MongoDB | Redis |
|---|---|---|---|---|
| Consistência forte | 5 | 5 | 3 | 2 |
| Relacionamentos (pedido→ordem→item) | 5 | 5 | 2 | 1 |
| Consultas variadas / relatórios | 4 | 5 | 3 | 1 |
| Time já conhece | 4 | 4 | 2 | 3 |
| Flexibilidade de esquema | 2 | 3 | 5 | 4 |
| Custo operacional | 3 | 4 | 3 | 3 |
| **Total** (peso × nota) | | **104** | **64** | **48** |

(PostgreSQL: 25 + 25 + 20 + 16 + 6 + 12 = 104. Ajuste os pesos ao seu caso; o que importa é **o processo explícito**.)

> Se algum número mudar sua conclusão, **discuta o peso**, não a nota. Peso é o que a empresa valoriza.

## 6. Polyglot persistence (bancos diferentes)

Faz sentido quando necessidades são **muito distintas** e há capacidade operacional:

| Necessidade | Banco |
|---|---|
| Dados transacionais | PostgreSQL |
| Cache e sessão | Redis |
| Busca de texto | OpenSearch |
| Telemetria de máquinas | TimescaleDB |
| Arquivos (CAD, PDF) | Object storage |

**Regra:** comece com **um** banco (relacional) e adicione outro **quando houver necessidade medida**. Cada banco novo é mais backup, monitoramento e conhecimento.

## 7. Banco por serviço × compartilhado

| Modelo | Vantagens | Riscos |
|---|---|---|
| **Banco compartilhado** (monolito) | Transação única, JOINs, simples | Acoplamento por tabelas |
| **Schema por módulo** (monolito modular) | Fronteiras claras, ainda 1 banco | Exige disciplina (sem JOIN entre módulos) |
| **Banco por serviço** | Autonomia total | Sem JOIN/transação entre serviços; relatórios difíceis |

**Nunca** deixe dois serviços lerem/escreverem nas mesmas tabelas: vira acoplamento invisível.

## 8. Migrações seguras

Alterar esquema é onde sistemas caem. Boas práticas:

1. **Versione** as migrações (arquivos numerados no repositório).
2. Faça em **etapas compatíveis** (expandir → migrar dados → contrair):
   - adicionar coluna nova (nullable) → aplicar código que escreve nas duas → preencher histórico → ler da nova → remover a antiga.
3. **Teste em cópia** dos dados antes de produção.
4. **Backup** antes e plano de reversão.
5. Evite travar tabelas grandes em horário de pico (índices *concurrently* no Postgres).
6. **Sinalize operações destrutivas** (`DROP`, `DELETE` sem `WHERE`, `TRUNCATE`): exigem revisão e backup.

## 9. Exemplo de ADR

```markdown
# ADR-012: PostgreSQL como banco principal do sistema de PCP

- Data: 22/12/2026
- Status: Proposta
- Contexto: Ordens de produção ligam pedido, projeto e estoque; estoque não pode ficar negativo.
  Drivers: consistência forte (A/A), auditabilidade, relatórios variados. Time conhece SQL.
- Decisão: PostgreSQL gerenciado, um schema por módulo, transações ACID para reserva de estoque.
- Alternativas: MongoDB (flexível, mas relacionamentos e consistência na aplicação);
  banco por serviço (prematuro: ainda monolito modular).
- Consequências: (+) integridade e relatórios simples; (+) uma tecnologia para operar;
  (-) escala de escrita vertical primeiro; (-) migrações exigem cuidado.
- Gatilhos de revisão: > 2.000 escritas/s sustentadas; tabela de eventos > 500 GB.
- Como validamos: teste de concorrência de reserva de estoque com 0 divergências.
```

## Erros comuns

| Erro | Efeito |
|---|---|
| Escolher NoSQL "porque escala" sem necessidade | Perde integridade e JOIN, ganha problemas de consistência |
| Usar Redis como fonte única da verdade | Perda de dados em falha |
| Sem índices (ou índice em tudo) | Lentidão em leitura ou em escrita |
| SQL por concatenação de strings | SQL injection |
| Migração direta em produção sem backup | Perda de dados irreversível |
| Banco compartilhado entre serviços | Acoplamento oculto |

## Exercícios

1. Escolha o banco (e justifique) para: (a) sensores de temperatura de fornos a cada segundo; (b) cadastro de clientes; (c) catálogo de peças com atributos variáveis; (d) sessão de usuários.
2. Monte a matriz de decisão para um **prontuário eletrônico** (medtech) com 3 candidatos.
3. Reescreva uma consulta `"... WHERE nome = '" + nome + "'"` de forma parametrizada.
4. Descreva as 5 etapas para renomear a coluna `qtd` para `quantidade` sem derrubar o sistema.
5. Explique com suas palavras por que "saldo" pede CP e "contador de visualizações" aceita AP.

## Para memorizar

- Na dúvida e para dado de negócio: **PostgreSQL**.
- Escolha por **formato do dado, padrão de acesso e garantia exigida**.
- ACID para o que não pode errar; consistência eventual para o que tolera atraso.
- Comece com um banco; some outros por necessidade medida.
- Sempre consulta parametrizada, migração em etapas, backup antes de mudar.

Próximo: SIS-07
