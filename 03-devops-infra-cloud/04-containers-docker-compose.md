# OPS-04 · Containers com Docker e Compose

> **Resumo:** um container empacota a aplicação **com tudo que ela precisa** para rodar igual em qualquer máquina. Docker cria as imagens; Docker Compose sobe várias peças juntas (API, banco, fila, proxy). Uma imagem **pequena, sem segredos e sem privilégio de administrador** é mais rápida de entregar e muito mais difícil de atacar.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-01 (servidores e computação) e OPS-03 (CI/CD).

## Glossário

| Termo | Em português claro |
|---|---|
| **Imagem** | O "molde" imutável: sistema de arquivos + aplicação + configuração de execução |
| **Container** | Uma imagem em execução (um processo isolado) |
| **Camada (layer)** | Cada instrução do Dockerfile gera uma camada reaproveitável (cache) |
| **Registry** | Repositório de imagens (Docker Hub, registro da nuvem, registro interno) |
| **Dockerfile** | Receita para construir a imagem |
| **Multi-stage build** | Construir em um estágio e copiar só o resultado para a imagem final |
| **Compose** | Arquivo YAML que descreve vários containers e como se ligam |
| **Volume** | Armazenamento que sobrevive ao container |
| **Healthcheck** | Comando que diz se o container está saudável |
| **Digest** | Identificador imutável (hash) de uma imagem |
| **Distroless** | Imagem sem shell nem gerenciador de pacotes, só o necessário para rodar |

## 1. O que é um container (o essencial)

**Analogia do contêiner de navio:** não importa o que há dentro nem o navio, o contêiner tem tamanho padrão e encaixa em qualquer porto. Container de software faz o mesmo com a aplicação.

| | Máquina virtual | Container |
|---|---|---|
| Isolamento | Sistema operacional inteiro | Processo isolado, **compartilha o kernel** do host |
| Tamanho | Gigabytes | Megabytes |
| Início | Minutos | Segundos |
| Isolamento de segurança | Mais forte | Menor: exige cuidado |

Por baixo: **namespaces** (o processo "enxerga" só o seu mundo: processos, rede, arquivos) e **cgroups** (limites de CPU e memória). Container **não é** segurança total: é isolamento leve.

## 2. Dockerfile profissional (multi-stage, Node/TypeScript)

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Estágio base: versão fixa do Node (confirme a LTS atual na documentação) ----------
FROM node:22-slim AS base
WORKDIR /app

# ---------- Estágio de dependências: aproveita o cache enquanto o package*.json não muda ----------
FROM base AS deps
COPY package.json package-lock.json ./
# Cache do npm entre builds (BuildKit); ci = instalação exata do lockfile
RUN --mount=type=cache,target=/root/.npm npm ci

# ---------- Estágio de build: compila o TypeScript ----------
FROM deps AS build
COPY tsconfig.json ./
COPY src ./src
RUN npm run build \
 && npm prune --omit=dev        # remove dependências de desenvolvimento

# ---------- Estágio final: só o necessário para executar ----------
# Distroless: sem shell, sem apt, menos superfície de ataque (verifique a tag atual)
FROM gcr.io/distroless/nodejs22-debian12 AS runtime
WORKDIR /app
ENV NODE_ENV=production
# Copia somente o resultado do build e as dependências de produção
COPY --from=build --chown=nonroot:nonroot /app/dist ./dist
COPY --from=build --chown=nonroot:nonroot /app/node_modules ./node_modules
COPY --from=build --chown=nonroot:nonroot /app/package.json ./package.json
USER nonroot                    # nunca rode como root
EXPOSE 3000
# A imagem distroless já tem "node" como entrypoint
CMD ["dist/main.js"]
```

### .dockerignore (essencial)

```
node_modules
dist
.git
.env
.env.*
*.log
coverage
Dockerfile
docker-compose*.yml
```

Sem isso, o contexto de build fica enorme e **segredos (`.env`) podem entrar na imagem**.

### Ordem das camadas e cache

Regra: **o que muda menos vem primeiro**. Dependências (mudam pouco) antes do código (muda toda hora). Assim, uma alteração de código não reinstala tudo.

```
FROM → package*.json → npm ci → (cache reaproveitado) → COPY src → build
```

## 3. Escolha da imagem base

| Base | Tamanho | Vantagem | Cuidado |
|---|---|---|---|
| **Debian completo** | Grande | Compatível com tudo | Muita superfície de ataque |
| **slim** | Médio | Bom equilíbrio | Ainda tem shell e pacotes |
| **alpine** | Pequena | Leve e rápida de baixar | Usa musl (libc diferente): pode quebrar bibliotecas nativas |
| **distroless** | Pequena | Sem shell: pouca superfície | Difícil de depurar (sem shell) |
| **Chainguard e similares** | Pequena | Foco em segurança e correções rápidas | Verifique licença e disponibilidade |

Decisão prática: **slim** para começar; **distroless** quando a segurança e o tamanho importarem; **alpine** com atenção a dependências nativas.

## 4. Otimização de tamanho e tempo de build

| Técnica | Ganho |
|---|---|
| Multi-stage | Imagem final só com o essencial |
| BuildKit com cache mounts | Instalação de dependências muito mais rápida |
| `.dockerignore` | Contexto menor, build mais rápido |
| `npm ci --omit=dev` / `prune` | Menos bibliotecas |
| Camadas ordenadas | Aproveita o cache |
| Uma responsabilidade por imagem | Atualizações isoladas |

Meça: `docker images` (tamanho), `docker history <imagem>` (qual camada pesa) e o tempo do build no CI.

## 5. Segurança de imagens

| Prática | Por quê |
|---|---|
| **Usuário não-root** (`USER nonroot`) | Se o processo for invadido, tem menos poder |
| **Filesystem somente leitura** (`read_only: true`) | Impede gravação de arquivos maliciosos |
| **Sem segredos na imagem** | Imagem é copiada e armazenada; segredo nela vaza |
| **Build secrets** | Usar segredo no build sem gravá-lo nas camadas |
| **Pinagem por digest** | Garante a mesma base, imune a troca de tag |
| **Scan de vulnerabilidades** | Acha falhas conhecidas nas bibliotecas (Trivy, Grype) |
| **Assinatura de imagem** (cosign) | Prova de quem gerou a imagem (ver OPS-16) |
| **Atualização regular da base** | Recebe correções de segurança |
| **Capabilities mínimas** | Remove poderes do kernel que a app não usa |

### Build secret (não deixa rastro nas camadas)

```dockerfile
# Usa um token de registro privado apenas durante o npm ci
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
# O arquivo vem do ambiente do desenvolvedor/CI; nada é gravado na imagem
docker build --secret id=npmrc,src="$HOME/.npmrc" -t api:local .
```

### Pinagem por digest e scan

```dockerfile
# Em produção, prefira o digest (o valor abaixo é ilustrativo)
FROM node:22-slim@sha256:<digest-obtido-do-registry> AS base
```

```bash
# Scan de vulnerabilidades (conceito): falha o pipeline em severidade alta/crítica
trivy image --severity HIGH,CRITICAL --exit-code 1 api:local
```

Um scan **sempre** acha algo. O que importa é: tem correção disponível? A falha é alcançável pela sua aplicação? Triagem, não pânico.

## 6. Docker Compose: várias peças juntas

Compose descreve o ambiente em um arquivo: serviços, redes, volumes, variáveis. Ideal para **desenvolvimento reproduzível** e **servidores simples**.

### Exemplo completo: API + Postgres + fila + proxy

```yaml
# docker-compose.yml
services:
  proxy:
    image: caddy:2                      # proxy reverso com TLS automático (verifique a doc)
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on:
      api: { condition: service_healthy }
    networks: [frontend]

  api:
    build: .
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD:?defina POSTGRES_PASSWORD no .env}@db:5432/app
      AMQP_URL: amqp://app:${RABBITMQ_PASSWORD:?defina RABBITMQ_PASSWORD}@fila:5672
      NODE_ENV: production
    depends_on:
      db:   { condition: service_healthy }   # espera o banco ficar pronto
      fila: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "dist/healthcheck.js"]   # distroless não tem curl: use um script Node
      interval: 10s
      timeout: 3s
      retries: 5
    read_only: true                      # filesystem somente leitura
    tmpfs: ["/tmp"]                      # área temporária em memória
    mem_limit: 512m
    cpus: 1.0
    restart: unless-stopped
    networks: [frontend, backend]

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?defina POSTGRES_PASSWORD no .env}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data  # dados persistem fora do container
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks: [backend]                  # NÃO exposto ao mundo

  fila:
    image: rabbitmq:3-management-alpine
    environment:
      RABBITMQ_DEFAULT_USER: app
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:?defina RABBITMQ_PASSWORD}
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 10
    networks: [backend]

  migrar:                                # tarefa pontual: só roda com --profile tools
    build: .
    command: ["dist/migrate.js"]
    profiles: ["tools"]
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD}@db:5432/app
    depends_on:
      db: { condition: service_healthy }
    networks: [backend]

networks:
  frontend: {}
  backend:
    internal: true                       # sem acesso à internet: só entre os serviços

volumes:
  pgdata: {}
  caddy_data: {}
```

```bash
# .env (NUNCA no git; use um .env.example sem valores reais como modelo)
POSTGRES_PASSWORD=<defina-um-valor-forte>
RABBITMQ_PASSWORD=<defina-um-valor-forte>
```

Pontos de atenção:
- `depends_on` com `condition: service_healthy` garante a **ordem real** (banco pronto), não só "container iniciado".
- A rede `backend` é `internal`: banco e fila não ficam acessíveis de fora.
- `profiles` separa tarefas ocasionais (migração) dos serviços permanentes.
- Em produção, segredos pelo mecanismo da plataforma (secrets do Compose/Swarm, cofre, ver SIS-25), não em `.env` solto no servidor.

## 7. Ambientes de desenvolvimento reproduzíveis

- Um `docker compose up` sobe tudo: um dev novo começa em minutos (GES-05, onboarding).
- Use **a mesma versão major** de banco e fila de produção.
- Arquivo `docker-compose.override.yml` (ou profiles) para ajustes de dev: portas expostas, *hot reload*, ferramentas de apoio.
- Dados de teste **fictícios** (LGPD).

## 8. Logs, limites e persistência

| Tema | Prática |
|---|---|
| **Logs** | A aplicação escreve em **stdout/stderr**; o Docker coleta (OPS-05, fator "logs como fluxo"). Configure rotação para o disco não encher |
| **Limites** | `mem_limit` e `cpus` evitam que um serviço derrube o servidor |
| **Persistência** | Dados importantes em **volumes**, não na camada do container |
| **Backup de volume** | Preferir backup **lógico** do banco (`pg_dump`, ver OPS-14), não copiar arquivos do volume em uso |
| **Restart** | `restart: unless-stopped` religa após reinício do servidor |

```yaml
# Rotação de logs para o disco não encher
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "5" }
```

## 9. Compose basta × hora de Kubernetes

| Situação | Compose / servidor único | Kubernetes (OPS-06) |
|---|---|---|
| Poucos serviços, um servidor, time pequeno | **Sim** | Exagero |
| Alta disponibilidade entre vários servidores | Limitado | **Sim** |
| Autoscaling e deploy gradual | Manual | **Sim** |
| Muitos times e serviços | Difícil | **Sim** |
| Custo operacional | Baixo | Alto |

Regra: comece pelo **simples que atende às características** (SIS-02). Kubernetes é resposta a um problema que você já tem, não um objetivo.

## 10. Checklist de imagem pronta para produção

- [ ] Multi-stage; imagem final sem ferramentas de build.
- [ ] Base com versão fixa (de preferência digest) e atualizada.
- [ ] Usuário **não-root**.
- [ ] Sem segredos, `.env` ou `.git` na imagem (`.dockerignore`).
- [ ] Scan de vulnerabilidades no pipeline (OPS-09).
- [ ] `HEALTHCHECK` ou probe configurado.
- [ ] Filesystem somente leitura quando possível.
- [ ] Logs em stdout; limites de memória e CPU.
- [ ] Tratamento de `SIGTERM` (desligamento gracioso, OPS-05).
- [ ] Tag imutável por versão (ex.: SHA do commit), nunca `latest` em produção.

## Erros comuns

| Erro | Efeito |
|---|---|
| Rodar como root | Invasão tem poder total no container |
| `latest` em produção | Versão muda sem aviso; impossível reproduzir |
| Segredo em `ENV` ou `COPY .env` | Vaza na imagem e no registry |
| Banco exposto em porta pública | Alvo de ataque |
| Dados dentro do container sem volume | Perdidos ao recriar |
| Um container com vários processos | Difícil de monitorar e reiniciar |
| Ignorar o `.dockerignore` | Build lento e risco de vazamento |

## Exercícios

1. Reescreva um Dockerfile single-stage seu como multi-stage e compare os tamanhos (`docker images`).
2. Monte um Compose com API, Postgres e proxy, com `healthcheck` e `depends_on` por saúde.
3. Rode `trivy image` em uma imagem sua e classifique 3 achados: corrigir já, aceitar com justificativa, ou ignorar.
4. Explique por que `latest` é um risco e como você versionaria as imagens no CI.
5. Liste o que você teria de mudar para rodar esse Compose em dois servidores com alta disponibilidade.

## Para memorizar

- Imagem **pequena, sem segredo, sem root, com versão fixa**.
- **Multi-stage** e **cache de camadas** aceleram e enxugam.
- Compose é ótimo para **dev** e para **servidor único**; Kubernetes só quando o problema exigir.
- **Dados em volumes**, logs em **stdout**, banco **fora da rede pública**.

## Aplicação ao cenário industrial (hipótese)

Para um monolito modular com banco e fila em um servidor local da fábrica (SIS-28, OPS-15), **Docker Compose** costuma bastar no início: um servidor, poucos serviços, time pequeno. Hipótese: empacote a API, o banco e o proxy no Compose, com backup do banco agendado (OPS-14) e a rede interna isolada; mantenha os arquivos CAD fora do container, em object storage ou em volume dedicado (SIS-08). Planeje uma segunda máquina (ou nuvem) apenas se a **disponibilidade no turno** exigir. Valide com a operação o horário de produção e a tolerância a paradas.

Próximo: OPS-05 · Cloud Native e 12-Factor App
