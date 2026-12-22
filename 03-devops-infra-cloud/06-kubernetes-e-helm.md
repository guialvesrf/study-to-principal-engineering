# OPS-06 · Kubernetes e Helm

> **Resumo:** Kubernetes (K8s) é um **orquestrador de containers**: você declara "quero 3 cópias desta aplicação, acessíveis nesta porta" e ele faz acontecer e **mantém** assim, mesmo se um servidor cair. Helm empacota os arquivos YAML em **charts** reutilizáveis. É poderoso, mas tem **custo operacional alto**: entenda *quando não usar* antes de aprender *como usar*.

**Tempo estimado:** 3h · **Pré-requisito:** OPS-04 (containers) e OPS-05 (Cloud Native).

## Glossário

| Termo | Em português claro |
|---|---|
| **Cluster** | Conjunto de máquinas gerenciadas pelo Kubernetes |
| **Node** | Cada máquina (física ou virtual) do cluster |
| **Pod** | Menor unidade: um ou mais containers que rodam juntos |
| **Deployment** | Declara quantas réplicas de um Pod e como atualizá-las |
| **Service** | Endereço estável para um grupo de Pods |
| **Ingress / Gateway API** | Regras de entrada: rotas HTTP de fora para dentro |
| **ConfigMap / Secret** | Configuração e segredos injetados nos Pods |
| **Namespace** | Divisão lógica do cluster (por time, ambiente ou sistema) |
| **PVC / PV** | Pedido de disco (claim) / o disco em si (volume) |
| **StatefulSet** | Como um Deployment, mas para aplicações com identidade e disco próprio |
| **Helm / Chart / Release** | Gerenciador de pacotes / o pacote / uma instalação do pacote |
| **kubectl** | Linha de comando para falar com o cluster |

## 1. Por que Kubernetes (e quando NÃO usar)

**Analogia do gerente de frota:** você diz "quero sempre 5 caminhões na rota". Se um quebra, o gerente envia outro, sem você pedir. Kubernetes é esse gerente.

O que ele resolve:
- Reiniciar o que falha; substituir máquinas ruins.
- Atualizar sem parar (rolling update) e reverter.
- Escalar réplicas conforme a carga (OPS-07).
- Padronizar a operação de muitos serviços e times.

### Quando NÃO usar

| Situação | Alternativa |
|---|---|
| Poucas aplicações (1 a 5) e time pequeno | Docker Compose em um servidor (OPS-04) |
| Aplicação interna sem exigência de alta disponibilidade | Servidor único + backup (OPS-14) |
| Ninguém no time para operar o cluster | PaaS ou serviço gerenciado (OPS-02) |
| Busca por "modernidade" sem problema concreto | Nenhuma: adie |

Regra: **Kubernetes é resposta a um problema que você já tem** (muitos serviços, alta disponibilidade entre máquinas, deploys frequentes), não um objetivo.

## 2. Arquitetura em resumo

```
┌─────────────── Control plane (cérebro) ───────────────┐
│ API server · etcd (estado) · scheduler · controllers  │
└───────────────────────────┬───────────────────────────┘
          ┌─────────────────┼──────────────────┐
   ┌──────▼──────┐   ┌──────▼──────┐    ┌──────▼──────┐
   │ Node 1      │   │ Node 2      │    │ Node 3      │
   │ kubelet     │   │ kubelet     │    │ kubelet     │
   │ [Pod][Pod]  │   │ [Pod][Pod]  │    │ [Pod]       │
   └─────────────┘   └─────────────┘    └─────────────┘
```

| Componente | Papel |
|---|---|
| **API server** | Porta de entrada: tudo passa por ele |
| **etcd** | Banco do estado do cluster (faça backup!) |
| **Scheduler** | Decide em qual node cada Pod roda |
| **Controllers** | Comparam "desejado × real" e corrigem |
| **kubelet** | Agente em cada node: executa os Pods |

Princípio central: **estado desejado × estado real**. Você declara; o sistema converge.

## 3. Objetos essenciais (YAML comentado)

### Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: producao         # separa ambientes ou sistemas
```

### Deployment (réplicas + atualização)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-pedidos
  namespace: producao
  labels: { app: api-pedidos }
spec:
  replicas: 3                       # três cópias
  selector:
    matchLabels: { app: api-pedidos }   # liga o Deployment aos seus Pods
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }   # atualiza sem derrubar
  template:
    metadata:
      labels: { app: api-pedidos }
    spec:
      containers:
        - name: api
          image: registro.exemplo.com/api-pedidos:1.4.2   # tag imutável, nunca latest
          ports: [{ containerPort: 3000 }]
          envFrom:
            - configMapRef: { name: api-pedidos-config }
          env:
            - name: DATABASE_URL           # segredo vem do Secret, não do YAML
              valueFrom:
                secretKeyRef: { name: api-pedidos-segredos, key: DATABASE_URL }
          resources:
            requests: { cpu: "250m", memory: "256Mi" }   # reserva garantida
            limits:   { cpu: "1",    memory: "512Mi" }   # teto
          readinessProbe:                  # pronto para tráfego? (OPS-07)
            httpGet: { path: /health/ready, port: 3000 }
          livenessProbe:                   # vivo? senão, reinicia
            httpGet: { path: /health/live, port: 3000 }
          securityContext:
            runAsNonRoot: true
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
```

### Service (endereço estável)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-pedidos
  namespace: producao
spec:
  type: ClusterIP                   # só dentro do cluster
  selector: { app: api-pedidos }    # envia para os Pods com este label
  ports:
    - port: 80
      targetPort: 3000
```

| Tipo de Service | Acesso |
|---|---|
| **ClusterIP** | Só dentro do cluster (padrão) |
| **NodePort** | Porta aberta em cada node (uso limitado) |
| **LoadBalancer** | Balanceador externo (nuvem ou solução local, como MetalLB) |

### Ingress (rotas HTTP de entrada)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-pedidos
  namespace: producao
spec:
  ingressClassName: nginx            # exige um controlador de Ingress instalado
  tls:
    - hosts: [api.exemplo.com.br]
      secretName: api-tls            # certificado (ex.: emitido por cert-manager)
  rules:
    - host: api.exemplo.com.br
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: api-pedidos, port: { number: 80 } }
```

**Gateway API** é a evolução do Ingress (separa papéis de infra e de aplicação). Para projetos novos, avalie-a na documentação oficial; muitos controladores já a suportam.

### ConfigMap e Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: api-pedidos-config, namespace: producao }
data:
  NODE_ENV: production
  LOG_LEVEL: info
---
# ATENÇÃO: não versione Secrets com valores reais no Git.
# Use um gerenciador (External Secrets, Sealed Secrets, cofre/Vault: SIS-25).
apiVersion: v1
kind: Secret
metadata: { name: api-pedidos-segredos, namespace: producao }
type: Opaque
stringData:
  DATABASE_URL: "<preenchido-por-ferramenta-de-segredos>"
```

Importante: o Secret do Kubernetes é apenas **codificado em base64**, não é criptografia forte por padrão. Habilite criptografia do etcd e restrinja o acesso (RBAC).

### Job e CronJob (tarefas)

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: fechamento-diario, namespace: producao }
spec:
  schedule: "0 22 * * 1-5"          # 22h, de segunda a sexta
  concurrencyPolicy: Forbid         # não sobrepõe execuções
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: fechamento
              image: registro.exemplo.com/api-pedidos:1.4.2
              command: ["node", "dist/fechamento.js"]
```

## 4. Gestão de estado

| Necessidade | Recurso |
|---|---|
| Disco que sobrevive ao Pod | **PersistentVolumeClaim** |
| Aplicação com identidade estável e disco próprio | **StatefulSet** |
| Banco de dados | Ver recomendação abaixo |

```yaml
# PVC: "preciso de 10 GiB de disco"
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: dados-app, namespace: producao }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
  # storageClassName depende do cluster (nuvem ou local); consulte o provedor
```

### Banco em Kubernetes × gerenciado

| | Banco **dentro** do K8s | Banco **gerenciado** (fora) |
|---|---|---|
| Esforço operacional | **Alto** (backup, failover, upgrade) | Baixo |
| Controle | Total | Limitado |
| Risco de perda de dados | Maior sem experiência | Menor |
| Custo | Infra própria | Pago ao provedor |

**Recomendação:** para dados importantes (pedido, financeiro, produção), prefira **banco gerenciado** ou um servidor de banco dedicado, e mantenha no K8s as aplicações **stateless**. Se rodar banco no cluster, use um **operador** maduro (ex.: CloudNativePG para Postgres) e **teste a restauração** (OPS-14).

## 5. Requests, limits, labels e seletores

| Conceito | Uso |
|---|---|
| **requests** | O que o Pod **precisa**: base do agendamento |
| **limits** | O teto: acima de memória, o Pod é morto (OOM); acima de CPU, é limitado |
| **labels** | Etiquetas `chave: valor` para organizar |
| **selector** | Escolhe objetos por label (Service → Pods) |

Erro comum: sem `requests/limits`, um Pod "faminto" derruba os vizinhos.

## 6. RBAC e NetworkPolicy (segurança básica)

```yaml
# RBAC: um papel que só LÊ Pods no namespace de produção
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: leitor-pods, namespace: producao }
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: suporte-le-pods, namespace: producao }
subjects:
  - kind: Group
    name: suporte                     # grupo vindo do provedor de identidade (SIS-25)
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: leitor-pods
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# NetworkPolicy: o banco só aceita conexões da API (exige plugin de rede compatível)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: banco-so-da-api, namespace: producao }
spec:
  podSelector: { matchLabels: { app: banco } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: { matchLabels: { app: api-pedidos } }
      ports: [{ port: 5432 }]
```

Princípio: **menor privilégio** (SIS-10, SIS-24). Por padrão, todo Pod fala com todo Pod; restrinja.

## 7. kubectl essencial (diagnóstico)

```bash
kubectl get pods -n producao                       # lista os Pods e seu estado
kubectl describe pod <nome> -n producao            # eventos: por que não inicia?
kubectl logs <pod> -n producao --tail=100 -f       # logs em tempo real
kubectl logs <pod> -n producao --previous          # logs da execução anterior (após crash)
kubectl exec -it <pod> -n producao -- sh           # shell (se a imagem tiver)
kubectl rollout status deployment/api-pedidos -n producao
kubectl rollout undo deployment/api-pedidos -n producao   # volta à versão anterior
kubectl top pods -n producao                       # uso de CPU/memória (requer metrics-server)
kubectl get events -n producao --sort-by=.lastTimestamp   # linha do tempo de eventos
```

Diagnóstico por estado do Pod:

| Estado | Causa provável |
|---|---|
| `Pending` | Sem recurso no cluster ou disco não disponível |
| `ImagePullBackOff` | Imagem ou credencial do registry errada |
| `CrashLoopBackOff` | A aplicação falha ao iniciar (veja `logs --previous`) |
| `OOMKilled` | Estourou o limite de memória |
| `Running` mas sem tráfego | `readinessProbe` falhando |

## 8. Helm: pacotes de YAML

**Analogia do kit de montagem:** em vez de editar dez arquivos YAML para cada ambiente, você tem um kit com **gabaritos** (templates) e um **arquivo de valores** com as medidas de cada ambiente.

### Estrutura de um chart

```
api-pedidos/
├── Chart.yaml            # nome e versão do chart
├── values.yaml           # valores padrão
├── values-producao.yaml  # sobrescritas por ambiente
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

### Chart.yaml e values

```yaml
# Chart.yaml
apiVersion: v2
name: api-pedidos
version: 0.1.0          # versão do chart
appVersion: "1.4.2"     # versão da aplicação
```

```yaml
# values.yaml (padrão)
replicaCount: 1
image:
  repository: registro.exemplo.com/api-pedidos
  tag: "1.4.2"
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { cpu: 500m, memory: 256Mi }
```

```yaml
# values-producao.yaml (só o que muda)
replicaCount: 3
resources:
  requests: { cpu: 250m, memory: 256Mi }
  limits:   { cpu: "1",  memory: 512Mi }
```

### Template (trecho)

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels: { app: {{ .Release.Name }} }
  template:
    metadata:
      labels: { app: {{ .Release.Name }} }
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

### Comandos

```bash
helm lint ./api-pedidos                                       # valida o chart
helm template ./api-pedidos -f values-producao.yaml           # mostra o YAML gerado, sem aplicar
helm upgrade --install api-pedidos ./api-pedidos \
  -n producao -f values-producao.yaml --atomic --timeout 5m   # instala ou atualiza; reverte se falhar
helm history api-pedidos -n producao                          # histórico de releases
helm rollback api-pedidos 3 -n producao                       # volta para a revisão 3
```

## 9. Kustomize (alternativa)

Em vez de templates, o **Kustomize** parte de YAML puro e aplica **camadas de ajuste** (overlays) por ambiente. Já vem embutido no `kubectl apply -k`.

| | Helm | Kustomize |
|---|---|---|
| Modelo | Templates + valores | YAML puro + patches |
| Empacotar e distribuir | **Sim** (charts) | Menos |
| Curva de aprendizado | Média (sintaxe de template) | Baixa |
| Bom para | Apps reutilizáveis, pacotes de terceiros | Configurações próprias por ambiente |

Muitos times usam **os dois**: Helm para instalar software de terceiros, Kustomize para os próprios manifestos.

## 10. Versões e depreciações

- Kubernetes lança versões várias vezes ao ano e **cada versão tem um prazo de suporte curto**.
- APIs são depreciadas e removidas: manifestos antigos podem parar de funcionar após um upgrade.
- Antes de atualizar: leia as notas de versão, rode `kubectl` com verificadores de API (ex.: `kubent`, `pluto`) e teste em ambiente separado.
- Verifique sempre a **documentação oficial** e a política de suporte do seu provedor.

## 11. Distribuições leves

| Distribuição | Uso |
|---|---|
| **kind** | Cluster em containers na sua máquina, ótimo para testes e CI |
| **minikube** | Cluster local para estudo |
| **k3s** | K8s enxuto, bom para servidores pequenos e **on-premises** |
| **Gerenciado (EKS, AKS, GKE)** | Nuvem: o provedor cuida do control plane (ver OPS-07) |

Para estudar: `kind` ou `minikube`. Para um servidor local da empresa: `k3s` é uma opção, mas **você assume a operação** (atualização, backup do etcd, segurança).

## 12. Custo operacional (o que ninguém conta)

| Tarefa recorrente | Frequência |
|---|---|
| Atualizar versão do cluster e dos componentes | Várias vezes ao ano |
| Backup e teste de restauração do etcd e dos volumes | Contínuo |
| Gerir certificados, ingress, DNS | Contínuo |
| Segurança (RBAC, políticas, imagens) | Contínuo |
| Observabilidade do cluster (OPS-10 a OPS-13) | Contínuo |
| Pessoas com conhecimento | Permanente |

Mesmo em serviços gerenciados, **você** cuida de tudo o que roda dentro do cluster. Custo de pessoas costuma superar o custo de máquinas (GES-03, TCO).

## 13. Quando Compose ou PaaS basta

| Pergunta | Se a resposta é "sim", prefira |
|---|---|
| Menos de 5 serviços e um time pequeno? | Docker Compose (OPS-04) |
| Aceita uma janela curta de indisponibilidade? | Servidor único + backup |
| Quer só publicar a aplicação, sem operar infraestrutura? | PaaS (OPS-02) |
| Tem exigência de alta disponibilidade, deploys frequentes e vários times? | **Kubernetes** |

## Erros comuns

| Erro | Efeito |
|---|---|
| Adotar K8s sem problema que o exija | Complexidade e custo sem retorno |
| Sem `requests/limits` | Vizinho barulhento derruba o node |
| `latest` como tag de imagem | Deploy não reproduzível |
| Secrets em texto no Git | Vazamento de credenciais |
| Banco de dados crítico no cluster sem experiência | Risco de perda de dados |
| Sem probes (OPS-07) | Tráfego vai para Pod que não está pronto |
| Ignorar o ciclo de atualização do K8s | Cluster sem suporte e inseguro |
| Dar `cluster-admin` a todos | Qualquer erro vira desastre |

## Exercícios

1. Suba um cluster local com `kind`, aplique o Deployment e o Service da seção 3 e acesse a aplicação com `kubectl port-forward`.
2. Provoque um `CrashLoopBackOff` (variável faltando) e diagnostique com `describe` e `logs --previous`.
3. Crie um chart Helm mínimo e instale com dois arquivos de valores diferentes (dev e produção).
4. Escreva o RBAC para que a equipe de suporte só leia logs e Pods.
5. Responda por escrito: para o seu caso, Compose, PaaS ou Kubernetes? Liste os 3 critérios que decidiram.

## Para memorizar

- K8s **converge o estado real ao estado desejado** que você declara.
- **Deployment + Service + Ingress + ConfigMap/Secret** são o essencial.
- **requests/limits, probes, RBAC e NetworkPolicy** são obrigatórios em produção.
- **Banco crítico: prefira gerenciado**; aplicações **stateless** no cluster.
- **Helm** empacota; **Kustomize** ajusta por ambiente.
- O maior custo é **operar**, não pagar as máquinas.

## Aplicação ao cenário industrial (hipótese)

Para quatro a seis sistemas internos com time pequeno (comercial integrado, engenharia, validação, PCP, logística), a hipótese em SIS-28 é um **monolito modular**: um ou dois deploys, não dezenas. Nesse perfil, **Compose em um servidor** (OPS-04) ou um **PaaS/Kubernetes gerenciado** pequeno costumam ser suficientes; um cluster próprio em `k3s` só se justifica se a fábrica exigir **alta disponibilidade local** e houver quem o opere. Mantenha o banco gerenciado ou em servidor dedicado com backup testado (OPS-14). Valide com a operação o custo de uma hora de fábrica parada antes de decidir o nível de disponibilidade.

Próximo: OPS-07 · Resiliência, autoscaling (HPA, probes) e clusters gerenciados (EKS)
