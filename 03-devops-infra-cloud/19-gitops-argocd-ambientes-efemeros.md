# OPS-19 · GitOps (Argo CD) e ambientes efêmeros

> **Resumo:** GitOps é operar a infraestrutura e as aplicações **a partir de um repositório Git**: o estado desejado fica escrito em arquivos versionados, e um agente dentro do ambiente **compara continuamente** o que está rodando com o que está no Git, corrigindo qualquer diferença. Deploy vira **merge**, rollback vira **git revert** e a auditoria é o histórico do Git.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-03, OPS-06 e OPS-09).

## Glossário

| Termo | Em português claro |
|---|---|
| **GitOps** | Git como **fonte da verdade** do estado desejado da infraestrutura e das aplicações |
| **Estado desejado** | O que **deveria** estar rodando (descrito em YAML) |
| **Reconciliação** | O agente compara estado real × desejado e corrige a diferença |
| **Drift** | Diferença entre o que está no Git e o que está rodando (alguém mexeu "na mão") |
| **Pull × push** | Pull: o agente **puxa** do Git. Push: o pipeline **empurra** para o cluster |
| **Argo CD** | Ferramenta GitOps para Kubernetes (projeto da CNCF) |
| **Flux** | Outra ferramenta GitOps para Kubernetes (CNCF) |
| **Kustomize / Helm** | Formas de parametrizar manifestos por ambiente |
| **Ambiente efêmero** | Ambiente temporário criado sob demanda (ex.: por pull request) e destruído depois |
| **Sync** | Aplicar no cluster o estado do Git |

## 1. Os 4 princípios do OpenGitOps

| # | Princípio | Em português |
|---|---|---|
| 1 | **Declarativo** | Você descreve **o que** quer (YAML), não os passos |
| 2 | **Versionado e imutável** | Todo o estado está no Git, com histórico e revisão |
| 3 | **Puxado automaticamente** | Um agente **busca** as mudanças aprovadas |
| 4 | **Reconciliado continuamente** | O agente **corrige** desvios sem ninguém pedir |

**Analogia do termostato:** você define 22 °C (estado desejado). O termostato mede e liga ou desliga o ar sozinho (reconciliação). Você não fica ajustando manualmente.

## 2. Push × pull

```mermaid
flowchart LR
    subgraph Push["Push (CI/CD tradicional)"]
        P1[Pipeline] -->|kubectl apply<br/>com credenciais do cluster| P2[Cluster]
    end
    subgraph Pull["Pull (GitOps)"]
        G[(Git: config)] --> A[Agente no cluster<br/>Argo CD / Flux]
        A -->|aplica e reconcilia| K[Cluster]
    end
```

| | Push | Pull (GitOps) |
|---|---|---|
| Credencial do cluster | **Fica no pipeline** (risco) | Fica **dentro** do cluster |
| Drift | Não detecta | **Detecta e corrige** |
| Auditoria | Logs do pipeline | **Histórico do Git** |
| Rollback | Rodar pipeline antigo | `git revert` |
| Bom para | Sistemas simples | Muitos ambientes e serviços |

## 3. Repositórios: aplicação × configuração

| Repositório | Conteúdo | Quem muda |
|---|---|---|
| **Aplicação** | Código-fonte, testes, Dockerfile | Devs |
| **Configuração (config/gitops)** | Manifestos Kubernetes/Helm/Kustomize **por ambiente** | Pipeline (nova versão de imagem) e plataforma |

Fluxo típico:
1. PR no repositório da aplicação → CI testa, constrói e **publica a imagem** (com SBOM e assinatura, OPS-16).
2. O pipeline abre um **PR no repositório de configuração** atualizando a tag da imagem.
3. Após revisão/aprovação, o merge muda o estado desejado.
4. O Argo CD aplica no cluster.

Separar evita que um commit de código dispare mudanças de infraestrutura sem querer, e dá **permissões diferentes** a cada repositório.

### Estrutura de pastas (Kustomize com overlays)

```
config-apps/
├── apps/
│   └── pcp-api/
│       ├── base/                     # manifestos comuns a todos os ambientes
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── kustomization.yaml
│       └── overlays/
│           ├── homologacao/          # só o que muda: réplicas, URL, recursos
│           │   ├── kustomization.yaml
│           │   └── patch-replicas.yaml
│           └── producao/
│               ├── kustomization.yaml
│               └── patch-replicas.yaml
└── argocd/
    ├── projeto-industrial.yaml       # AppProject
    └── applicationset-ambientes.yaml
```

## 4. Argo CD na prática

| Objeto | Função |
|---|---|
| **Application** | "Esta pasta do Git deve estar neste namespace deste cluster" |
| **AppProject** | Limites: de quais repositórios e para quais clusters/namespaces o projeto pode implantar |
| **ApplicationSet** | Gera várias Applications a partir de uma lista/regra (ambientes, clusters, PRs) |

### Exemplo de Application (comentado)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: pcp-api-producao
  namespace: argocd
spec:
  project: industrial                  # limita o que esta app pode fazer
  source:
    repoURL: https://git.exemplo.interno/plataforma/config-apps.git
    targetRevision: main
    path: apps/pcp-api/overlays/producao   # pasta que descreve o estado desejado
  destination:
    server: https://kubernetes.default.svc
    namespace: pcp
  syncPolicy:
    automated:
      prune: true        # remove do cluster o que foi removido do Git
      selfHeal: true     # desfaz alterações manuais (corrige drift)
    syncOptions:
      - CreateNamespace=true
```

### Conceitos de sincronização

| Opção | Efeito | Cuidado |
|---|---|---|
| **auto-sync** | Aplica sozinho após cada merge | Em produção, avalie exigir aprovação no PR |
| **selfHeal** | Reverte mudanças manuais | Avise o time: "mexer no cluster na mão" deixa de funcionar |
| **prune** | Apaga recursos órfãos | Teste em homologação antes |
| **Health** | Argo avalia se o recurso está saudável | Use junto de *probes* (OPS-07) |
| **Sync waves / hooks** | Ordem de aplicação (ex.: migração de banco antes da app) | Migrações em *expand/contract* (OPS-03) |

## 5. ApplicationSet: um modelo, vários ambientes

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: pcp-api-ambientes
  namespace: argocd
spec:
  generators:
    - list:
        elements:                       # um item por ambiente
          - ambiente: homologacao
          - ambiente: producao
  template:
    metadata:
      name: 'pcp-api-{{ambiente}}'
    spec:
      project: industrial
      source:
        repoURL: https://git.exemplo.interno/plataforma/config-apps.git
        targetRevision: main
        path: 'apps/pcp-api/overlays/{{ambiente}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'pcp-{{ambiente}}'
      syncPolicy:
        automated: { prune: true, selfHeal: true }
```

## 6. Argo CD × Flux

| | Argo CD | Flux |
|---|---|---|
| Interface | **UI web** rica (visualiza o estado) | Foco em CLI/CRDs, menos UI nativa |
| Modelo | Aplicações e projetos | Conjunto de controladores (GitRepository, Kustomization, HelmRelease) |
| Multi-cluster | ApplicationSet | Bom suporte nativo |
| Curva | Visual e didático | Mais "kubernetes-nativo" |
| Escolha | Times que querem visibilidade | Times que preferem automação pura |

Ambos são maduros; escolha pelo **encaixe com o time** e confirme os recursos na documentação atual.

## 7. Promoção entre ambientes

```mermaid
flowchart LR
    A[CI publica imagem<br/>v1.8.2] --> B[PR atualiza<br/>overlay homologação]
    B --> C[Merge: Argo CD<br/>aplica em homologação]
    C --> D[Testes de aceite<br/>e validação do negócio]
    D --> E[PR de promoção<br/>overlay produção]
    E --> F[Aprovação humana<br/>e merge]
    F --> G[Argo CD aplica<br/>em produção]
```

- **A mesma imagem** (mesmo digest) sobe em todos os ambientes; muda só a configuração.
- A promoção para produção é **um PR**: revisável, auditável e reversível.

## 8. Segredos em GitOps

**Regra absoluta:** **nunca** commite segredo em texto claro no Git.

| Solução | Ideia |
|---|---|
| **Sealed Secrets** | Você cifra o segredo com a chave pública do cluster; só o cluster decifra; o arquivo cifrado pode ir ao Git |
| **SOPS** (com KMS/age) | Cifra valores dentro do YAML; o Git guarda o YAML cifrado |
| **External Secrets Operator** | O Git guarda **apenas a referência**; o valor vem de um cofre (Vault, gerenciador de segredos da nuvem) |

Preferência para cenários maiores: **External Secrets + cofre** (rotação e auditoria centralizadas, ver SIS-25).

## 9. Rollback, drift e auditoria

| Situação | Como fica em GitOps |
|---|---|
| Deploy ruim | `git revert` do commit → Argo CD volta o estado |
| Alguém alterou o cluster na mão | Argo CD marca **OutOfSync** e (com selfHeal) corrige |
| "Quem mudou o quê e quando?" | `git log` e o histórico de PRs |
| Recuperar o ambiente inteiro | Reaplicar o repositório em um cluster novo |

**Cuidado:** rollback de **código** é fácil; rollback de **dados** (migração de banco) não é. Planeje com expand/contract (OPS-03) e backups (OPS-14).

## 10. Entrega progressiva: Argo Rollouts

O **Argo Rollouts** estende o Kubernetes com estratégias **canary** e **blue-green**, com análise automática:

| Estratégia | Como funciona | Quando |
|---|---|---|
| **Canary** | 5% → 25% → 100% do tráfego, avaliando métricas entre as etapas | Mudanças de risco médio/alto |
| **Blue-green** | Sobe a nova versão ao lado e troca o tráfego de uma vez | Quando o retorno rápido importa |
| **Análise automática** | Consulta métricas (erros, latência) e aborta se piorar | Ligado a SLOs (OPS-13) |

Detalhes de estratégias seguras de deploy em OPS-09.

## 11. Observabilidade e permissões do GitOps

- **Monitore o GitOps:** apps `OutOfSync`, `Degraded`, falhas de sync e latência de reconciliação (alerta).
- **RBAC do Argo CD:** quem pode sincronizar produção? (idealmente só a automação e um grupo pequeno).
- **AppProject** limita repositórios e namespaces de destino, protegendo ambientes entre times.
- **Proteja o repositório de configuração:** branch protegida, revisão obrigatória, assinatura de commits (opcional).
- **Auditoria:** exporte eventos do Argo CD para o seu sistema de logs (OPS-10).

## 12. Ambientes efêmeros (preview por pull request)

**Analogia da maquete:** antes de construir o prédio, você monta uma maquete para as pessoas opinarem. O ambiente efêmero é a **maquete funcional** de cada mudança.

```mermaid
flowchart LR
    PR[Abre PR] --> G[ApplicationSet detecta<br/>o PR]
    G --> E[Cria ambiente<br/>pcp-pr-123]
    E --> S[Carrega dados<br/>fictícios - seed]
    S --> U[URL do preview<br/>comentada no PR]
    U --> R[Revisão por dev,<br/>QA e negócio]
    R --> M[Merge ou fechamento]
    M --> X[Ambiente destruído<br/>automaticamente]
```

### ApplicationSet com gerador de pull requests (exemplo)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: pcp-api-previews
  namespace: argocd
spec:
  generators:
    - pullRequest:
        github:
          owner: empresa
          repo: pcp-api
          tokenRef:                      # token vem de um Secret, nunca no YAML
            secretName: github-token
            key: token
        requeueAfterSeconds: 120         # verifica novos PRs a cada 2 minutos
  template:
    metadata:
      name: 'pcp-api-pr-{{number}}'
    spec:
      project: previews
      source:
        repoURL: https://git.exemplo.interno/empresa/pcp-api.git
        targetRevision: '{{head_sha}}'
        path: deploy/preview
        kustomize:
          nameSuffix: '-pr-{{number}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'preview-pr-{{number}}'
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

### Regras para ambientes efêmeros

| Tema | Regra |
|---|---|
| **Dados** | **Somente fictícios** (seed). Nunca copiar dados reais de clientes (LGPD) |
| **TTL** | Destruir ao fechar o PR e **após N dias sem uso** (ex.: 7) |
| **Custo** | Recursos pequenos, limites por namespace, orçamento e alertas (OPS-02) |
| **Segurança** | Sem acesso à produção; URL protegida por autenticação |
| **Integrações externas** | Usar *sandbox* ou fakes (provedor Pix, transportadora) |
| **Limpeza** | Rotina que remove órfãos (ambientes sem PR) |

## 13. Quando GitOps vale

| Sinal | GitOps? |
|---|---|
| Vários ambientes e serviços em Kubernetes | **Sim** |
| Necessidade de auditoria e rollback simples | **Sim** |
| Múltiplos clusters/regiões | **Sim** |
| 1 servidor com Docker Compose | Excesso; um pipeline simples basta |
| Time sem Kubernetes | Aprenda o básico antes (OPS-06) |

## 14. Checklist de adoção

- [ ] Repositório de configuração separado, com branch protegida e revisão
- [ ] Estrutura base + overlays por ambiente
- [ ] Segredos fora do Git (External Secrets/Sealed Secrets/SOPS)
- [ ] AppProject com limites; RBAC definido
- [ ] Alertas de `OutOfSync` e falha de sync
- [ ] Promoção por PR documentada
- [ ] Plano de rollback testado, inclusive para banco
- [ ] Equipe avisada de que **mudança manual no cluster será revertida**

## Erros comuns

- Segredo em texto claro no repositório.
- Ativar `selfHeal` e `prune` em produção sem testar em homologação.
- Um repositório único misturando código e configuração, com permissões iguais.
- Ambientes efêmeros que ninguém destrói (conta de nuvem explode).
- Usar dados reais nos previews.
- Adotar GitOps sem observar a saúde do próprio Argo CD.

## Exercícios

1. Desenhe a árvore de pastas do repositório de configuração para 3 sistemas (PCP, engenharia, logística) e 2 ambientes.
2. Escreva uma Application que sincronize `apps/engenharia/overlays/homologacao` sem prune.
3. Descreva o fluxo de **rollback** de uma versão ruim, incluindo o que fazer se houve migração de banco.
4. Defina as regras de TTL e custo para os previews de um sistema de engenharia que usa arquivos CAD grandes.
5. Liste 3 situações em que você **não** adotaria GitOps.

## Para memorizar

- GitOps: Git como fonte da verdade + agente que reconcilia (pull).
- Deploy = merge; rollback = `git revert`; auditoria = histórico do Git.
- Segredo nunca em claro: cofre + External Secrets, Sealed Secrets ou SOPS.
- Preview por PR com **dados fictícios**, TTL e limite de custo.
- Para 1 servidor, GitOps é exagero.

## Aplicação ao cenário industrial (hipótese)

- Se o monolito modular (SIS-28) rodar em **um ou poucos servidores** sem Kubernetes, comece com pipeline simples e **IaC** (OPS-03, OPS-08); GitOps entra quando houver cluster e vários ambientes.
- **Previews por PR** ajudam a validar a integração comercial↔engenharia com dados fictícios de pedidos, sem tocar produção.
- No chão de fábrica, o modelo **pull** é vantajoso: o agente local busca a configuração aprovada mesmo com internet instável (OPS-15), reconciliando quando a conexão volta.
- Configuração de impressoras de etiqueta e integrações de expedição pode ser versionada por ambiente, com auditoria de mudanças.
- Hipótese a validar: existe cluster Kubernetes na empresa? Se não, não comece por aqui.

Próximo: GES-06 · ARB e governança arquitetural em larga escala
