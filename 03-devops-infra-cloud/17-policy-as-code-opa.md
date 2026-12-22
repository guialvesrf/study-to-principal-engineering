# OPS-17 · Policy as Code (OPA e Rego)

> **Resumo:** "policy as code" é transformar **regras da empresa** (ex.: "bucket nunca público", "todo recurso tem tag de centro de custo", "contêiner sem limite de memória não sobe") em **código versionado e testado**, que roda **automaticamente** no pipeline, no cluster e nas APIs. Em vez de depender de revisão manual e boa vontade, a regra **se aplica sozinha**.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-03, OPS-09 e OPS-16).

## Glossário

| Termo | Em português claro |
|---|---|
| **Policy (política)** | Regra de conformidade ("é permitido / é proibido") |
| **OPA** | *Open Policy Agent*: motor de políticas de uso geral (projeto da CNCF) |
| **Rego** | Linguagem declarativa para escrever políticas no OPA |
| **input** | Os dados que você manda para avaliar (um YAML, um JSON de `terraform plan`, uma requisição) |
| **data** | Dados auxiliares carregados no OPA (lista de papéis, regiões permitidas) |
| **Conftest** | Ferramenta para testar arquivos de configuração com políticas Rego (CI) |
| **Gatekeeper** | Integração do OPA como *admission controller* do Kubernetes |
| **Kyverno** | Motor de políticas nativo do Kubernetes, escrito em YAML |
| **Admission controller** | "Porteiro" do cluster: aceita ou rejeita objetos antes de criá-los |
| **Guardrail × gate** | Guardrail guia (avisa ou impede o erro óbvio); gate é aprovação humana |

## 1. Por que policy as code

**Analogia do crachá com catraca:** uma regra escrita no manual ("só entra quem tem crachá") depende de alguém lembrar. A **catraca** aplica a regra todo dia, sem discutir. Policy as code é a catraca.

| Sem policy as code | Com policy as code |
|---|---|
| Regra em documento PDF | Regra em repositório, **versionada e revisada** |
| Auditoria descobre o problema meses depois | Pipeline rejeita **na hora** |
| Depende de revisor lembrar | Aplicação **consistente** |
| Exceção informal ("ok, só dessa vez") | Exceção **registrada com prazo** |

## 2. Onde aplicar

```mermaid
flowchart LR
    DEV[Desenvolvedor] -->|PR| CI[CI: Conftest<br/>valida YAML e Terraform]
    CI --> IAC[Terraform plan<br/>validado]
    IAC --> K8S[Cluster Kubernetes<br/>Gatekeeper / Kyverno]
    K8S --> APP[Aplicação]
    APP -->|autorização| API[API consulta OPA<br/>"pode ou não pode?"]
```

| Camada | Exemplo de regra | Ferramenta |
|---|---|---|
| **Código/PR** | Arquivo `Dockerfile` sem usuário não-root é rejeitado | Conftest |
| **IaC** | Bucket público bloqueado antes do `apply` | Conftest + `terraform plan` em JSON |
| **Kubernetes** | Pod sem `limits` não é admitido | Gatekeeper / Kyverno |
| **Cloud** | Região fora da lista aprovada | Políticas do provedor + OPA |
| **Aplicação/API** | Vendedor só lê pedidos da própria carteira | OPA como serviço de autorização |

## 3. Rego em 10 minutos

Regras Rego têm a forma: *"produza uma mensagem de erro **se** todas as condições forem verdadeiras"*. O exemplo usa a sintaxe moderna (`import rego.v1`); confirme na documentação vigente do OPA.

| Conceito | Significado |
|---|---|
| `package` | Nome do "módulo" de regras |
| `deny contains msg if { ... }` | Conjunto de violações; cada `msg` é um erro |
| `some x in lista` | Percorre uma lista |
| `input` | O objeto avaliado |
| `default allow := false` | Se nenhuma regra permitir, é **negado** (padrão seguro) |

### Exemplo 1: bloquear bucket público (Terraform plan em JSON)

```rego
package terraform.s3

import rego.v1

# Gera uma violação para cada ACL pública encontrada no plano
deny contains msg if {
	some rc in input.resource_changes
	rc.type == "aws_s3_bucket_acl"
	rc.change.after.acl in {"public-read", "public-read-write"}
	msg := sprintf("%s: bucket não pode ser público", [rc.address])
}
```

### Exemplo 2: exigir tags de custo e responsável

```rego
package terraform.tags

import rego.v1

tags_obrigatorias := {"centro_custo", "sistema", "ambiente"}

deny contains msg if {
	some rc in input.resource_changes
	rc.change.after.tags                    # só avalia recursos que aceitam tags
	existentes := {k | some k, _ in rc.change.after.tags}
	faltando := tags_obrigatorias - existentes
	count(faltando) > 0
	msg := sprintf("%s sem as tags: %v", [rc.address, faltando])
}
```

### Exemplo 3: Kubernetes (limites e imagem fixa)

```rego
package k8s.workload

import rego.v1

# Todo contêiner precisa declarar limites de recursos
deny contains msg if {
	input.kind == "Deployment"
	some c in input.spec.template.spec.containers
	not c.resources.limits
	msg := sprintf("contêiner %s sem resources.limits", [c.name])
}

# Proíbe a tag :latest (versão imprevisível)
deny contains msg if {
	input.kind == "Deployment"
	some c in input.spec.template.spec.containers
	endswith(c.image, ":latest")
	msg := sprintf("contêiner %s usa :latest; fixe a versão ou o digest", [c.name])
}
```

### Exemplo 4: autorização de API por papel

```rego
package api.authz

import rego.v1

default allow := false      # padrão: negar

# Vendedor lê pedidos
allow if {
	input.method == "GET"
	startswith(input.path, "/pedidos")
	"vendedor" in input.user.papeis
}

# Administrador pode tudo
allow if "admin" in input.user.papeis
```

## 4. Testar políticas (política também tem bug)

```rego
package api.authz_test

import data.api.authz
import rego.v1

test_vendedor_le_pedidos if {
	authz.allow with input as {"method": "GET", "path": "/pedidos/10", "user": {"papeis": ["vendedor"]}}
}

test_vendedor_nao_apaga_pedidos if {
	not authz.allow with input as {"method": "DELETE", "path": "/pedidos/10", "user": {"papeis": ["vendedor"]}}
}
```

Rodar: `opa test ./politicas -v`. **Política sem teste é regra que ninguém confia.**

## 5. Conftest no CI

```yaml
# Trecho de pipeline (exemplo): valida manifestos e plano do Terraform antes do merge
- name: Validar Kubernetes
  run: conftest test k8s/ --policy politicas/k8s

- name: Validar Terraform
  run: |
    terraform plan -out tfplan
    terraform show -json tfplan > plano.json
    conftest test plano.json --policy politicas/terraform
```

Dica: comece com `--fail-on-warn` **desligado** (apenas avisos), e transforme em bloqueio quando o time se acostumar (ver seção 8).

## 6. Kubernetes: Gatekeeper × Kyverno

| | **OPA Gatekeeper** | **Kyverno** |
|---|---|---|
| Linguagem | Rego (a mesma do restante do OPA) | YAML nativo do Kubernetes |
| Curva de aprendizado | Maior (aprender Rego) | Menor para quem já escreve YAML |
| Reuso de políticas | Mesma linguagem em CI, API e cluster | Foco em Kubernetes |
| Recursos extras | Auditoria contínua, bibliotecas de políticas | **Muta** (corrige) e **gera** recursos, verifica imagens |
| Quando escolher | Já usa OPA/Rego em outros lugares | Time de plataforma que quer simplicidade só no Kubernetes |

Exemplo Kyverno (exigir `limits`; confirme a versão da API na documentação):

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: exigir-limites
spec:
  validationFailureAction: Audit      # Audit = só registra; Enforce = bloqueia
  rules:
    - name: limites-obrigatorios
      match:
        any:
          - resources:
              kinds: [Pod]
      validate:
        message: "Defina resources.limits de CPU e memória."
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    memory: "?*"
                    cpu: "?*"
```

## 7. Distribuição de políticas

- **Repositório de políticas** próprio (revisado como código, com CI que roda `opa test`).
- **Bundles** do OPA: pacotes versionados que os agentes baixam periodicamente.
- Versione e dê **changelog**: quem usa precisa saber o que mudou.
- Políticas **reutilizáveis** por todos os times (um repositório, vários consumidores).

## 8. Adoção gradual: audit antes de enforce

| Fase | Modo | Objetivo |
|---|---|---|
| 1 | **Audit** (só registra) | Descobrir quantas violações existem hoje, sem quebrar nada |
| 2 | **Warn** (avisa no PR) | Educar o time, ajustar políticas confusas |
| 3 | **Enforce em novos recursos** | Impedir novos problemas |
| 4 | **Enforce total** | Inclui legado, com plano de correção |

> Ativar tudo em **enforce** no primeiro dia é a receita para o time odiar a plataforma.

## 9. Exceções com prazo

Exceção é inevitável. O erro é ela ser **permanente e invisível**.

```yaml
# excecoes.yaml (versionado e revisado)
- politica: k8s.workload.limites
  recurso: deployment/legado-etiquetas
  motivo: "Sistema legado sem perfil de consumo conhecido"
  aprovado_por: arquiteto-responsavel
  expira_em: 31/03/2027     # data limite; CI falha após isso
  ticket: ARQ-142
```

## 10. Guardrails × gates

| | Guardrail | Gate |
|---|---|---|
| Natureza | Automático, no caminho do dev | Aprovação humana |
| Velocidade | Imediata | Fila |
| Bom para | Regras objetivas (tag, :latest, público) | Decisões de risco com julgamento |
| Risco | Regra mal escrita bloqueia indevidamente | Gargalo e burocracia |

Preferir **guardrails** para tudo que é objetivo; deixar **gates** só para o que exige julgamento (ver GES-06).

## 11. Custo e conformidade (visão geral)

| Tema | Exemplo de política |
|---|---|
| **FinOps** | Tag de centro de custo obrigatória; limite de tamanho de instância em dev |
| **Segurança** | Sem bucket/banco público; criptografia obrigatória; sem porta administrativa aberta |
| **LGPD** | Dados pessoais só em regiões e serviços aprovados; sem log de dado sensível (validar com jurídico/DPO) |
| **Operação** | Todo serviço tem *health checks* e *owner* no catálogo (OPS-18) |

## 12. Alternativas

| Ferramenta | Resumo |
|---|---|
| **Cedar** (AWS) | Linguagem de autorização mais simples e analisável, usada em serviços AWS |
| **Sentinel** (HashiCorp) | Políticas para produtos HashiCorp (Terraform Cloud/Enterprise) |
| **Políticas nativas do provedor** | AWS SCP/Config, Azure Policy, GCP Org Policy: ótimas para a nuvem em si |

## Erros comuns

- Começar em modo bloqueio e travar o time.
- Mensagem de erro vaga ("política violada"): **diga o que corrigir**.
- Políticas sem testes e sem dono.
- Excluir tudo com exceções permanentes.
- Regras demais, em vez de poucas regras de alto valor.
- Usar política para o que é decisão de julgamento humano.

## Exercícios

1. Escreva uma política Rego que proíba contêineres rodando como `root` (campo `securityContext.runAsNonRoot`).
2. Escreva dois testes (um que passa, um que falha) para a política de tags.
3. Defina o plano de adoção (audit → enforce) para a regra "toda imagem usa tag fixa" em 8 semanas.
4. Em um sistema de prescrição médica (medtech), escreva em texto 3 políticas de LGPD/segurança que poderiam virar código.
5. Escreva o arquivo de exceção para um serviço legado que não consegue declarar limites, com data de expiração.

## Para memorizar

- Regra escrita **e aplicada automaticamente**, versionada e testada.
- Rego: `deny contains msg if { condições }`; padrão seguro é `default allow := false`.
- Conftest no CI, Gatekeeper/Kyverno no cluster, OPA como autorização em APIs.
- Audit → warn → enforce; exceção sempre com **prazo e dono**.
- Guardrail para o objetivo, gate para o julgamento.

## Aplicação ao cenário industrial (hipótese)

- Para o monolito modular (SIS-28), três políticas de ótimo custo-benefício: **imagem com tag fixa**, **tag de centro de custo/sistema** e **sem bucket/pasta pública** de arquivos de engenharia (CAD é propriedade intelectual).
- Autorização por papel (vendedor, engenharia, PCP, expedição) pode ser expressa em Rego e testada, em vez de espalhada em `if` no código (liga a SIS-25).
- A regra "projeto só vai ao PCP se estiver **liberado pela engenharia**" é regra de negócio: fica no domínio (COD-02), não em OPA.
- Hipótese a validar: o time é pequeno, então comece com **Conftest no CI** em modo aviso; avalie Gatekeeper/Kyverno só se houver Kubernetes (OPS-06).

Próximo: OPS-18 · Platform Engineering e IDP (Backstage)
