# SIS-08 · Dados, arquivos e armazenamento

> **Resumo:** nem todo dado cabe em banco. Projetos CAD 2D/3D, PDFs e imagens são **arquivos grandes**: o lugar certo é o **armazenamento de objetos**, com os **metadados no banco**. Este estudo ensina a escolher o tipo de armazenamento, dimensionar capacidade, proteger com backup 3-2-1 e definir a **fonte única da verdade** de cada dado.

**Tempo estimado:** 2h30 · **Pré-requisito:** SIS-02 e SIS-06.

## Glossário

| Termo | Em português claro |
|---|---|
| **Armazenamento de blocos** | "Disco bruto" anexado a um servidor (como um HD) |
| **Armazenamento de arquivos** | Pastas e arquivos compartilhados em rede (NFS/SMB) |
| **Armazenamento de objetos** | Arquivos como "objetos" com chave e metadados, via API (S3 e equivalentes) |
| **Metadado** | Dados sobre o arquivo (nome, dono, versão, tamanho, hash) |
| **URL assinada** | Link temporário que autoriza ler ou enviar um objeto |
| **Ciclo de vida** | Regras para mover/apagar objetos com o tempo |
| **Durabilidade** | Probabilidade de **não perder** o dado (ex.: 99,999999999%) |
| **Replicação** | Cópia contínua em outro disco/zona/região |
| **Backup** | Cópia **isolada e restaurável** (protege de erro humano e ransomware) |
| **CDN** | Rede que entrega arquivos de pontos próximos ao usuário |
| **Fonte única da verdade** | O único lugar onde um dado é criado e corrigido |
| **Dado mestre** | Cadastro de referência (clientes, produtos, peças) usado por vários sistemas |

## 1. Três tipos de armazenamento

| Tipo | Analogia | Como se usa | Bom para | Limitação |
|---|---|---|---|---|
| **Blocos** | HD interno do computador | Disco montado em uma VM | Bancos de dados, sistemas de arquivos | Preso a 1 servidor, escala pouco |
| **Arquivos** | Pasta compartilhada da empresa | Mount de rede (SMB/NFS) | Compartilhar documentos entre servidores/usuários | Desempenho e escala limitados, gestão de permissões |
| **Objetos** | Armário numerado com etiqueta | API HTTP (PUT/GET) | Arquivos grandes, backups, mídia, dados históricos | Não edita "no meio" do arquivo; latência maior que disco local |

**Regra prática:** banco → blocos; documentos corporativos legados → arquivos; **projetos CAD, PDFs, imagens, backups → objetos**.

## 2. Por que não guardar arquivo grande no banco

| Problema ao guardar blobs no banco | Efeito |
|---|---|
| Banco incha | Backup e restauração lentos |
| Cache do banco poluído por arquivos | Consultas normais ficam lentas |
| Custo de disco de banco é mais alto | Gasto desnecessário |
| Leitura passa pelo servidor de banco | Gargalo de rede e CPU |
| Réplicas ficam pesadas | Replicação lenta |

**Padrão recomendado:** **metadados no banco** (relacional) + **arquivo no object storage**, ligados por uma chave.

```sql
-- Tabela de metadados: o arquivo em si fica no object storage.
CREATE TABLE arquivos_projeto (
  id             UUID PRIMARY KEY,
  projeto_id     UUID NOT NULL,
  nome_original  TEXT NOT NULL,
  tipo_mime      TEXT NOT NULL,
  tamanho_bytes  BIGINT NOT NULL,
  hash_sha256    CHAR(64) NOT NULL,      -- verifica integridade e detecta duplicidade
  versao         INT NOT NULL,
  chave_objeto   TEXT NOT NULL,          -- ex.: projetos/<projeto>/<id>/v3.step
  enviado_por    UUID NOT NULL,
  enviado_em     TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (projeto_id, versao)
);
```

## 3. Upload e download com URL assinada

Evite que o arquivo grande **passe pelo seu servidor**. O backend só **autoriza**; o cliente fala direto com o storage.

```
App/Navegador ──(1) pede permissão──▶ API ──(2) gera URL assinada (validade 10 min)──▶ App
App ──(3) envia o arquivo direto──▶ Object storage
App ──(4) avisa a API "terminei" (hash, tamanho)──▶ API grava metadados no banco
```

```ts
// Geração de URL assinada (conceito). Credenciais vêm de variável de ambiente.
// Use o SDK do seu provedor (ex.: @aws-sdk/s3-request-presigner) para a assinatura real.
async function gerarUrlUpload(projetoId: string, versao: number, usuarioId: string) {
  // 1) Autorização de negócio: o usuário pode enviar para este projeto?
  if (!(await podeEditarProjeto(usuarioId, projetoId))) throw new Error("Sem permissão");

  // 2) Chave do objeto controlada por NÓS (nunca pelo nome que o usuário digita)
  const chave = `projetos/${projetoId}/${crypto.randomUUID()}/v${versao}`;

  // 3) URL curta (expira em 10 min), restrita ao método PUT e a essa chave
  const url = await assinar({ metodo: "PUT", chave, expiraEmSegundos: 600 });
  return { url, chave };
}
```

Cuidados: validar **tipo e tamanho máximo**, varrer arquivos recebidos de terceiros (antivírus) e **nunca** deixar o bucket público.

## 4. Versionamento de arquivos

Projetos de engenharia mudam. Perder uma versão pode significar fabricar a peça errada.

| Estratégia | Como |
|---|---|
| **Versão no metadado** | Linha nova no banco a cada upload (`versao` 1, 2, 3); o objeto antigo permanece |
| **Versionamento do bucket** | O storage guarda versões anteriores do mesmo objeto |
| **Imutabilidade** | Versão **aprovada/liberada para produção não muda**; correção = nova versão |
| **Hash** | `sha256` do arquivo prova que o que foi produzido é o que foi aprovado |

Regra: a ordem de produção aponta para uma **versão específica** do projeto, não para "o projeto atual".

## 5. Ciclo de vida, retenção e classes de armazenamento

Dado "quente" (usado todo dia) custa mais que dado "frio" (consulta rara).

| Classe | Acesso | Custo | Exemplo |
|---|---|---|---|
| **Quente** | Frequente | Mais alto | Projetos em produção este mês |
| **Morno / infrequente** | Eventual | Médio | Projetos de pedidos entregues há 1 ano |
| **Frio / arquivo** | Raro, recuperação demorada | Baixo | Histórico para auditoria |

**Regras de ciclo de vida (exemplo):**
- 0–90 dias: classe quente.
- 91 dias – 2 anos: infrequente.
- Após 2 anos: arquivo frio.
- Após **o prazo de retenção definido**: apagar (ou anonimizar).

> **Retenção legal/contratual** (prazos fiscais, trabalhistas, de saúde, LGPD) depende de cada documento. **Valide os prazos com o jurídico/compliance** antes de configurar a exclusão automática. Apagar cedo demais pode ser ilegal; guardar para sempre também (dados pessoais).

## 6. Dimensionamento de capacidade (conta de padeiro)

Estime antes de contratar. Exemplo (indústria com projetos 3D):

| Item | Valor |
|---|---|
| Projetos novos por mês | 300 |
| Tamanho médio por projeto (3D + 2D + PDF) | 80 MB |
| Versões por projeto (média) | 4 |
| Crescimento mensal | 300 × 80 MB × 4 = **96.000 MB ≈ 94 GB/mês** |
| Em 3 anos (36 meses) | ≈ 3,4 TB |
| Com **margem de 30%** | ≈ 4,4 TB |
| Com backup (cópia extra) | ≈ 8,8 TB no total |

```ts
// Calculadora simples de capacidade. Ajuste os números à sua realidade.
function capacidadeGb(projetosMes: number, mbPorProjeto: number, versoes: number, meses: number, margem = 0.3) {
  const gbMes = (projetosMes * mbPorProjeto * versoes) / 1024;
  return Math.ceil(gbMes * meses * (1 + margem));
}
console.log(capacidadeGb(300, 80, 4, 36)); // ~4.380 GB com margem
```

**Dimensione também:**
- **IOPS e vazão** (quantos acessos por segundo) para o banco;
- **Banda de rede** (uploads simultâneos de arquivos de 200 MB);
- **Pico**, não só a média.

Meça o real após 3 meses e **reveja** a estimativa.

## 7. Backup 3-2-1 e replicação

**Replicação ≠ backup.** Se alguém apaga um arquivo, a replicação **apaga a cópia também**. Backup guarda o passado.

**Regra 3-2-1:**
- **3** cópias dos dados (1 original + 2 backups);
- em **2** tipos/locais de mídia diferentes;
- **1** cópia **fora** do ambiente principal (outra região/nuvem/offline).

Reforços modernos: cópia **imutável** (não pode ser apagada por um tempo) contra ransomware, e **teste de restauração periódico**.

| Pergunta | Define |
|---|---|
| Quanto de dado posso perder? | **RPO** → frequência do backup/replicação |
| Quanto tempo posso ficar sem o dado? | **RTO** → método e local de restauração |

| Dado | Estratégia sugerida |
|---|---|
| Banco de dados | Backup completo diário + log contínuo (point-in-time recovery) + réplica |
| Arquivos de projeto | Versionamento + replicação entre zonas + backup em outra conta/região |
| Configurações e código | Repositório versionado (infra como código) |

> Backup que **nunca foi restaurado** é esperança, não backup.

## 8. Cache e CDN

| Camada | O que faz | Exemplo |
|---|---|---|
| **Cache de aplicação** | Evita refazer consulta cara | Redis guardando a lista de produtos por 60 s |
| **Cache de navegador** | Reaproveita arquivos no cliente | Cabeçalhos `Cache-Control` |
| **CDN** | Entrega estáticos de pontos próximos | Imagens de catálogo, PDFs públicos |

Cuidados: **invalidação de cache** (dado desatualizado), nunca colocar dados sensíveis em cache público, e definir TTL conforme a tolerância do negócio.

## 9. Particionamento de dados

Quando uma tabela cresce demais (centenas de milhões de linhas):

| Técnica | Ideia | Exemplo |
|---|---|---|
| **Partição por tempo** | Tabela dividida por mês/ano | Eventos de produção por mês; apagar partição antiga é instantâneo |
| **Partição por chave** | Dividida por cliente/região | Dados por unidade fabril |
| **Arquivamento** | Mover dados antigos para base/arquivo | Ordens finalizadas há mais de 2 anos |
| **Sharding** | Dividir entre servidores | Só com volume que um servidor não suporta |

Comece por **índices e arquivamento**; particione quando a medição mostrar necessidade.

## 10. Dados mestres e fonte única da verdade

Problema clássico: o **cliente** está cadastrado no comercial, na engenharia e na logística, com endereços diferentes.

| Princípio | Prática |
|---|---|
| **Um dono por dado** | "Cadastro de clientes" pertence a **um** módulo; só ele altera |
| **Os outros guardam cópia mínima** | ID + campos necessários, atualizados por evento (SIS-07) |
| **Identificador único** | Mesmo `clienteId` em todos os sistemas |
| **Qualidade** | Regras de validação e deduplicação no dono |
| **Auditoria** | Quem alterou, quando, de quê para quê |

| Dado | Dono (fonte da verdade) | Quem consome |
|---|---|---|
| Cliente | Cadastro/Comercial | Engenharia, Logística |
| Peça/material | Engenharia | PCP, Compras |
| Ordem de produção | PCP | Logística, Comercial |
| Status de entrega | Logística | Comercial |

> Dados pessoais (clientes, colaboradores) seguem a LGPD: coleta mínima, finalidade, acesso restrito. Valide a base legal e a retenção com o jurídico.

## Erros comuns

| Erro | Efeito |
|---|---|
| Arquivos grandes no banco | Backups lentos e banco caro |
| Bucket público por conveniência | Vazamento de projetos e dados |
| Replicação tratada como backup | Apagou/corrompeu → perdeu tudo |
| Nunca testar restauração | Backup inútil no dia da falha |
| Produção apontando "para o projeto atual" | Fabricação da versão errada |
| Dois sistemas "donos" do mesmo dado | Divergência e retrabalho |
| Sem ciclo de vida | Custo de armazenamento crescendo sem controle |
| Dimensionar pela média | Falta de capacidade no pico |

## Exercícios

1. Desenhe o fluxo de upload de um arquivo STEP de 150 MB usando URL assinada, indicando quem fala com quem.
2. Projete a tabela de metadados para PDFs de laudos de uma **medtech** (inclua versão, hash e responsável).
3. Calcule a capacidade em 5 anos: 500 projetos/mês, 120 MB médios, 3 versões, margem de 30%, com backup.
4. Monte as regras de ciclo de vida (classes e prazos) para projetos entregues, e liste quem você consultaria sobre retenção.
5. Para o fluxo Comercial → Engenharia → PCP → Logística, defina o **dono** de 5 dados e quem os consome.

## Para memorizar

- Banco = blocos; documentos = arquivos; **arquivos grandes = objetos**.
- Metadados no banco, arquivo no object storage, ligados por chave e hash.
- Upload/download por **URL assinada**; bucket sempre privado.
- Replicação não é backup. **3-2-1** + **teste de restauração**.
- Calcule capacidade pelo pico e reveja com dados reais.
- Um dado, **um dono**; os demais guardam cópia mínima.

Próximo: SIS-09
