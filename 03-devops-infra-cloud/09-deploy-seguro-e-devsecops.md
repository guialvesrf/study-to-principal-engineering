# OPS-09 · Deploy seguro e DevSecOps

> **Resumo:** entregar rápido e entregar com segurança **não são opostos**: a segurança entra **dentro da pipeline**, como etapa automática, e o deploy usa estratégias que limitam o estrago quando algo dá errado (blue-green, canary, feature flags). A régua de desempenho são as quatro métricas **DORA**. Este estudo aprofunda o que OPS-03 apresentou.

**Tempo estimado:** 2h30 · **Pré-requisito:** OPS-03 (pipeline básico) e OPS-04 (containers). Ajuda ter lido OPS-10.

## Glossário

| Termo | Em português claro |
|---|---|
| **DORA** | Quatro métricas de entrega: frequência de deploy, lead time, taxa de falha, tempo de recuperação |
| **Canary** | Liberar a nova versão para uma **pequena parte** do tráfego e observar |
| **Blue-green** | Dois ambientes completos; troca-se o tráfego de um para o outro |
| **Feature flag** | Interruptor que liga/desliga funcionalidade sem novo deploy |
| **SAST** | Análise do **código-fonte** em busca de falhas (CodeQL, Semgrep) |
| **SCA** | Análise das **dependências** (bibliotecas com vulnerabilidade conhecida) |
| **DAST** | Teste da aplicação **rodando**, atacando-a como um invasor (OWASP ZAP) |
| **SBOM** | Lista de ingredientes do software (ver OPS-16) |
| **Gate** | Ponto da pipeline que **barra** se um critério falhar |
| **Expand/contract** | Técnica de migração de banco em duas fases, sem quebrar versões antigas |

## 1. Métricas DORA: a régua da entrega

| Métrica | O que mede | Como medir na prática |
|---|---|---|
| **Frequência de deploy** | Quantas vezes por período se entrega em produção | Contar deploys bem-sucedidos (evento da pipeline) |
| **Lead time de mudanças** | Do commit até estar em produção | Data do commit → data do deploy |
| **Taxa de falha de mudanças** | % de deploys que causam incidente/rollback | Deploys com rollback ou correção urgente ÷ total |
| **Tempo de recuperação** (MTTR / *failed deployment recovery time*) | Quanto leva para restaurar após falha | Abertura → resolução do incidente |

Faixas de desempenho (elite, alta, média, baixa) são publicadas anualmente no relatório **State of DevOps / DORA**: **verifique o relatório atual**, pois os nomes das métricas e os limites mudam entre edições.

| Armadilha | Por que é ruim |
|---|---|
| Transformar métrica em **meta individual** | As pessoas manipulam a métrica (deploys vazios) |
| Comparar times diferentes entre si | Contextos diferentes; compare cada time com o seu passado |
| Só frequência, sem taxa de falha | Velocidade sem qualidade |
| Medir sem agir | Dashboard bonito, nada muda |

> DORA mede **sistema de entrega**, não pessoas. Use para achar gargalos (revisão lenta? teste instável? aprovação manual?).

## 2. A pipeline moderna, de ponta a ponta

```mermaid
flowchart LR
    C[Commit / PR] --> B[Build]
    B --> T[Testes<br/>unit + integração]
    T --> S[Segurança<br/>SAST, SCA, secrets, IaC]
    S --> A[Artefato<br/>imagem + SBOM + assinatura]
    A --> I[Scan da imagem<br/>Trivy]
    I --> H[Deploy hml]
    H --> V[Testes de aceite<br/>+ DAST]
    V --> P{Aprovação<br/>ambiente protegido}
    P --> D[Deploy prd<br/>canary / blue-green]
    D --> M[Verificação<br/>métricas e SLO]
    M -->|falhou| R[Rollback automático]
```

Princípios: **mesmo artefato** em todos os ambientes (muda só a configuração); **falhar cedo** (o que é barato vem antes); **tudo versionado**; **verificação pós-deploy** automática.

## 3. Trunk-based e feature flags

Trunk-based (OPS-03) funciona com **branches curtas** porque código incompleto pode ir para produção **desligado** atrás de uma flag. Separa **deploy** (colocar código no ar) de **release** (liberar para o usuário).

| Tipo de flag | Uso | Vida útil |
|---|---|---|
| **Release** | Esconder funcionalidade em construção | Curta (remover após liberar) |
| **Ops** | Desligar algo pesado em emergência (kill switch) | Longa, controlada |
| **Experimento** | Teste A/B | Curta |
| **Permissão** | Liberar por perfil/cliente | Longa |

```ts
// flags.ts: flag simples por variável de ambiente + lista de usuários piloto.
// Em produção considere um serviço de flags (ex.: Unleash, OpenFeature + provedor).
const piloto = new Set((process.env.FLAG_NOVO_ROTEIRO_PILOTO ?? "").split(","));

export function novoRoteiroAtivo(usuarioId: string): boolean {
  if (process.env.FLAG_NOVO_ROTEIRO === "off") return false;   // kill switch
  if (process.env.FLAG_NOVO_ROTEIRO === "on") return true;     // liberado para todos
  return piloto.has(usuarioId);                                 // só o grupo piloto
}
```

**Higiene de flags:** nomeie dono e data de remoção; flag "esquecida" vira **dívida técnica** (GES-03) e caminho de código morto.

## 4. Estratégias de deploy

| Estratégia | Como funciona | Rollback | Custo | Quando |
|---|---|---|---|---|
| **Recreate** | Para tudo e sobe a nova versão | Redeploy | Baixo | Fora de horário, sistemas sem exigência de disponibilidade |
| **Rolling** | Troca pods/instâncias aos poucos | Reverter versão | Baixo | Padrão para a maioria |
| **Blue-green** | Dois ambientes; muda o roteamento | **Instantâneo** (volta o tráfego) | Alto (ambiente dobrado) | Mudanças de risco; exigência de rollback rápido |
| **Canary** | 1% → 5% → 25% → 100% do tráfego | Parar a progressão | Médio | Detectar problema com poucos usuários expostos |
| **Shadow / dark launch** | Nova versão recebe **cópia** do tráfego sem responder ao usuário | N/A | Médio | Validar comportamento/performance antes de expor |

### Blue-green: o cuidado com o banco

Duas versões de aplicação convivem apontando para **o mesmo banco** durante a troca. Se a migração quebra a versão antiga, o rollback instantâneo deixa de ser possível. A solução é **expand/contract** (seção 6).

### Canary com promoção automática (conceito)

```yaml
# Conceito com Argo Rollouts (Flagger é equivalente). Verifique a sintaxe na doc oficial.
strategy:
  canary:
    steps:
      - setWeight: 5          # 5% do tráfego
      - pause: { duration: 10m }
      - analysis:             # consulta métricas; falhou => rollback automático
          templates: [{ templateName: taxa-erro-e-latencia }]
      - setWeight: 25
      - pause: { duration: 10m }
      - setWeight: 100
```

```text
Critérios de promoção (analysis), por exemplo:
- taxa de erro 5xx < 1% E
- latência p95 < 500 ms E
- nenhum alerta de burn rate ativo (OPS-13)
```

O canary só é bom se **a observabilidade for boa** (OPS-10 a OPS-13): sem métricas, canary é só atraso.

## 5. Rollback × roll-forward

| | Rollback | Roll-forward |
|---|---|---|
| O que é | Voltar à versão anterior | Corrigir e liberar uma nova versão rapidamente |
| Vantagem | Rápido e previsível | Funciona quando o rollback é impossível (banco já migrado) |
| Exige | Artefatos anteriores e banco compatível | Pipeline rápida e testada |

Regra: **projete para que o rollback seja possível**; mantenha roll-forward como plano B.

## 6. Migrações de banco seguras (expand/contract)

Nunca renomeie/apague uma coluna em um único deploy. Faça em fases:

| Fase | Mudança | Compatível com versão antiga? |
|---|---|---|
| 1. **Expand** | Adicionar a coluna nova (nullable) | Sim |
| 2. **Migrar** | App grava nos dois lugares; copiar dados antigos em lotes | Sim |
| 3. **Trocar leitura** | App passa a ler da nova | Sim |
| 4. **Contract** | Remover a coluna antiga (em release posterior) | Só depois de nenhuma versão usar |

```sql
-- Fase 1 (expand): adicionar sem quebrar quem usa a versão antiga.
ALTER TABLE ordem_producao ADD COLUMN centro_trabalho_id BIGINT NULL;

-- Fase 2: cópia em lotes (evita travar a tabela). Use parâmetros, não concatenação.
UPDATE ordem_producao SET centro_trabalho_id = $1 WHERE id BETWEEN $2 AND $3 AND centro_trabalho_id IS NULL;
```

> **Operação destrutiva:** `DROP COLUMN`/`DROP TABLE` só na fase de *contract*, com backup (OPS-14) e depois de confirmar que nenhuma versão ativa usa o campo.

## 7. DevSecOps: segurança dentro da pipeline

| Controle | Pergunta que responde | Ferramentas (exemplos) | Quando roda |
|---|---|---|---|
| **SAST** | Meu código tem falhas (injeção, XSS)? | CodeQL, Semgrep | A cada PR |
| **SCA** | Minhas dependências têm CVE conhecida? | Dependabot, Renovate, `npm audit`, Trivy | A cada PR e diariamente |
| **Secrets scanning** | Vazei senha/token no repositório? | gitleaks, GitHub secret scanning | A cada commit/PR |
| **Container scan** | A imagem tem pacotes vulneráveis? | Trivy, Grype | Após o build |
| **IaC scan** | Meu Terraform cria algo inseguro? | checkov, `trivy config` | A cada PR de infra (OPS-08) |
| **DAST** | A app rodando é explorável? | OWASP ZAP | Em homologação |
| **SBOM** | O que há dentro do artefato? | Syft, `trivy sbom` | No build (OPS-16) |
| **Assinatura** | O artefato é o que eu construí? | cosign/Sigstore | No build (OPS-16) |

### Gates sem travar o time

| Prática | Efeito |
|---|---|
| Bloquear apenas **severidade crítica/alta com correção disponível** | Foco no que importa |
| Demais achados viram **tarefas** com prazo | Sem ruído, sem esquecer |
| **Exceção com dono e prazo de validade** (ex.: 30 dias) | Aceita risco de forma consciente |
| Falsos positivos marcados com justificativa | Reduz fadiga |
| Atualização automática de dependências (PRs pequenos) | Dívida não acumula |

## 8. Exemplo: workflow com CodeQL e Trivy

```yaml
# .github/workflows/seguranca-e-entrega.yml (exemplo comentado)
name: seguranca-e-entrega
on:
  pull_request:
  push: { branches: [main] }

permissions:                 # PRINCÍPIO DO MÍNIMO: tudo somente leitura por padrão
  contents: read

jobs:
  codeql:                    # SAST
    runs-on: ubuntu-latest
    permissions: { contents: read, security-events: write }   # só o necessário aqui
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with: { languages: javascript-typescript }
      - uses: github/codeql-action/analyze@v3

  build-e-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Varredura de segredos
        uses: gitleaks/gitleaks-action@v2     # falha se achar credencial no histórico

      - name: Build da imagem
        run: docker build -t app:${{ github.sha }} .

      - name: Scan da imagem (Trivy)
        uses: aquasecurity/trivy-action@master  # fixe por versão/commit em produção
        with:
          image-ref: app:${{ github.sha }}
          severity: CRITICAL,HIGH               # barra só o que é grave
          ignore-unfixed: true                  # ignora o que ainda não tem correção
          exit-code: "1"                        # falha a pipeline

  deploy-prd:
    needs: [codeql, build-e-scan]
    if: github.ref == 'refs/heads/main'
    environment: producao                       # ambiente protegido: aprovação manual
    runs-on: ubuntu-latest
    permissions: { id-token: write, contents: read }   # OIDC para credencial temporária
    steps:
      - run: echo "deploy canary aqui (credenciais via OIDC, nunca fixas)"
```

Notas: fixe ações de terceiros por **versão ou hash** (supply chain, OPS-16); use **environments** com revisores obrigatórios; segredos só em **secrets** do repositório/ambiente ou em cofre (SIS-25); verifique a sintaxe e as versões atuais nas documentações oficiais.

## 9. Checklist de pipeline seguro

- [ ] Permissões do token da pipeline mínimas por job.
- [ ] Sem segredos no código; scanner de segredos ativo.
- [ ] Dependências e imagens varridas; atualização automática ligada.
- [ ] Mesmo artefato do ambiente de homologação ao de produção.
- [ ] Aprovação humana em produção (ambiente protegido) para mudanças críticas.
- [ ] Estratégia de deploy com rollback testado.
- [ ] Verificação pós-deploy com métricas e SLO (OPS-13).
- [ ] Migrações de banco no padrão expand/contract.
- [ ] Métricas DORA coletadas para melhorar, não para punir.

## Erros comuns

- Ferramenta de segurança ligada em modo "bloqueia tudo": o time a desliga.
- Segurança só no final (DAST na véspera da entrega).
- Blue-green sem pensar no banco compartilhado.
- Canary sem métricas de decisão.
- Flags que nunca são removidas.
- Meta de DORA virando bônus individual.

## Exercícios

1. Para o seu sistema, defina como medir as 4 métricas DORA e onde cada dado vive (Git, pipeline, incidentes).
2. Escreva o plano expand/contract para renomear `status` para `situacao` em uma tabela de pedidos.
3. Defina critérios de promoção e de rollback automático de um canary para a API de pedidos.
4. Classifique 5 achados fictícios de scan (críticos, altos, médios) e decida quais bloqueiam a entrega e quais viram tarefa.
5. Liste as permissões mínimas de cada job do workflow da seção 8.

## Para memorizar

- DORA mede o **sistema de entrega**, não pessoas.
- Deploy ≠ release: **flags** separam os dois.
- Blue-green dá rollback instantâneo **se** o banco for compatível; canary limita o estrago **se** houver métricas.
- Segurança é etapa da pipeline: SAST, SCA, secrets, container, IaC, DAST.
- Gate bloqueia o grave; o resto vira tarefa com prazo.

## Aplicação ao cenário industrial (hipótese)

- Uma falha de deploy no **PCP** ou na **expedição** durante o turno custa produção parada (SIS-02): prefira **canary ou blue-green** fora do horário de pico e janela combinada com a fábrica.
- O **validador comercial ↔ engenharia** pode usar flags para liberar novas regras de validação por tipo de produto ou por usuário piloto.
- Migrações de banco compartilhadas entre módulos (SIS-28) devem seguir **expand/contract** para não travar a produção.
- O app de vendedores (mobile) tem versões antigas em campo: a API precisa manter **compatibilidade** por um período (SIS-17). Valide prazos e janelas com o negócio.

Próximo: OPS-10 · Observabilidade e confiabilidade
