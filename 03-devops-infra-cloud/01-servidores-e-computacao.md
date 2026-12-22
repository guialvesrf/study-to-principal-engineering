# OPS-01 · Servidores e computação (onde e como o código roda)

> **Resumo:** antes de escolher framework ou banco, alguém precisa decidir **onde o código roda** e **como ele escala e se recupera**. As opções vão de um servidor na sala técnica até funções serverless. Para 4 a 6 sistemas internos com time pequeno, quase sempre a resposta certa é **simples e gerenciada**, não Kubernetes.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-01 sobre características e trade-offs).

## Glossário

| Termo | Em português claro |
|---|---|
| **On-premises (on-prem)** | Servidores seus, na sua empresa |
| **Colocation** | Seus servidores, alugando espaço/energia/rede em um datacenter de terceiros |
| **Cloud** | Recursos alugados sob demanda (veja OPS-02) |
| **Híbrido** | Parte on-prem, parte cloud, conversando entre si |
| **VM (máquina virtual)** | Um "computador de mentira" com SO próprio, dentro de um servidor físico |
| **Container** | Processo isolado que leva a aplicação e suas dependências; compartilha o kernel do host |
| **Orquestrador** | Programa que sobe, reinicia, escala e distribui containers (Kubernetes, Nomad) |
| **Serverless** | Você entrega a função/código e o provedor cuida de servidor e escala; paga por uso |
| **PaaS** | Plataforma pronta: você entrega o código, ela roda (Render, Heroku-like, App Service) |
| **Stateless / Stateful** | Sem memória entre requisições / guarda estado (sessão, arquivos, dados) |
| **Headroom** | Folga de capacidade deixada de propósito para picos |
| **HA (alta disponibilidade)** | Desenho que tolera a falha de uma peça sem cair |

## 1. Onde roda: on-prem × colocation × cloud × híbrido

**Analogia da moradia:** on-prem é **casa própria** (você paga tudo e conserta tudo); colocation é **comprar o móvel e alugar a sala**; cloud é **aluguel por temporada** (paga pelo uso, sem manutenção do prédio); híbrido é **morar em uma e ter escritório na outra**.

| Modelo | Você cuida de | Vantagem | Desvantagem | Bom para |
|---|---|---|---|---|
| **On-prem** | Tudo: energia, rede, hardware, SO, backup | Controle total, custo previsível se o uso é estável | Capex alto, falta de redundância, equipe para plantão | Sistema que **precisa** funcionar com internet fora (chão de fábrica) |
| **Colocation** | Hardware e SO | Energia/rede/segurança física profissionais | Ainda compra e troca hardware | Cargas estáveis e grandes |
| **Cloud** | Aplicação e dados (o resto é do provedor) | Elasticidade, serviços gerenciados, rapidez | Custo variável, dependência do provedor | Maioria dos sistemas novos |
| **Híbrido** | Duas frentes | Cada coisa onde faz mais sentido | Mais complexidade (rede, identidade, monitoramento) | Indústria: **edge local + nuvem** (veja OPS-15) |

**Regra prática:** comece por onde o time **consegue operar bem**. A melhor infraestrutura é a que sua equipe consegue manter às 3h da manhã.

## 2. Como roda: o espectro de abstração

```
Mais controle e mais trabalho                            Menos controle e menos trabalho
Servidor físico → VM → Container (Docker) → Orquestrador (K8s) → PaaS → Serverless
```

| Opção | O que é | Você gerencia | Quando usar | Quando evitar |
|---|---|---|---|---|
| **VM** | SO completo em servidor virtual | SO, patches, runtime, app | Sistema legado, software que exige SO específico, poucas aplicações | Muitas apps pequenas (desperdício) |
| **Docker + Compose** | Containers em **uma** máquina | Host, imagens, rede entre containers | 4 a 6 sistemas internos, time pequeno, ambiente de homologação | Se precisa de HA entre vários hosts |
| **Kubernetes** | Orquestra containers em **vários** hosts | Muita coisa (cluster, rede, ingress, upgrades) ou paga o gerenciado | 20+ serviços, vários times, escala dinâmica | Time de 2 a 5 devs sem especialista |
| **Nomad** | Orquestrador mais simples (HashiCorp) | Cluster Nomad | Cargas mistas (containers + binários) com menos complexidade | Quando o ecossistema K8s é exigido |
| **PaaS** | Plataforma gerenciada para apps | Código e config | Time pequeno, entrega rápida, tráfego previsível | Requisitos de rede/hardware especiais |
| **Serverless** | Funções disparadas por evento | Código da função | Cargas irregulares, tarefas assíncronas, integrações | Processos longos, latência muito previsível, estado em memória |

> **Princípio:** use o **degrau mais alto da escada que atende** (mais gerenciado). Desça só quando a necessidade justificar.

## 3. Stateless × stateful (a decisão que mais impacta escala)

**Analogia do caixa de supermercado:** se qualquer caixa atende qualquer cliente (stateless), é fácil abrir mais caixas. Se o cliente só pode ser atendido pelo caixa 3 (stateful), abrir mais caixas não ajuda.

| | Stateless | Stateful |
|---|---|---|
| Guarda estado em memória/disco local? | Não | Sim |
| Escala horizontal | Fácil (clona instâncias) | Difícil (precisa replicar/particionar) |
| Exemplos | API REST, workers | Banco de dados, fila, armazenamento de arquivos |
| Reinício | Trivial | Exige cuidado (dados, ordem) |

**Regra:** deixe **a aplicação stateless** e empurre o estado para o **banco, cache e armazenamento de objetos**. Sessão do usuário? No Redis ou em token assinado, não na memória do processo.

## 4. Escalar: vertical × horizontal

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| O que faz | Máquina maior (mais CPU/RAM) | Mais máquinas |
| Complexidade | Baixa | Média (balanceador, estado) |
| Limite | Teto do hardware | Praticamente alto |
| Falha | Ponto único | Tolera perda de instância |
| Quando | **Primeiro passo** na maioria dos casos | Quando a vertical estoura ou HA é exigida |

Um sistema de PCP com 40 usuários simultâneos quase sempre cabe em **uma máquina boa**. Não distribua o que não precisa ser distribuído.

## 5. Dimensionamento (a "conta de padeiro")

Passos:
1. **Estime a carga:** usuários simultâneos, requisições/s no pico, tamanho médio de resposta.
2. **Meça o custo por requisição** (CPU e RAM) com um teste de carga simples (veja SIS-11).
3. **Multiplique pelo pico** e some **headroom** (30% a 50%).
4. **Dimensione disco** pelo crescimento: dados/dia × dias de retenção + índices + backups locais.
5. **Revise** a cada trimestre com métricas reais.

### Exemplo: sistema de PCP (planejamento de produção)

| Dado | Valor estimado |
|---|---|
| Usuários simultâneos | 40 |
| Pico | 15 requisições/s |
| CPU por requisição | 50 ms de 1 núcleo |
| Núcleos necessários | 15 × 0,05 = 0,75 núcleo |
| Com headroom 50% | ≈ 1,2 núcleo → **2 vCPU** |
| RAM da aplicação | 1 GB + banco 2 GB = **4 GB** com folga |
| Disco | 20 mil registros/dia × 2 KB × 365 ≈ 15 GB/ano → **100 GB** cobre vários anos |

Resultado: uma VM de 2 a 4 vCPU e 8 GB atende com sobra. **Não precisa de cluster.**

### Exemplo: ledger de fintech

Aqui o gargalo não é CPU, é **escrita transacional e latência do banco**. Dimensione disco com IOPS (operações por segundo) e use banco gerenciado com réplica e backup contínuo.

## 6. Balanceador e alta disponibilidade (HA)

```
Usuário ──▶ [Balanceador] ──▶ App 1
                          └─▶ App 2   ──▶ [Banco primário] ──replica──▶ [Banco réplica]
```

| Modelo | Como funciona | Custo | Quando |
|---|---|---|---|
| **Ativo-passivo** | Uma instância atende; a outra espera para assumir | Médio (paga o standby) | Sistemas críticos com RTO de minutos |
| **Ativo-ativo** | Todas atendem ao mesmo tempo | Maior complexidade | Alta carga ou RTO próximo de zero |
| **Instância única + backup** | Cai e restaura | Baixo | Sistemas internos tolerantes a horas de parada |

**Pergunta-chave:** "se este sistema ficar fora 4 horas, qual o prejuízo?" Se for pequeno, **não pague por HA**. Se parar a linha de produção, pague (e veja OPS-14 sobre RTO/RPO).

**Health check:** o balanceador chama um endpoint (`/saude`) e só envia tráfego a instâncias saudáveis.

## 7. Exemplo mínimo: Docker Compose para um sistema interno

```yaml
# docker-compose.yml: sobe API + banco em uma máquina (homologação ou produção pequena).
services:
  api:
    image: registro.exemplo.com/pcp-api:1.4.2     # sempre versão fixa, nunca "latest"
    restart: unless-stopped                        # reinicia sozinha após falha ou reboot
    environment:
      DATABASE_URL: ${DATABASE_URL}                # vem do ambiente, NUNCA escrito aqui
    ports:
      - "8080:8080"
    healthcheck:                                   # a plataforma sabe se a app está viva
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/saude"]
      interval: 30s
      timeout: 5s
      retries: 3
    depends_on:
      - banco

  banco:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}      # segredo via variável de ambiente
    volumes:
      - dados-pg:/var/lib/postgresql/data          # volume: dados sobrevivem ao container

volumes:
  dados-pg:
```

Observação: banco em container serve para homologação. Em produção, prefira **banco gerenciado** ou VM dedicada com backup testado (OPS-14).

## 8. Linux básico que todo arquiteto deve conhecer

| Tema | O que saber | Comando de exemplo |
|---|---|---|
| Processos | Ver o que consome CPU/RAM | `top`, `htop`, `ps aux` |
| Disco | Espaço e uso | `df -h`, `du -sh *` |
| Memória | RAM e swap | `free -h` |
| Rede | Portas abertas e conexões | `ss -tulpn`, `curl -v` |
| Serviços | Iniciar, parar, status | `systemctl status <serviço>` |
| Logs | Ver o que aconteceu | `journalctl -u <serviço> -n 100` |
| Permissões | Quem pode ler/escrever | `ls -l`, `chmod`, `chown` |
| Atualizações | Patches de segurança | gerenciador de pacotes (`apt`, `dnf`) |

Você não precisa ser administrador de sistemas, mas precisa **entender o que está sendo pedido** e conseguir avaliar propostas.

## 9. Matriz de decisão

| Critério (peso) | VM única | Docker Compose em VM | PaaS | Kubernetes gerenciado | Serverless |
|---|---|---|---|---|---|
| Simplicidade operacional (5) | 4 | 4 | 5 | 2 | 4 |
| Custo para carga pequena (4) | 4 | 5 | 4 | 2 | 5 |
| Escala futura (3) | 2 | 3 | 4 | 5 | 5 |
| Controle/flexibilidade (3) | 5 | 5 | 2 | 5 | 2 |
| Facilidade de contratar/treinar (3) | 4 | 4 | 4 | 3 | 3 |

Preencha com **notas suas** e pesos do seu contexto, multiplique e some. O resultado deve virar um ADR (veja SIS-03).

## 10. O que escolher para 4 a 6 sistemas internos, time pequeno

Recomendação de ponto de partida (adapte ao seu contexto):

1. **Containers (Docker)** para padronizar o empacotamento: "roda igual em qualquer lugar".
2. **Docker Compose** em 1 ou 2 VMs, ou **PaaS gerenciado**, enquanto o time for pequeno.
3. **Banco de dados gerenciado** (ou VM dedicada com backup testado), **fora** do container da aplicação.
4. **Armazenamento de objetos** para arquivos grandes (desenhos CAD, PDFs), não o disco do servidor.
5. **Um balanceador/proxy reverso** na frente (Nginx/Traefik/serviço da cloud) com TLS.
6. **Kubernetes só quando** houver dor real: dezenas de serviços, vários times, necessidade de escala automática.

Para o **chão de fábrica**, considere um **servidor local (edge)** que mantém a operação com a internet fora (OPS-15).

## Erros comuns

| Erro | Efeito |
|---|---|
| Kubernetes para 3 aplicações | Meses de trabalho de plataforma, nenhum ganho de negócio |
| Tudo em uma máquina sem backup | Um disco com defeito encerra o projeto |
| App guardando estado/arquivos no disco local | Não escala, perde dados ao reiniciar |
| Dimensionar "no olho" | Máquina estourada em produção ou paga 5× o necessário |
| Imagem `latest` em produção | Deploy imprevisível |
| HA em tudo | Custo e complexidade sem necessidade |

## Exercícios

1. Dimensione (CPU, RAM, disco) um sistema de logística com 25 usuários simultâneos e pico de 10 req/s. Explicite as premissas e o headroom.
2. Para cada sistema da sua lista (comercial, engenharia 2D/3D, PCP, expedição, app mobile), diga: stateless ou stateful? Onde fica o estado?
3. Preencha a matriz da seção 9 com seus pesos e conclua em 5 linhas.
4. Explique para um gestor, sem jargão, por que "vamos de Kubernetes" pode ser um mau investimento agora.
5. Liste 3 situações da fábrica em que um servidor local é obrigatório mesmo usando cloud.

## Para memorizar

- Escolha o **degrau mais gerenciado** que atenda ao requisito.
- Aplicação **stateless**, estado em banco/objeto/cache.
- Escale **vertical primeiro**, horizontal quando necessário.
- Dimensione com **conta e medição**, com headroom.
- HA é custo: pague onde a parada dói.

Próximo: OPS-02 · Cloud: escolha e custos
