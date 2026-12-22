# OPS-08 · Terraform avançado

> **Resumo:** Terraform descreve a infraestrutura em arquivos e cria/altera/remove recursos para que o mundo real fique igual ao arquivo. O básico é fácil; o difícil vem depois: **state**, **módulos**, **ambientes**, **pipeline com aprovação**, **drift** e **operações destrutivas**. Este estudo cobre o que separa um "script que funciona" de uma infraestrutura que um time consegue manter com segurança.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-03 (conceito de IaC) e OPS-02 (cloud). Ajuda ter lido OPS-07.

## Glossário

| Termo | Em português claro |
|---|---|
| **Provider** | Plugin que fala com a plataforma (AWS, Azure, GCP, Kubernetes...) |
| **Resource** | Algo que o Terraform **cria e gerencia** (um bucket, um banco) |
| **Data source** | Algo que ele só **lê** (uma VPC que já existe) |
| **State** | Arquivo que guarda o que o Terraform acredita ter criado |
| **Backend** | Onde o state fica guardado (remoto, com trava) |
| **Módulo** | Pacote reutilizável de recursos, como uma "função" de infraestrutura |
| **Plan** | Prévia do que vai mudar (criar, alterar, destruir) |
| **Drift** | Diferença entre o state/código e o que realmente existe (alguém mudou na mão) |
| **Import** | Trazer para o Terraform um recurso que já existia |
| **OpenTofu** | Fork de código aberto do Terraform, mantido pela Linux Foundation |

## 1. A mentalidade: declarativo + state

**Analogia da planta de obra:** você não diz ao pedreiro "assente tijolo a tijolo", você entrega a **planta**. O Terraform compara a planta (código) com a obra (state e realidade) e executa só a diferença.

```
código (.tf)  ──┐
                ├──▶ plan (diferença) ──▶ apply ──▶ infraestrutura real
state (.tfstate)┘                                   (e atualiza o state)
```

## 2. Blocos essenciais

```hcl
# versions.tf: fixe versões para a execução ser repetível.
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }   # verifique a versão atual
  }
}

# variables.tf: entradas; sem valores sensíveis fixos no código.
variable "ambiente" {
  type        = string
  description = "dev, hml ou prd"
  validation {
    condition     = contains(["dev", "hml", "prd"], var.ambiente)
    error_message = "ambiente deve ser dev, hml ou prd."
  }
}

variable "senha_banco" {
  type      = string
  sensitive = true        # não imprime no log; mas AINDA vai para o state (seção 3)
}

# locals.tf: valores derivados.
locals {
  prefixo = "fabrica-${var.ambiente}"
  tags    = { projeto = "sistemas-internos", ambiente = var.ambiente, gerido_por = "terraform" }
}

# outputs.tf: o que outros módulos/pessoas precisam saber.
output "endpoint_banco" { value = aws_db_instance.principal.endpoint }
```

## 3. State: o ponto mais delicado

| Pergunta | Resposta |
|---|---|
| Onde guardar? | **Backend remoto** (ex.: bucket com versionamento + tabela/mecanismo de **lock**), nunca no Git |
| Por que lock? | Evita dois `apply` simultâneos corrompendo o state |
| Por que criptografar? | O state **contém valores sensíveis** (senhas de banco, chaves) em texto |
| Quem acessa? | Poucos; o state é tão sensível quanto uma senha de produção |
| Um state ou vários? | **Vários, pequenos** (por ambiente e por domínio): menos risco e planos mais rápidos |

```hcl
# backend.tf: state remoto, criptografado e com trava (exemplo AWS; confira a doc atual).
terraform {
  backend "s3" {
    bucket       = "meu-estado-terraform"      # bucket criado separadamente, versionado
    key          = "fabrica/prd/rede.tfstate"  # um state por ambiente e por componente
    region       = "sa-east-1"
    encrypt      = true
    use_lockfile = true                        # trava (ou tabela DynamoDB, conforme a versão)
  }
}
```

Boas práticas: bucket do state com **versionamento** (para recuperar versões antigas), acesso restrito, e **segredos fora do state quando possível** (ex.: banco gerenciado com senha em cofre/gerenciador de segredos, ver SIS-25).

## 4. Exemplos HCL comentados

```hcl
# rede.tf: rede mínima. Em produção use módulo mantido pela comunidade ou da empresa.
resource "aws_vpc" "principal" {
  cidr_block           = "10.20.0.0/16"
  enable_dns_hostnames = true
  tags                 = merge(local.tags, { Name = "${local.prefixo}-vpc" })
}

# banco.tf: banco gerenciado; protegido contra remoção acidental.
resource "aws_db_instance" "principal" {
  identifier                  = "${local.prefixo}-pg"
  engine                      = "postgres"
  instance_class              = var.classe_banco
  allocated_storage           = 50
  storage_encrypted           = true                 # criptografia em repouso
  backup_retention_period     = 7                    # dias de backup (ver OPS-14)
  multi_az                    = var.ambiente == "prd" # HA só em produção
  manage_master_user_password = true                 # senha gerida pelo provedor/cofre
  username                    = "app_admin"

  lifecycle { prevent_destroy = true }               # `destroy` falha: proteção
}

# armazenamento.tf: bucket para arquivos CAD com ciclo de vida (ver SIS-08).
resource "aws_s3_bucket" "cad" { bucket = "${local.prefixo}-arquivos-cad" }

resource "aws_s3_bucket_lifecycle_configuration" "cad" {
  bucket = aws_s3_bucket.cad.id
  rule {
    id     = "arquivar-versoes-antigas"
    status = "Enabled"
    noncurrent_version_transition {
      noncurrent_days = 90
      storage_class   = "GLACIER"
    }
    noncurrent_version_expiration {
      noncurrent_days = 1825   # ~5 anos: defina o prazo com o negócio
    }
  }
}
```

## 5. count, for_each e dynamic

| Recurso | Use para | Cuidado |
|---|---|---|
| `count` | Quantidade simples (0 ou 1, ligar/desligar) | Remover um item do meio **recria os seguintes** (índices mudam) |
| `for_each` | Coleção com chaves estáveis (mapa/conjunto) | Preferível: remover um item afeta só ele |
| `dynamic` | Blocos repetidos dentro de um recurso (regras de firewall) | Não abuse: legibilidade cai |

```hcl
variable "filas" { default = { pedidos = 300, expedicao = 120 } }   # nome => timeout

resource "aws_sqs_queue" "fila" {
  for_each                   = var.filas
  name                       = "${local.prefixo}-${each.key}"
  visibility_timeout_seconds = each.value
}
```

## 6. lifecycle: proteger e controlar

| Regra | Efeito | Quando |
|---|---|---|
| `prevent_destroy = true` | Bloqueia destruição | Bancos, buckets com dados |
| `create_before_destroy = true` | Cria o novo antes de apagar o antigo | Recursos que não podem ficar sem substituto |
| `ignore_changes = [...]` | Ignora mudanças externas em certos campos | Campos geridos por outra ferramenta (ex.: autoscaling altera a contagem) |

## 7. Módulos

**Analogia da peça de Lego:** um módulo é uma peça pronta com encaixes (variáveis) e saídas (outputs).

| Pergunta | Orientação |
|---|---|
| Quando criar? | Quando o **mesmo padrão se repete** (3 ambientes, 3 serviços). Antes disso é abstração prematura |
| O que expor? | Poucas variáveis com defaults seguros (criptografia ligada, tags obrigatórias) |
| Versionar? | **Sim**: referencie por versão (`source = "git::...?ref=v1.2.0"`), nunca por `main` |
| Composição | Módulos pequenos e focados; um módulo "faz-tudo" vira armadilha |

```
infra/
├── modules/
│   ├── rede/            # VPC, sub-redes
│   ├── banco/           # banco gerenciado + backup + alarmes
│   └── servico/         # serviço de aplicação padrão
├── envs/
│   ├── dev/  (main.tf, terraform.tfvars, backend.tf)
│   ├── hml/
│   └── prd/
└── README.md
```

## 8. Ambientes: workspaces × diretórios × Terragrunt

| Abordagem | Como funciona | Pontos fortes | Pontos fracos |
|---|---|---|---|
| **Workspaces** | Mesmo código, vários states | Pouco código duplicado | Fácil aplicar no ambiente errado; ambientes tendem a divergir de forma oculta |
| **Diretórios por ambiente** | Pasta por ambiente chamando os mesmos módulos | Explícito e seguro; permissões por pasta | Alguma repetição |
| **Terragrunt** | Camada que reduz repetição (backend, variáveis) | DRY em muitos ambientes | Ferramenta a mais para o time aprender |

Para um time pequeno, **diretórios por ambiente + módulos versionados** é a opção mais previsível.

## 9. Import, moved e recuperação

```hcl
# Trazer para o Terraform um bucket que já existia (Terraform >= 1.5).
import {
  to = aws_s3_bucket.cad
  id = "fabrica-prd-arquivos-cad"
}

# Renomear no código SEM destruir e recriar o recurso.
moved {
  from = aws_s3_bucket.arquivos
  to   = aws_s3_bucket.cad
}
```

| Problema | Recuperação |
|---|---|
| State corrompido/perdido | Restaurar versão anterior do bucket do state; em último caso, `import` recurso a recurso |
| Recurso apagado "na mão" | `plan` mostra recriação; confirme se é o desejado |
| State travado (lock) | Confirme que ninguém está aplicando; só então `force-unlock` |

## 10. Pipeline com plano, aprovação e OIDC

Princípios: **plan automático no PR**, **apply só depois de aprovação**, **sem chaves estáticas** (a pipeline assume uma *role* temporária por OIDC).

```yaml
# .github/workflows/terraform.yml (exemplo comentado)
name: terraform
on:
  pull_request: { paths: ["infra/**"] }
  push: { branches: [main], paths: ["infra/**"] }

permissions:
  id-token: write          # necessário para OIDC (credencial temporária)
  contents: read
  pull-requests: write     # para comentar o plan no PR

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.ROLE_PLAN }}   # role somente-leitura para o plan
          aws-region: sa-east-1
      - run: terraform -chdir=infra/envs/hml init -input=false
      - run: terraform -chdir=infra/envs/hml validate
      - run: terraform -chdir=infra/envs/hml plan -input=false -out=plano.tfplan
      # Publique o plano no PR para revisão humana (resumo de criar/alterar/destruir).

  apply:
    needs: plan
    if: github.ref == 'refs/heads/main'
    environment: producao           # ambiente protegido: exige APROVAÇÃO manual
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.ROLE_APPLY }}  # role com o mínimo de permissões
          aws-region: sa-east-1
      - run: terraform -chdir=infra/envs/prd init -input=false
      - run: terraform -chdir=infra/envs/prd apply -input=false
```

Princípio do mínimo privilégio: a role do `plan` **não** deve poder alterar nada; a do `apply` só os serviços que o código gerencia.

## 11. Operações destrutivas: sinalize e revise

> **Atenção:** `destroy`, `replace` e mudanças que mostram `-/+` (destruir e recriar) podem **apagar dados**. Sempre leia o plano.

| Sinal no plano | Significado | Ação |
|---|---|---|
| `+` | Criar | Revisar custo |
| `~` | Alterar no lugar | Revisar impacto |
| `-/+` | **Destruir e recriar** | **Parar.** Há risco de perda de dados/indisponibilidade; faça backup e planeje |
| `-` | Destruir | Confirmar a intenção com outra pessoa |

Checklist antes do `apply` em produção: plano lido por **duas pessoas**, backup recente (OPS-14), janela de mudança, plano de reversão, `prevent_destroy` nos recursos de dados.

## 12. Drift, testes e políticas

| Tema | Prática |
|---|---|
| **Drift** | `terraform plan` agendado (ex.: diário) em modo somente-leitura; alerta se houver diferença; proibir mudança manual |
| **Validação** | `terraform fmt -check`, `terraform validate`, `tflint` (erros de provedor) |
| **Segurança** | `checkov` ou `trivy config` varrem o código (bucket público, banco sem criptografia) |
| **Testes** | `terraform test` (testes nativos) ou testes de módulo em conta de sandbox |
| **Políticas** | Regras como código (OPA/Conftest) que reprovam planos fora do padrão: ver OPS-17 |
| **Custos** | Estimar custo do plano antes do apply (ferramentas de estimativa) |

## 13. OpenTofu

Em 2023, após mudança de licença do Terraform pela HashiCorp, a comunidade criou o **OpenTofu**, fork de código aberto, compatível na grande maioria dos casos. A situação de licenças e compatibilidade **muda com o tempo**: verifique as páginas oficiais antes de decidir, e registre a escolha em ADR (SIS-03).

## Erros comuns

- State no repositório Git, ou sem lock.
- Segredos em `terraform.tfvars` versionado.
- Chaves de acesso estáticas na pipeline (use OIDC).
- Um único state gigante para tudo.
- `apply` sem ler o plano; ignorar `-/+`.
- Módulos referenciando `main` (mudança invisível).
- Mudanças manuais no console (drift).

## Exercícios

1. Escreva a estrutura de pastas e o `backend` para três ambientes (dev, hml, prd) com states separados.
2. Transforme uma lista de três filas em `for_each` e explique o que acontece ao remover a do meio, comparando com `count`.
3. Qual `lifecycle` você aplicaria no banco do PCP e no bucket de arquivos CAD? Por quê?
4. Interprete: o plano mostra `-/+ aws_db_instance.principal`. O que você faz antes de aprovar?
5. Desenhe a pipeline (plan no PR, apply protegido) e liste as permissões mínimas de cada role.

## Para memorizar

- Código descreve o desejado; **state** é a memória; **plan** é o que vai mudar.
- State remoto, criptografado, com lock, versionado; **tem segredos**.
- Módulos versionados + diretórios por ambiente = previsível.
- Pipeline: plan no PR, apply com aprovação, **OIDC** sem chaves estáticas.
- `-/+` e `destroy` exigem parar e revisar.

## Aplicação ao cenário industrial (hipótese)

- Um módulo `servico` padrão (rede, logs, métricas, backup) reaproveitado por comercial, engenharia, PCP e expedição reduz divergência entre os sistemas (SIS-28).
- O bucket de **arquivos CAD** (SIS-08) ganha ciclo de vida por IaC: versões antigas migram para armazenamento frio depois de prazo definido com a engenharia.
- Bancos do PCP e do comercial com `prevent_destroy` e backup configurado (OPS-14).
- Se parte da fábrica rodar **local**, o Terraform também gerencia o lado em nuvem (VPN, filas, sincronização), e o restante usa automação própria. Valide a hospedagem em OPS-01/OPS-02.

Próximo: OPS-09 · Deploy seguro e DevSecOps
