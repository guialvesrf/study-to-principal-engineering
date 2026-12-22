# OPS-05 · Cloud Native e 12-Factor App

> **Resumo:** "Cloud Native" não é "rodar na nuvem": é **construir aplicações que aproveitam a elasticidade, a automação e a falha como parte normal** do ambiente. O **12-Factor App** é um conjunto de 12 regras práticas que tornam uma aplicação fácil de empacotar, escalar, entregar e operar, **em qualquer lugar**, inclusive no servidor local da empresa.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-04 (containers) e OPS-03 (CI/CD).

## Glossário

| Termo | Em português claro |
|---|---|
| **Cloud Native** | Aplicação desenhada para ser empacotada, automatizada, observável e tolerante a falhas |
| **CNCF** | Fundação que abriga projetos como Kubernetes e Prometheus |
| **Stateless** | O processo não guarda estado local importante; pode ser morto e recriado |
| **Stateful** | Guarda dados que precisam sobreviver (banco, fila) |
| **Backing service** | Recurso externo ligado por rede (banco, fila, e-mail, storage) |
| **Imutabilidade** | Não se altera um servidor em uso: troca-se por um novo |
| **Graceful shutdown** | Desligar terminando o trabalho em andamento |
| **Liveness / readiness** | "Estou vivo?" / "Estou pronto para receber tráfego?" |
| **Paridade dev/prod** | Ambientes parecidos para evitar "na minha máquina funciona" |

## 1. O que é (e o que não é) Cloud Native

**Analogia do gado × animal de estimação:** servidor tradicional é animal de estimação (tem nome, é cuidado, dói perdê-lo). Em Cloud Native, instâncias são **gado**: numeradas, substituíveis. Quando uma falha, troca-se por outra.

Pilares (visão da CNCF, resumida):

| Pilar | Significado |
|---|---|
| **Contêineres** | Empacotamento padrão (OPS-04) |
| **Orquestração** | Alguém agenda e reinicia os containers (OPS-06) |
| **APIs declarativas** | Você descreve o estado desejado; a plataforma converge |
| **Imutabilidade e automação** | Tudo versionado e reproduzível (IaC, OPS-08) |
| **Observabilidade** | Logs, métricas e traces desde o início (OPS-10 a OPS-13) |
| **Resiliência** | Falha é esperada e tratada |

**O que NÃO é Cloud Native:**
- *Lift-and-shift*: copiar a aplicação antiga para uma VM na nuvem. Funciona, mas é só "hospedagem em outro lugar".
- Usar Kubernetes com uma aplicação que guarda sessão em disco local.
- Microsserviços por si só (um monolito modular bem feito pode ser muito "cloud native", SIS-05).

## 2. Os 12 fatores, um a um

### 1. Base de código única (Codebase)

**Regra:** um repositório por aplicação, muitos deploys. Mesma base de código vai para dev, homologação e produção.

**Erro típico:** copiar o projeto para uma pasta "versão do cliente X". Vira cinco projetos para manter.

### 2. Dependências explícitas (Dependencies)

**Regra:** declare todas as dependências e isole-as. Nunca dependa de algo "que já está instalado no servidor".

```json
// package.json + package-lock.json versionados; instalação por "npm ci"
{ "dependencies": { "pg": "^8.0.0" } }
```

**Erro típico:** o app só roda porque alguém instalou uma biblioteca global no servidor.

### 3. Configuração no ambiente (Config)

**Regra:** o que varia entre ambientes (URLs, credenciais) vem de **variáveis de ambiente**, não do código.

```ts
// config.ts: lê e valida a configuração ao iniciar; falha rápido se faltar algo
function exigir(nome: string): string {
  const valor = process.env[nome];
  if (!valor) throw new Error(`Variável de ambiente obrigatória ausente: ${nome}`);
  return valor;
}

export const config = {
  porta: Number(process.env.PORT ?? 3000),
  databaseUrl: exigir("DATABASE_URL"),       // nunca com valor fixo no código
  filaUrl: exigir("AMQP_URL"),
};
```

**Teste do repositório aberto:** se você pudesse publicar o código hoje sem vazar nenhuma credencial, a config está certa.

**Erro típico:** `config.production.json` com senha dentro do repositório.

### 4. Serviços de apoio como recursos anexados (Backing services)

**Regra:** banco, fila e storage são **recursos ligados por URL**. Trocar o Postgres local por um gerenciado deve exigir só mudar a variável.

```ts
const pool = new Pool({ connectionString: config.databaseUrl }); // local ou gerenciado: tanto faz
```

**Erro típico:** código que assume o banco em `localhost`.

### 5. Build, release e run separados

**Regra:** três etapas distintas. **Build** gera o artefato; **release** combina artefato + config; **run** executa. Nunca altere código em produção.

```
build (imagem versionada) + config do ambiente = release → run
```

**Erro típico:** editar um arquivo direto no servidor de produção.

### 6. Processos stateless

**Regra:** o processo não guarda estado entre requisições; o que precisa persistir vai para um serviço de apoio.

```ts
// Ruim: sessão em memória do processo (perde ao reiniciar; quebra com 2 instâncias)
const sessoes = new Map<string, Sessao>();

// Bom: sessão em Redis/banco, compartilhada por todas as instâncias
await redis.set(`sessao:${id}`, JSON.stringify(sessao), { EX: 3600 });
```

**Erro típico:** gravar uploads no disco local da instância. Com duas instâncias, o arquivo some. Use object storage (SIS-08).

### 7. Exportar serviços por porta (Port binding)

**Regra:** a aplicação é autocontida e **escuta uma porta**; não depende de um servidor web externo injetado.

```ts
app.listen(config.porta, () => console.log(`Escutando na porta ${config.porta}`));
```

### 8. Concorrência por processos (Concurrency)

**Regra:** escale **adicionando processos/instâncias**, não aumentando uma só (escala horizontal, OPS-01). Trabalhos diferentes (web, fila, agendador) são tipos de processo diferentes.

**Erro típico:** um único processo gigante que faz web, fila e relatório; qualquer pico trava tudo.

### 9. Descartabilidade (Disposability)

**Regra:** inicie rápido e desligue com elegância. Instâncias morrem a qualquer momento.

```ts
// Desligamento gracioso: para de aceitar conexões, termina o que está em curso e sai
const servidor = app.listen(config.porta);

function encerrar(sinal: string) {
  console.log(JSON.stringify({ nivel: "info", msg: `Recebido ${sinal}, encerrando` }));
  servidor.close(async () => {          // para de aceitar novas conexões
    await pool.end();                   // fecha o banco
    process.exit(0);
  });
  // Trava de segurança: se não terminar a tempo, sai com erro
  setTimeout(() => process.exit(1), 25_000).unref();
}

process.on("SIGTERM", () => encerrar("SIGTERM")); // enviado pelo Docker/Kubernetes
process.on("SIGINT", () => encerrar("SIGINT"));
```

**Erro típico:** ignorar `SIGTERM`; o orquestrador mata o processo no meio de uma transferência.

### 10. Paridade entre dev e produção

**Regra:** reduza a distância entre ambientes (tempo, pessoas, ferramentas). Use o **mesmo tipo de banco** em dev e produção (Testcontainers, COD-09; Compose, OPS-04).

**Erro típico:** SQLite em dev e Postgres em produção; o SQL se comporta diferente.

### 11. Logs como fluxo de eventos (Logs)

**Regra:** a aplicação escreve logs em **stdout** como eventos; quem coleta e armazena é a plataforma.

```ts
// Log estruturado (JSON) em stdout, com identificador de correlação
console.log(JSON.stringify({
  nivel: "info", msg: "pedido liberado", pedidoId: "1001", correlacaoId: req.id,
}));
```

**Erro típico:** gravar arquivo de log em disco local e girar por conta própria.

### 12. Processos administrativos (Admin processes)

**Regra:** tarefas pontuais (migração, correção de dados) rodam como **processos descartáveis** no mesmo ambiente e código da aplicação, não manualmente em um servidor.

```bash
# Migração como tarefa pontual, com a mesma imagem e a mesma config
docker compose --profile tools run --rm migrar
```

**Erro típico:** alguém conecta no banco de produção e roda SQL de memória (risco de perda de dados; use sempre revisão e backup, OPS-14).

## 3. Além dos 12 fatores (versão moderna)

| Fator extra | Significado |
|---|---|
| **API primeiro** | Contratos definidos antes da implementação (SIS-17) |
| **Telemetria** | Métricas, logs e traces como parte do produto (OPS-11) |
| **Segurança** | Autenticação, segredos e menor privilégio desde o início (SIS-24, SIS-25) |
| **Health checks** | Endpoints de saúde para o orquestrador |

```ts
// Endpoints de saúde
app.get("/health/live",  (_req, res) => res.sendStatus(200));            // o processo está vivo?
app.get("/health/ready", async (_req, res) => {                          // pronto para receber tráfego?
  try { await pool.query("SELECT 1"); res.sendStatus(200); }
  catch { res.sendStatus(503); }                                         // banco indisponível: tire do balanceador
});
```

## 4. Stateless × stateful: onde guardar estado

| Tipo de dado | Onde guardar |
|---|---|
| Dados de negócio | Banco (SIS-06) |
| Sessão e cache | Redis ou similar |
| Arquivos enviados | Object storage (SIS-08) |
| Trabalhos pendentes | Fila (SIS-19) |
| Estado temporário do processo | Memória, **sabendo** que pode ser perdido |

Regra: **a aplicação é descartável; os dados não são**. Deixe o estado em poucos lugares bem protegidos (backup, OPS-14).

## 5. Imutabilidade e infraestrutura descartável

| Prática | Benefício |
|---|---|
| Nunca "consertar" servidor em produção; trocar por um novo | Sem *drift* (servidores diferentes entre si) |
| Imagem versionada por commit | Voltar a uma versão é reimplantar a anterior |
| Infra descrita em código (OPS-08) | Recriar o ambiente inteiro quando necessário |

## 6. Checklist para auditar uma aplicação

- [ ] **Código:** um repositório; sem pasta por cliente.
- [ ] **Dependências:** lockfile versionado; nada global no servidor.
- [ ] **Config:** nenhuma credencial ou URL fixa no código.
- [ ] **Serviços de apoio:** trocáveis só por variável.
- [ ] **Build/release/run:** artefato imutável por versão.
- [ ] **Stateless:** duas instâncias convivem sem problema?
- [ ] **Porta:** a app escuta sua porta sozinha.
- [ ] **Concorrência:** escala com mais instâncias.
- [ ] **Descartável:** inicia em segundos e trata `SIGTERM`.
- [ ] **Paridade:** dev usa o mesmo tipo de banco e fila.
- [ ] **Logs:** estruturados em stdout.
- [ ] **Admin:** migrações como tarefas versionadas.
- [ ] **Saúde:** `/health/live` e `/health/ready`.

Dê uma nota de 0 a 13 e **priorize** as falhas pelo risco (SIS-02).

## 7. Quando seguir à risca e quando adaptar

| Cenário | Recomendação |
|---|---|
| Aplicação nova | Siga todos; custa pouco no início |
| Aplicação interna em **servidor local**, time pequeno | Siga **config, logs, build/release/run, stateless e saúde**; flexibilize concorrência e orquestração |
| Legado difícil | Adote **config e logs** primeiro, ganhos rápidos; migre o resto aos poucos (strangler, SIS-15) |
| Sistema que precisa de estado local (ex.: histórico de arquivos de máquina) | Isole o estado em um componente específico, com backup |

Os 12 fatores são **princípios**, não lei. Adapte conscientemente e **registre em ADR** o desvio (SIS-03).

## Erros comuns

| Erro | Efeito |
|---|---|
| "Cloud Native" = rodar em VM na nuvem | Paga a nuvem sem os benefícios |
| Configuração dentro da imagem | Uma imagem por ambiente; sem imutabilidade |
| Estado em disco local da instância | Perde dados ao reiniciar ou ao escalar |
| Ignorar `SIGTERM` | Corte no meio de uma operação |
| Logs em arquivo local | Impossível correlacionar e coletar |
| Ambiente de dev diferente do de produção | Bugs que só aparecem em produção |
| Migração manual em produção | Risco de erro e de perda de dados |

## Exercícios

1. Audite uma aplicação sua com o checklist da seção 6 e dê uma nota de 0 a 13. Quais 3 falhas são mais arriscadas?
2. Mova uma credencial hardcoded para variável de ambiente, com validação ao iniciar (seção 2, fator 3).
3. Implemente o desligamento gracioso e teste enviando `SIGTERM` durante uma requisição longa.
4. Liste onde sua aplicação guarda estado local e proponha onde ele deveria viver.
5. Explique por que dois servidores com sessão em memória quebram o login, e como corrigir.

## Para memorizar

- **Cloud Native** = automação, imutabilidade, observabilidade e resiliência; não é "estar na nuvem".
- **Config no ambiente; logs em stdout; processos stateless e descartáveis.**
- **Instâncias são gado**, os **dados** é que se protegem.
- Os 12 fatores são **princípios** para adaptar com ADR, não dogma.

## Aplicação ao cenário industrial (hipótese)

Para o fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, os fatores de **maior retorno imediato** são provavelmente: **config por ambiente** (o mesmo código em protótipo, homologação e fábrica), **stateless com arquivos CAD em object storage** (SIS-08), **logs estruturados com identificador de pedido** (para rastrear um pedido de ponta a ponta) e **migrações versionadas**. Em servidor local de fábrica, flexibilize orquestração e autoscaling, mas mantenha **saúde, `SIGTERM` e backup**, pois paradas no turno custam caro. Valide com a operação o horário de manutenção aceitável.

Próximo: OPS-06 · Kubernetes e Helm
