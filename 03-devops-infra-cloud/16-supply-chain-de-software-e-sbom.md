# OPS-16 · Supply chain de software e SBOM

> **Resumo:** hoje, **80% a 90% do código** de um sistema vem de terceiros (bibliotecas, imagens, ferramentas de build). A "cadeia de suprimentos de software" é tudo o que entra no seu produto sem você ter escrito. Proteger essa cadeia significa saber **o que** você usa (SBOM), **de onde veio** (proveniência), **se foi adulterado** (assinatura e verificação) e **como reagir** quando um componente é descoberto vulnerável.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-03 e SIS-10).

## Glossário

| Termo | Em português claro |
|---|---|
| **Supply chain (cadeia de suprimentos)** | Tudo que entra no seu software: dependências, imagens base, ferramentas, pipeline |
| **SBOM** | *Software Bill of Materials*: a "lista de ingredientes" do software |
| **SPDX / CycloneDX** | Os dois formatos padrão de SBOM |
| **SCA** | *Software Composition Analysis*: ferramenta que cruza suas dependências com vulnerabilidades conhecidas |
| **CVE** | Identificador público de uma vulnerabilidade conhecida |
| **VEX** | Documento que diz "esta CVE existe no componente, mas **não nos afeta** (ou nos afeta)" |
| **Proveniência** | Prova de **onde, quando e como** um artefato foi construído |
| **Assinatura** | Selo criptográfico que prova quem gerou o artefato e que ele não mudou |
| **SLSA** | *Supply-chain Levels for Software Artifacts*: escada de maturidade da cadeia de build |
| **Lockfile** | Arquivo que fixa as versões exatas das dependências (`package-lock.json`) |
| **Build reprodutível** | O mesmo código gera **o mesmo binário**, byte a byte |

## 1. Por que isso virou assunto de arquiteto

**Analogia da cozinha industrial:** você pode ter a melhor receita (seu código), mas se o fornecedor de farinha entregar um lote contaminado, o prato inteiro é recolhido. Restaurante sério sabe **de quem comprou cada ingrediente, qual lote e para onde foi**. O SBOM é o registro de lotes.

Consequências práticas:
- Quando sai uma falha crítica numa biblioteca famosa, a pergunta é: **"em quais dos nossos sistemas isso está?"** Sem inventário, a resposta leva dias.
- Clientes grandes e reguladores passaram a **pedir SBOM** em contratos (visão geral; valide exigências com compliance e jurídico).

## 2. Como a cadeia é atacada (visão conceitual)

Sem detalhar exploração: o importante é **reconhecer o padrão** para desenhar defesa.

| Ataque | Em uma frase | Defesa principal |
|---|---|---|
| **Dependência maliciosa** | Pacote legítimo é comprometido (conta de mantenedor invadida) e publica versão nociva | Lockfile, atualização revisada, SCA, período de "quarentena" de versões novas |
| **Typosquatting** | Pacote com nome parecido (`reqeusts`) esperando um erro de digitação | Revisar dependências novas; allowlist; proxy interno |
| **Dependency confusion** | Pacote público com o **mesmo nome** de um pacote interno ganha prioridade na resolução | Escopo/namespace próprio; registry interno com regra "interno primeiro" |
| **Comprometimento de build** | Invasor altera o pipeline ou o servidor de build e injeta código | Build isolado e efêmero, proveniência, permissões mínimas |
| **Imagem base comprometida** | A imagem Docker base traz vulnerabilidade ou código indevido | Imagens oficiais/mínimas, fixar por *digest*, escanear (OPS-09) |
| **Segredo vazado em repositório** | Token commitado é usado para publicar algo | Secret scanning, rotação, tokens de curta duração (SIS-25) |

## 3. SBOM: a lista de ingredientes

Um SBOM lista, para cada componente: **nome, versão, fornecedor, licença, hash** e relações (quem depende de quem).

| | **SPDX** | **CycloneDX** |
|---|---|---|
| Origem | Linux Foundation; forte em **licenças** e conformidade | OWASP; foco em **segurança** |
| Formatos | JSON, tag-value, RDF | JSON, XML |
| Quando escolher | Exigência jurídica/de licenças | Uso em pipelines de segurança |
| Observação | Ferramentas modernas leem os dois | Ferramentas modernas leem os dois |

> Escolha **um** formato, padronize e armazene. A diferença importa menos que **gerar sempre e guardar**.

### Como gerar (conceito; verifique a documentação atual de cada ferramenta)

| Ferramenta | O que analisa |
|---|---|
| **Syft** | Imagens de contêiner e diretórios (muitas linguagens) |
| **cdxgen / ferramentas do ecossistema** | Projetos por linguagem (Node, Java, Python, .NET) |
| **Gerador do próprio gerenciador** | Ex.: recurso de SBOM do npm e do Maven (confirme versão) |

Dois momentos de geração:
1. **No build do código:** lista as dependências declaradas.
2. **Na imagem final:** lista também o **sistema operacional** e pacotes da imagem. É o mais fiel ao que roda em produção.

## 4. VEX: separar o "tem" do "afeta"

Um SCA costuma apontar dezenas de CVEs. Muitas **não nos afetam** (a função vulnerável nunca é chamada, ou a configuração não é a vulnerável). O **VEX** registra isso:

| Status VEX | Significado |
|---|---|
| `not_affected` | Está no componente, mas não explorável no nosso uso (com justificativa) |
| `affected` | Explorável, ação necessária |
| `fixed` | Corrigido na versão X |
| `under_investigation` | Em análise |

Sem VEX, o time gasta tempo em "falsos positivos" e acaba **ignorando alertas** (o pior resultado).

## 5. Assinatura e proveniência

**Analogia do lacre de segurança:** o produto sai da fábrica com lacre numerado e nota fiscal. Quem recebe confere o lacre e a origem.

| Peça | Função | Ferramentas (conceito) |
|---|---|---|
| **Assinatura de artefato** | Prova que *esta* imagem veio *do nosso pipeline* | **Sigstore / cosign** (assinatura "sem chave" por identidade do pipeline) |
| **Atestado de proveniência** | Registra: código-fonte, commit, builder, parâmetros | **in-toto**, atestados SLSA |
| **Verificação no deploy** | O cluster **só aceita** imagem assinada pelo nosso pipeline | Política de admissão (ver OPS-17) |

Fluxo ideal:

```mermaid
flowchart LR
    C[Commit] --> B[Build isolado<br/>no pipeline]
    B --> S[Gera SBOM]
    B --> I[Imagem]
    I --> A[Assina com cosign<br/>+ atestado de proveniência]
    S --> R[(Registro de artefatos<br/>imagem + SBOM + assinatura)]
    A --> R
    R --> V{Admissão no cluster<br/>assinatura válida?}
    V -->|sim| D[Deploy]
    V -->|não| X[Bloqueado]
```

## 6. SLSA: uma escada de maturidade

Níveis resumidos (confirme a especificação vigente em slsa.dev):

| Nível | Em português | Exemplo prático |
|---|---|---|
| **Build L1** | Build **documentado** e proveniência existe | Pipeline gera atestado básico |
| **Build L2** | Build em **serviço hospedado** e proveniência **assinada** | CI na nuvem assina o atestado |
| **Build L3** | Build **endurecido**: isolado, sem acesso entre execuções, proveniência não forjável | Runners efêmeros, permissões mínimas |

Para uma empresa pequena, **L1 → L2** já é um salto enorme em relação ao "build na máquina do dev".

## 7. Higiene diária de dependências

| Prática | Por quê |
|---|---|
| **Lockfile commitado** e `npm ci` (não `npm install`) no pipeline | Mesma versão em todos os ambientes |
| **Fixar imagens por digest** (`image@sha256:...`) | `:latest` muda sem aviso |
| **Renovate / Dependabot** | PRs automáticos de atualização, revisados e testados |
| **Registry/proxy interno** de pacotes | Cache, controle, bloqueio de pacotes proibidos |
| **Política de dependências** | Licenças permitidas, idade mínima da versão, mantenedor ativo, número de dependências transitivas |
| **Menos dependências** | O melhor pacote é o que você não instala (a "regra lazy" também é segurança) |
| **Secret scanning** | Impede token no repositório |

Exemplo de política (escrita em texto, depois automatizada com OPA em OPS-17):
- Licenças permitidas: MIT, Apache-2.0, BSD. **Revisão jurídica** para GPL/AGPL.
- Não aceitar pacote publicado há menos de 7 dias em produção sem revisão.
- Toda dependência nova exige justificativa no PR.

## 8. Pipeline com SBOM, varredura e assinatura (exemplo comentado)

```yaml
# .github/workflows/build.yml (exemplo; confira nomes e versões das ações na documentação oficial)
name: build-e-supply-chain
on: { push: { branches: [main] } }

permissions:
  contents: read
  id-token: write      # permite assinatura "sem chave" por identidade do pipeline (OIDC)
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # 1. Instala exatamente o que está no lockfile
      - run: npm ci

      # 2. Constrói a imagem (tag = commit; nunca :latest)
      - run: docker build -t registry.exemplo.interno/pcp-api:${{ github.sha }} .

      # 3. Gera o SBOM da imagem final (formato CycloneDX)
      - run: syft registry.exemplo.interno/pcp-api:${{ github.sha }} -o cyclonedx-json > sbom.cdx.json

      # 4. Verifica vulnerabilidades; falha se houver CRÍTICA sem exceção aprovada
      - run: grype sbom:sbom.cdx.json --fail-on critical

      # 5. Publica imagem, assina e anexa o SBOM como atestado
      - run: docker push registry.exemplo.interno/pcp-api:${{ github.sha }}
      - run: cosign sign --yes registry.exemplo.interno/pcp-api:${{ github.sha }}
      - run: cosign attest --yes --type cyclonedx --predicate sbom.cdx.json registry.exemplo.interno/pcp-api:${{ github.sha }}
# Credenciais do registry vêm de secrets do repositório, nunca do código.
```

## 9. Resposta a uma vulnerabilidade crítica (tipo "Log4Shell")

Quando uma falha grave numa biblioteca amplamente usada é divulgada, a corrida é de **inventário**.

| Passo | Pergunta | Como o SBOM ajuda |
|---|---|---|
| 1. **Inventariar** | Onde esse componente está? | Busca em todos os SBOMs armazenados (em minutos, não dias) |
| 2. **Priorizar** | O que está **exposto** à internet ou processa dados sensíveis? | Cruza com o catálogo de sistemas (OPS-18) |
| 3. **Mitigar** | Dá para reduzir o risco já (regra de firewall, desligar o recurso)? | Mitigação temporária enquanto corrige |
| 4. **Corrigir** | Atualizar, testar, publicar | Pipeline rápido (DORA, OPS-03) |
| 5. **Verificar** | Todos os sistemas foram corrigidos? | Nova varredura dos SBOMs |
| 6. **Aprender** | O que faltou? | Postmortem sem culpa (OPS-10) |

> Se você não consegue responder o passo 1 em um dia, **esse é o primeiro investimento**.

## 10. Maturidade: por onde começar

| Etapa | Ação | Esforço |
|---|---|---|
| 1 | Lockfile + `npm ci` + imagens fixadas | Baixo |
| 2 | SCA no pipeline + Renovate/Dependabot | Baixo |
| 3 | Gerar e **armazenar** SBOM de cada release | Médio |
| 4 | Assinar imagens e verificar na admissão | Médio |
| 5 | Proveniência (SLSA L2/L3), registry interno, VEX | Alto |

## Erros comuns

- Gerar SBOM e **nunca consultar** (vira arquivo morto).
- Alertas demais sem priorização, e o time passa a ignorar todos.
- `:latest` em produção.
- Atualizar tudo automaticamente **sem testes** (a atualização também é um risco).
- Esquecer ferramentas de build e a imagem base, olhando só o código da aplicação.
- Tratar supply chain como projeto de uma vez só, não como rotina.

## Exercícios

1. Escolha um projeto seu, gere um SBOM e conte quantas dependências **transitivas** existem. Quantas você conhece?
2. Escreva uma política de dependências de 5 linhas para o seu time.
3. Descreva, passo a passo, como você responderia a "a biblioteca X tem falha crítica" hoje. Em qual passo você trava?
4. Explique, com suas palavras, a diferença entre **assinatura** e **proveniência**.
5. Para um sistema de PCP, classifique em `affected` ou `not_affected` uma CVE em uma biblioteca de geração de PDF que o sistema não usa em produção (justifique).

## Para memorizar

- SBOM = lista de ingredientes; sem inventário, sem resposta rápida.
- Fixe versões (lockfile, digest) e revise atualizações.
- Assine e **verifique** artefatos; proveniência prova a origem.
- VEX corta o ruído; SLSA é a escada.
- Verifique ferramentas e versões na documentação oficial: este ecossistema muda rápido.

## Aplicação ao cenário industrial (hipótese)

- O fluxo comercial → engenharia 2D/3D → PCP → logística tem **componentes de terceiros sensíveis**: bibliotecas de leitura de CAD/geometria, geradores de PDF de etiquetas, clientes de impressão e integrações com transportadoras.
- Um SBOM por release do monolito modular (SIS-28) permite responder rápido se uma biblioteca de CAD ou de PDF for afetada.
- Se o sistema comercial existente é um sistema legado de terceiros, **peça ao fornecedor o inventário de componentes** (validar com compliance e contrato).
- No chão de fábrica, imagens e atualizações podem passar por **registry local** (OPS-15), reduzindo dependência de internet e controlando o que entra.
- Hipótese a validar: o time é pequeno; comece pela etapa 1 e 2 da seção 10.

Próximo: OPS-17 · Policy as Code (OPA)
