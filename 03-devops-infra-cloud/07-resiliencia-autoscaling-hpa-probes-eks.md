# OPS-07 · Resiliência, autoscaling (HPA, probes) e clusters gerenciados (EKS)

> **Resumo:** em Kubernetes, resiliência não vem de graça: vem de **configurar bem** probes, recursos, réplicas e escala. Este estudo ensina a configurar cada peça (e os erros que derrubam tudo em cascata) e a decidir **se vale operar um cluster gerenciado como o Amazon EKS** ou se uma opção mais simples atende melhor um time pequeno.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-04 (containers) e OPS-06 (Kubernetes e Helm). Ajuda ter lido OPS-01 e OPS-02.

## Glossário

| Termo | Em português claro |
|---|---|
| **Liveness probe** | "Você está vivo?" Se falhar, o contêiner é **reiniciado** |
| **Readiness probe** | "Você está pronto para receber tráfego?" Se falhar, sai do balanceador (sem reiniciar) |
| **Startup probe** | "Já terminou de subir?" Dá tempo a aplicações lentas antes das outras probes |
| **Request / Limit** | Quanto de CPU/RAM o pod **reserva** (request) e o **máximo** que pode usar (limit) |
| **QoS** | Classe de prioridade do pod quando o nó fica sem recurso (Guaranteed, Burstable, BestEffort) |
| **HPA** | Horizontal Pod Autoscaler: aumenta/diminui o **número de pods** |
| **VPA** | Vertical Pod Autoscaler: ajusta **requests** de cada pod |
| **KEDA** | Escala por eventos externos (ex.: tamanho de fila) |
| **PDB** | PodDisruptionBudget: mínimo de pods que devem ficar de pé durante manutenção |
| **EKS** | Kubernetes gerenciado da AWS (a AWS opera o plano de controle) |
| **Node group** | Conjunto de máquinas (nós) onde os pods rodam |

## 1. Probes: o "médico" de cada contêiner

**Analogia do hospital:** a *liveness* é checar se o paciente tem pulso (se não tiver, intervém). A *readiness* é checar se ele está apto a atender visitas (se não estiver, fecha a porta, mas não o reanima). A *startup* é dar tempo para quem acabou de acordar da anestesia.

| Probe | Falhou, o que acontece | Use para | Não use para |
|---|---|---|---|
| **Liveness** | Reinicia o contêiner | Detectar travamento irrecuperável (deadlock) | Checar banco ou serviços externos |
| **Readiness** | Tira do balanceador | Dependências **necessárias** estão prontas, cache aquecido | Reiniciar |
| **Startup** | Mantém as outras desligadas até passar | Apps com início lento (JVM, migrações, carregar modelos) | Monitoramento contínuo |

### Erros que causam cascata (o mais perigoso desta seção)

| Erro | Consequência |
|---|---|
| Liveness chamando o **banco** | Banco lento → todos os pods "morrem" juntos → reinício em massa → piora |
| Timeout curto demais | Pico de carga → falsa falha → reinício → menos capacidade |
| Readiness igual à liveness | Pod sobrecarregado é reiniciado em vez de só ser poupado |
| Sem startup probe em app lento | Liveness mata o pod antes de terminar de subir (loop de reinícios) |

### Endpoint em TypeScript

```ts
// health.ts: dois endpoints com responsabilidades diferentes.
import express from "express";

const app = express();
let pronto = false; // vira true quando a aplicação terminou de iniciar

// Liveness: só diz "o processo responde". NÃO consulta dependências.
app.get("/healthz", (_req, res) => res.status(200).send("ok"));

// Readiness: diz "posso receber tráfego" (inclui dependências essenciais).
app.get("/readyz", async (_req, res) => {
  if (!pronto) return res.status(503).send("iniciando");
  try {
    await verificarBanco(); // consulta leve (SELECT 1); falha => tira do balanceador
    return res.status(200).send("ok");
  } catch {
    return res.status(503).send("dependência indisponível");
  }
});

// Ao iniciar: marca pronto; ao receber SIGTERM: marca não pronto e drena (ver seção 6).
```

### YAML das probes

```yaml
# Trecho do Deployment: probes com tempos pensados.
startupProbe:                # dá até 30 x 5s = 150s para a app subir
  httpGet: { path: /healthz, port: 3000 }
  failureThreshold: 30
  periodSeconds: 5
livenessProbe:               # só detecta travamento; tolerante
  httpGet: { path: /healthz, port: 3000 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
readinessProbe:              # sensível: tira do tráfego rápido
  httpGet: { path: /readyz, port: 3000 }
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 2
```

## 2. Requests, limits e QoS

| Conceito | Efeito |
|---|---|
| **Request** | O que o escalonador **garante** ao pod. Define onde ele cabe |
| **Limit de CPU** | Acima disso, o pod é **estrangulado** (fica lento) |
| **Limit de memória** | Acima disso, o pod é **morto** (OOMKilled) |

| Classe QoS | Quando | Prioridade sob pressão |
|---|---|---|
| **Guaranteed** | request = limit (CPU e RAM) | Mais protegido |
| **Burstable** | request < limit | Intermediário |
| **BestEffort** | sem request/limit | Primeiro a ser removido |

```yaml
resources:
  requests: { cpu: "250m", memory: "256Mi" }   # reserva (base do HPA e do custo)
  limits:   { memory: "512Mi" }                # limite de RAM; CPU sem limit evita estrangulamento
```

Regras práticas: **sempre** defina requests (o HPA percentual depende deles); defina limit de memória; avalie **não** limitar CPU em serviços sensíveis a latência. Calibre com métricas reais (OPS-13), não com palpite.

## 3. HPA (Horizontal Pod Autoscaler)

**Analogia do caixa de supermercado:** quando a fila passa de um tamanho, abre-se outro caixa; quando esvazia, fecha-se com calma para não oscilar.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api-pedidos }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api-pedidos }
  minReplicas: 2                 # nunca menos de 2 (alta disponibilidade)
  maxReplicas: 10                # teto: protege o custo e o banco
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 65 }  # 65% do REQUEST
  behavior:
    scaleUp:                     # sobe rápido
      stabilizationWindowSeconds: 0
      policies: [{ type: Percent, value: 100, periodSeconds: 60 }]
    scaleDown:                   # desce devagar (evita "serra")
      stabilizationWindowSeconds: 300
      policies: [{ type: Pods, value: 1, periodSeconds: 120 }]
```

| Métrica | Quando usar | Cuidado |
|---|---|---|
| **CPU** | Serviços limitados por processamento | Não reflete espera de I/O |
| **Memória** | Raro como gatilho | Memória nem sempre baixa ao reduzir carga |
| **Customizada** (req/s, latência) | Quando CPU não reflete a carga | Exige adaptador de métricas (OPS-13) |
| **Externa** (fila) | Consumidores de fila | Em geral via KEDA |

**Limite do HPA:** escalar pods não ajuda se o gargalo é o **banco**. Mais pods = mais conexões. Controle com pool e teto de réplicas.

## 4. VPA, KEDA e escala de nós

| Ferramenta | O que faz | Bom para |
|---|---|---|
| **VPA** | Sugere/ajusta requests e limits | Descobrir o tamanho certo (modo recomendação) |
| **KEDA** | Escala pods por evento (fila SQS/RabbitMQ/Kafka), inclusive a **zero** | Workers de fila (ex.: gerar PDF de ordem de produção) |
| **Cluster Autoscaler / Karpenter** | Adiciona/remove **nós** conforme pods pendentes | Quando o HPA pede mais pods e não há espaço |

Cadeia de escala: **carga sobe → HPA cria pods → faltou espaço → autoscaler de nós cria máquina** (leva minutos). Por isso mantenha **folga** (headroom) para picos curtos.

## 5. Alta disponibilidade dentro do cluster

```yaml
# PodDisruptionBudget: durante manutenção, nunca derrube abaixo de 1 pod de 2.
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: api-pedidos }
spec:
  minAvailable: 1
  selector: { matchLabels: { app: api-pedidos } }
---
# Espalhar réplicas por zonas/nós: uma zona caída não derruba o serviço.
# (trecho do template do pod)
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector: { matchLabels: { app: api-pedidos } }
```

| Prática | Benefício |
|---|---|
| ≥ 2 réplicas + PDB | Sobrevive a manutenção de nós |
| Spread por zona | Sobrevive à queda de uma zona (AZ) |
| Anti-afinidade | Evita duas réplicas no mesmo nó |

## 6. Deploy sem derrubar: rolling update e graceful shutdown

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%          # pode criar até 25% de pods extras durante a troca
    maxUnavailable: 0      # nunca reduzir capacidade (serviços críticos)
```

```ts
// Encerramento gracioso: ao receber SIGTERM, para de aceitar novas requisições,
// termina as em andamento e só então sai. Evita erro 502 durante o deploy.
process.on("SIGTERM", () => {
  pronto = false;                       // readiness passa a falhar: sai do balanceador
  setTimeout(() => {                    // pequena espera para a rede "esquecer" o pod
    servidor.close(() => process.exit(0));
  }, 5000);
});
```

No pod, ajuste `terminationGracePeriodSeconds` acima do tempo da maior requisição.

## 7. Calibrar com teste de carga e caos

1. **Teste de carga** (k6, Locust): suba o tráfego até o ponto em que a latência piora. Esse é o limite **por pod**.
2. Defina o gatilho do HPA **abaixo** desse ponto (ex.: 65% da CPU request).
3. **Caos (conceito):** derrube um pod, um nó, uma dependência, **em homologação primeiro**, e observe se o sistema se recupera. Comece pequeno e com hipótese ("se um nó cair, o p95 continua < 500 ms").

## 8. Amazon EKS e clusters gerenciados

### 8.1 Quem opera o quê

| Camada | Você opera | O provedor opera (EKS) |
|---|---|---|
| Plano de controle (API server, etcd) | Não | **Sim** (alta disponibilidade, atualização do control plane sob sua ordem) |
| Nós (máquinas) | **Sim**, ou delegue com *managed node groups* | Managed node groups: ele automatiza criação/atualização, **você** decide versão e janelas |
| Nós sem servidor (**Fargate**) | Só define o pod | Gerencia a máquina; menos controle e algumas limitações |
| Add-ons (CNI, DNS, kube-proxy) | Versão e configuração | Oferece como add-ons gerenciados |
| Aplicações, segurança do pod, rede interna | **Sim** | Não |
| Atualizações de versão do Kubernetes | **Sim** (planejar, testar, executar) | Fornece as versões |

> Modelo de responsabilidade compartilhada (OPS-02): "gerenciado" **não** quer dizer "sem operação". Atualizar versão do cluster várias vezes ao ano é trabalho seu.

### 8.2 Peças que você precisa entender

| Peça | Para quê | Observação |
|---|---|---|
| **VPC CNI** | Rede dos pods (IP da VPC por pod) | Planeje faixas de IP: podem acabar |
| **Ingress / Load Balancer** | Entrada de tráfego | Controlador específico da AWS |
| **IAM para service accounts** (IRSA ou *EKS Pod Identity*; verifique o nome e o método atuais na documentação oficial) | Dar permissão AWS **por pod**, sem chave estática | Evita credencial em variável de ambiente |
| **Armazenamento** (EBS/EFS) | Volumes persistentes | Preferir banco gerenciado para dados críticos |
| **Observabilidade** | Logs/métricas do cluster | Ver OPS-10 a OPS-13 |

### 8.3 Como estimar o custo (sem cravar valores)

| Item | Pergunte |
|---|---|
| Taxa do plano de controle | Valor por cluster/hora (consulte a página de preços oficial) |
| Nós (compute) | Tipo de instância × quantidade × horas; on-demand × reservada |
| Armazenamento | GB × tipo de volume + snapshots |
| Rede | Load balancers + **tráfego de saída (egress)** + entre zonas |
| Observabilidade | Volume de logs e métricas (OPS-13) |
| **Pessoas** | Horas de operação e atualização (o custo mais subestimado) |

Use a **calculadora oficial do provedor** com os números do seu levantamento (SIS-02, SIS-08) e some o custo de pessoas (GES-03).

### 8.4 Alternativas

| Opção | Resumo | Quando considerar |
|---|---|---|
| **EKS / AKS / GKE** | Kubernetes gerenciado | Muitos serviços, necessidade de ecossistema K8s, time com experiência |
| **ECS (com Fargate ou EC2)** | Orquestrador da AWS, mais simples | Time pequeno, já na AWS, poucos serviços |
| **PaaS** (App Service, Cloud Run, Elastic Beanstalk, plataformas de deploy) | Você entrega o contêiner/código | Menor esforço operacional |
| **k3s / Docker Compose em VM** | Leve, autogerido | Poucos serviços, ambiente local de fábrica (OPS-15) |
| **VMs com systemd/Compose** | Simples e conhecido | 1 a 3 aplicações estáveis |

## 9. Matriz de decisão (time pequeno, 4 a 6 sistemas internos)

Pesos de 1 a 5 e notas de 1 a 5 (maior = melhor). Ajuste os pesos à sua realidade (SIS-02).

| Critério | Peso | EKS | ECS/Fargate | PaaS | VMs + Compose |
|---|---|---|---|---|---|
| Simplicidade operacional | 5 | 2 | 4 | 5 | 4 |
| Custo total (inclui pessoas) | 4 | 2 | 3 | 3 | 4 |
| Flexibilidade/ecossistema | 3 | 5 | 3 | 2 | 2 |
| Escala e HA | 3 | 5 | 4 | 4 | 2 |
| Portabilidade (lock-in) | 2 | 4 | 2 | 2 | 5 |
| **Total ponderado** | | **56** | **57** | **59** | **58** |

Leitura: a diferença é **pequena**, e isso é um dado: o resultado depende dos pesos. Com peso alto em simplicidade, **PaaS ou ECS** tendem a vencer para time pequeno; **EKS** compensa quando há muitos serviços, necessidades especiais (operadores, malha de serviço) ou equipe de plataforma. **Os números são ilustrativos: refaça com os seus.**

### ADR de exemplo

```markdown
# ADR-0xx: Hospedar os sistemas internos em ECS/Fargate (e não EKS) na primeira fase

- Data: DD/MM/AAAA · Status: Proposta
- Contexto: 4-6 sistemas, time de 3 devs, sem time de plataforma; prioridade: simplicidade e consistência.
- Decisão: ECS/Fargate com banco gerenciado; contêineres padronizados (OPS-04).
- Alternativas: EKS (flexível, mas custo operacional alto agora); VMs (simples, mas HA manual).
- Consequências: (+) menos operação; (-) menos portabilidade; (!) reavaliar se passar de ~15 serviços.
- Gatilho de revisão: necessidade de operadores K8s ou contratação de time de plataforma.
```

## Erros comuns

- Liveness checando banco ou API externa (reinício em cascata).
- HPA sem **requests** definidos, ou `maxReplicas` sem pensar no banco.
- Uma única réplica "porque é interno".
- Atualizar o cluster só quando a versão sai do suporte.
- Escolher EKS por moda, sem time para operar.

## Exercícios

1. Escreva as três probes de uma API de PCP que demora 90 s para subir (carrega dados de roteiros).
2. Calcule: um pod aguenta 80 req/s com p95 aceitável; pico esperado é 400 req/s. Quantas réplicas e qual `averageUtilization` você configura?
3. Monte sua própria matriz de decisão com os pesos da sua empresa e justifique cada nota.
4. Escreva o ADR para "operar cluster gerenciado × ECS" para o seu cenário.
5. Descreva um experimento de caos simples (hipótese, ação, métrica) para a API de pedidos.

## Para memorizar

- Liveness = reiniciar; readiness = tirar do tráfego; startup = dar tempo.
- Liveness **nunca** depende de serviços externos.
- HPA escala pods; autoscaler de nós escala máquinas; o banco continua sendo o gargalo.
- "Gerenciado" ≠ "sem operação". Conte o custo de **pessoas**.
- Time pequeno: comece pela opção **mais simples** que atende e registre o gatilho de revisão.

## Aplicação ao cenário industrial (hipótese)

- Fluxo comercial → engenharia 2D/3D → PCP → logística/expedição: o **PCP** e a **expedição** são os mais sensíveis à indisponibilidade no turno (SIS-02); eles merecem ≥ 2 réplicas e PDB.
- O módulo de **engenharia** (processamento de arquivos CAD) tem picos pesados: candidato a **worker com KEDA** por fila, escalando a zero fora do expediente.
- Se a fábrica tem internet instável, parte do sistema pode rodar **local** (k3s ou Compose) e o restante na nuvem (OPS-15).
- Para um time pequeno com 4-6 sistemas, a hipótese inicial é **ECS/PaaS**; EKS só se surgirem os gatilhos do ADR. Valide com números reais.

Próximo: OPS-08 · Terraform avançado
