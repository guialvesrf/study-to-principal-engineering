# OPS-03 · CI/CD, ambientes e Infraestrutura como Código

> **Resumo:** entregar software com segurança é uma **linha de montagem automatizada**: o código sai do commit, passa por testes e verificações, e chega à produção de forma repetível e reversível. Infraestrutura como Código (IaC) aplica a mesma ideia ao servidor. O objetivo é **deploy chato**: frequente, pequeno e sem medo.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-01).

## Glossário

| Termo | Em português claro |
|---|---|
| **CI (Integração Contínua)** | A cada mudança, o código é compilado e testado automaticamente |
| **CD (Entrega/Implantação Contínua)** | O que passou nos testes é entregue a um ambiente automaticamente |
| **Pipeline** | A sequência de etapas automatizadas (build, teste, deploy) |
| **Artefato** | O produto do build (imagem Docker, pacote) |
| **Ambiente** | Cópia do sistema para um fim (dev, homologação, produção) |
| **IaC** | Descrever infraestrutura em arquivos versionados (Terraform, Pulumi) |
| **Rollback** | Voltar à versão anterior |
| **Feature flag** | Interruptor para ligar/desligar uma funcionalidade sem novo deploy |
| **Segredo** | Senha, token ou chave: nunca vai no código |
| **DORA** | Quatro métricas de desempenho de entrega de software |

## 1. Ambientes

**Analogia do ensaio teatral:** ninguém estreia sem ensaio geral. Dev é o ensaio de leitura; homologação é o ensaio geral com figurino; produção é a estreia com plateia.

| Ambiente | Para quê | Dados | Quem usa |
|---|---|---|---|
| **Local** | Desenvolver | Fictícios | Dev |
| **Dev/Integração** | Integrar o trabalho do time | Fictícios | Time |
| **Homologação (staging)** | Validar como será em produção | **Fictícios ou anonimizados** | Time + negócio |
| **Produção** | Operação real | Reais | Usuários |

Regras:
- **Homologação o mais parecida possível com produção** (mesma versão de banco, mesma configuração, tamanho menor).
- **Nunca copie dados reais de clientes** para ambientes de teste sem anonimizar (LGPD).
- **Mesma imagem/artefato** passa por todos os ambientes; só a **configuração** muda.

## 2. Fluxo de branches: Git Flow × trunk-based

| | Git Flow | Trunk-based |
|---|---|---|
| Branches | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | `main` + branches **curtas** (horas a 1-2 dias) |
| Integração | Em lotes | Contínua |
| Releases | Planejados | Frequentes |
| Risco de merge | Alto (branches longas) | Baixo |
| Exige | Menos disciplina de testes | Bons testes e feature flags |
| Bom para | Produtos com versões publicadas e suporte de versões antigas | Sistemas web internos e SaaS |

**Para sistemas internos**, trunk-based (com PRs curtos) costuma ser a escolha mais simples.

## 3. Pipeline CI/CD

```
Commit → Build → Testes → Análises (lint, segurança) → Artefato → Deploy homolog → Testes de aceite → Aprovação → Deploy produção
```

| Etapa | O que faz | Falhou? |
|---|---|---|
| **Build** | Compila e empacota | Bloqueia |
| **Testes unitários** | Regras de negócio | Bloqueia |
| **Testes de integração** | Banco, filas, APIs (com ambientes efêmeros) | Bloqueia |
| **Lint/formatação** | Padrão de código | Bloqueia ou avisa |
| **Análise de dependências** | Vulnerabilidades conhecidas | Bloqueia as críticas |
| **Varredura de segredos** | Senhas esquecidas no código | Bloqueia |
| **Deploy em homologação** | Automático | Bloqueia |
| **Deploy em produção** | Automático ou com aprovação manual | Reverte |

### Exemplo: GitHub Actions comentado

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:          # roda a cada pull request
  push:
    branches: [main]     # e a cada merge em main

jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4          # baixa o código
      - uses: actions/setup-node@v4        # instala Node
        with:
          node-version: 22
          cache: npm                       # acelera instalando dependências em cache
      - run: npm ci                        # instala versões travadas (reprodutível)
      - run: npm run lint                  # padrão de código
      - run: npm test                      # testes automatizados
      - run: npm audit --audit-level=high  # vulnerabilidades de dependências

  publicar:
    needs: testes                          # só roda se os testes passarem
    if: github.ref == 'refs/heads/main'    # só publica a partir da main
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build e push da imagem
        env:
          REGISTRO_USUARIO: ${{ secrets.REGISTRO_USUARIO }}   # segredos ficam no cofre do CI
          REGISTRO_SENHA: ${{ secrets.REGISTRO_SENHA }}
        run: |
          echo "$REGISTRO_SENHA" | docker login registro.exemplo.com -u "$REGISTRO_USUARIO" --password-stdin
          docker build -t registro.exemplo.com/pcp-api:${{ github.sha }} .
          docker push registro.exemplo.com/pcp-api:${{ github.sha }}
```

Pontos de atenção: use versão fixa das *actions*, restrinja permissões do token do CI e **nunca** imprima segredos em logs.

## 4. Estratégias de deploy

| Estratégia | Como funciona | Risco | Custo | Quando |
|---|---|---|---|---|
| **Recreate** | Para tudo e sobe a nova versão | Há indisponibilidade | Baixo | Sistema interno fora do horário |
| **Rolling** | Troca instâncias aos poucos | Versões convivem por um tempo | Baixo | Padrão para APIs stateless |
| **Blue/Green** | Sobe um ambiente novo inteiro e troca o tráfego | Troca instantânea e rollback rápido | Dobro de capacidade por um tempo | Sistemas críticos |
| **Canary** | Libera para 5% dos usuários e amplia | Risco limitado | Médio | Sistemas com muitos usuários e boa observabilidade |
| **Feature flag** | Código entregue **desligado**; ativado depois | Baixo | Baixo | Separar deploy de lançamento |

> **Deploy não é lançamento.** Deploy é colocar o código em produção; lançamento é liberar o recurso ao usuário. Feature flags separam os dois.

## 5. Rollback

- Tenha **sempre** a versão anterior disponível (imagem com tag fixa).
- **Rollback de código** é fácil. **Rollback de banco** não é (dados novos já foram gravados).
- Por isso, mudanças de banco precisam ser **compatíveis em duas versões** (próxima seção).
- Treine o rollback. Rollback nunca ensaiado costuma falhar.

## 6. Migrações de banco: expand/contract

Problema: durante o deploy, a versão antiga e a nova convivem e usam o **mesmo banco**.

Exemplo: renomear a coluna `cliente_nome` para `razao_social`.

| Passo | Ação | Compatível com versão antiga? |
|---|---|---|
| 1. **Expand** | Adiciona `razao_social` (nullable) | Sim |
| 2. | App nova **escreve nas duas** colunas e lê da nova (com fallback) | Sim |
| 3. | Migra dados antigos para a nova coluna | Sim |
| 4. | Todas as instâncias na versão nova | — |
| 5. **Contract** | Remove `cliente_nome` | Só após estabilizar |

Regras:
- **Nunca** apague/renomeie coluna no mesmo deploy que muda o código.
- Migrações pequenas e reversíveis, versionadas junto do código.
- Teste a migração com cópia anonimizada do banco de produção.
- **Operações destrutivas (DROP, DELETE em massa) exigem backup e teste prévio.**

## 7. Infraestrutura como Código (IaC)

**Analogia da receita:** em vez de "montar o servidor clicando no console" (que ninguém lembra depois), você escreve a **receita** e qualquer um repete.

Benefícios: repetibilidade, revisão por PR, histórico (Git), recriar ambiente em minutos, menos "só funciona no servidor do João".

| Ferramenta | Foco |
|---|---|
| **Terraform / OpenTofu** | Declarativa, multi-provedor, a mais comum |
| **Pulumi** | IaC em linguagens como TypeScript |
| **CloudFormation / Bicep** | Específicas de AWS / Azure |
| **Ansible** | Configuração de servidores |

### Exemplo curto (Terraform): bucket de armazenamento

```hcl
# main.tf: cria um bucket para arquivos de engenharia (exemplo ilustrativo).
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = var.regiao                     # região vem de variável, não fixa no código
}

variable "regiao" {
  type    = string
  default = "sa-east-1"
}

resource "aws_s3_bucket" "engenharia" {
  bucket = "exemplo-engenharia-arquivos"  # nome único globalmente (placeholder)

  tags = {                                # tags para FinOps (OPS-02)
    sistema     = "engenharia"
    ambiente    = "producao"
    responsavel = "time-plataforma"
  }
}

resource "aws_s3_bucket_versioning" "engenharia" {
  bucket = aws_s3_bucket.engenharia.id
  versioning_configuration {
    status = "Enabled"                    # guarda versões: protege contra exclusão acidental
  }
}
```

Fluxo: `terraform plan` (mostra o que vai mudar) → revisão em PR → `terraform apply`. **Sempre leia o plan**: ele mostra se algo será **destruído**.

O arquivo de estado (`state`) pode conter informação sensível: guarde em backend remoto com criptografia e controle de acesso.

## 8. Configuração e segredos

| Tipo | Onde guardar | Nunca |
|---|---|---|
| **Configuração** (URLs, limites) | Variáveis de ambiente, arquivos por ambiente | Hardcoded no código |
| **Segredos** (senhas, tokens, chaves) | **Cofre** (Vault, AWS Secrets Manager, Azure Key Vault, secrets do CI) | Repositório Git, chat, e-mail |

Princípios (12-factor): config no ambiente, **um build para todos os ambientes**, **rotação periódica** de segredos, **privilégio mínimo** (cada sistema só acessa o que precisa).

Se um segredo vazou no Git: **revogue e troque imediatamente**. Apagar do histórico não basta.

## 9. Versionamento semântico

Formato `MAJOR.MINOR.PATCH` (ex.: `2.4.1`):
- **PATCH**: correção sem mudar contrato (`2.4.1` → `2.4.2`).
- **MINOR**: funcionalidade nova compatível (`2.4.2` → `2.5.0`).
- **MAJOR**: quebra de compatibilidade (`2.5.0` → `3.0.0`).

Útil para **APIs consumidas por outros sistemas** (por exemplo, o contrato entre comercial e engenharia). Combine com changelog.

## 10. Monorepo × multirepo

| | Monorepo | Multirepo |
|---|---|---|
| Estrutura | Vários sistemas em um repositório | Um repositório por sistema |
| Vantagens | Mudanças atômicas entre sistemas, código compartilhado simples, padrões únicos | Autonomia, permissões por time, pipelines independentes |
| Desvantagens | Pipelines e ferramentas mais sofisticados | Versionar bibliotecas compartilhadas é trabalhoso, mudanças cruzadas em vários PRs |
| Bom para | Time pequeno com sistemas relacionados | Times independentes com contratos estáveis |

Para um time pequeno com 4 a 6 sistemas que conversam entre si, **monorepo** costuma simplificar. Decida e registre em ADR.

## 11. Métricas DORA (medir a saúde da entrega)

| Métrica | O que mede | Meta saudável (referência) |
|---|---|---|
| **Frequência de deploy** | Quantas vezes entrega em produção | Do semanal ao diário |
| **Lead time de mudança** | Do commit até produção | Horas a poucos dias |
| **Taxa de falha de mudança** | % de deploys que causam problema | Baixa (< 15%) |
| **Tempo de recuperação (MTTR)** | Quanto leva para restaurar | Menos de 1 dia |

Use para **melhorar o processo**, nunca para punir pessoas. As quatro andam juntas: entregar mais vezes e em lotes menores **reduz** o risco, em vez de aumentar.

## Erros comuns

| Erro | Efeito |
|---|---|
| Deploy manual copiando arquivos | Ninguém sabe o que está em produção |
| Segredo no repositório | Vazamento e rotação de emergência |
| Homologação diferente de produção | "Funcionou em homolog" e quebrou em produção |
| Migração que apaga coluna junto com o deploy | Rollback impossível |
| Pipeline lento (40 min) | Pessoas passam a contorná-lo |
| IaC aplicado sem ler o `plan` | Recurso apagado por engano |
| Dados reais em homologação | Risco LGPD |
| Medir DORA para ranquear pessoas | Números manipulados |

## Exercícios

1. Desenhe o pipeline de um sistema de PCP, indicando que etapas são bloqueantes e quais exigem aprovação manual.
2. Planeje o expand/contract para trocar o tipo da coluna `quantidade` de inteiro para decimal em uma tabela de ordens de produção.
3. Escolha a estratégia de deploy (recreate, rolling, blue/green, canary) para: (a) sistema comercial usado de 8h às 18h, (b) API de pagamentos de fintech, (c) sistema de prescrição de medtech. Justifique.
4. Liste 5 segredos de um sistema e onde cada um deveria ficar.
5. Calcule as 4 métricas DORA do seu time hoje (mesmo estimadas). Qual é a pior e o que a melhoraria?

## Para memorizar

- CI testa a cada mudança; CD entrega o que passou. **Mesmo artefato**, só a config muda.
- Deploy ≠ lançamento: use **feature flags**.
- Banco: **expand/contract**, nunca mudança destrutiva junto com o código.
- IaC: infraestrutura em Git, **leia o plan**.
- Segredos em **cofre**, nunca no repositório.
- DORA melhora processos, não ranqueia pessoas.

Próximo: OPS-04 · Containers com Docker e Compose
