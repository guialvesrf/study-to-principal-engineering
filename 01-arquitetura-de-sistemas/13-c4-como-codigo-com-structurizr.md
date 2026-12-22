# SIS-13 · C4 como código com Structurizr

> **Resumo:** em vez de desenhar caixas à mão (que ficam desatualizadas), você **descreve o modelo uma vez em texto** (Structurizr DSL) e **gera todas as visões C4** a partir dele. O texto vai para o Git, é revisado em PR e nunca diverge do que está desenhado. Este estudo ensina a DSL, os tipos de visão e o fluxo de trabalho.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-09 (C4, Excalidraw e Mermaid).

## Glossário

| Termo | Em português claro |
|---|---|
| **Structurizr DSL** | Linguagem de texto para descrever o modelo C4 |
| **Modelo** | O "banco de dados" de pessoas, sistemas, contêineres e relações |
| **Visão (view)** | Um recorte do modelo desenhado (contexto, contêiner...) |
| **Workspace** | O arquivo `.dsl` que contém modelo + visões + estilos |
| **Structurizr Lite / CLI** | Ferramentas locais para renderizar e exportar o workspace |
| **Diagrama como código** | Diagrama gerado de texto versionado, não desenhado à mão |
| **Single source of truth** | Um único modelo; todas as visões derivam dele |

## 1. Por que modelo e não desenho

**Analogia da planta × fotografia:** um desenho solto é uma foto da obra num dia. Um modelo é a planta: dela você tira a fachada, a planta baixa e o corte. Mudou uma parede? Muda na planta e **todas** as vistas se atualizam.

| Desenho à mão | Modelo (Structurizr) |
|---|---|
| Cada diagrama é independente | Todos derivam do mesmo modelo |
| Desatualiza rápido | Alteração em um lugar reflete em tudo |
| Difícil de revisar em PR | Diferença de texto legível |
| Estilo inconsistente | Estilos centralizados |

## 2. Estrutura de um workspace

```
workspace "nome" "descrição" {
    model { ... pessoas, sistemas, contêineres, componentes, relações ... }
    views { ... visões e estilos ... }
}
```

Elementos do modelo (níveis C4):

| Nível C4 | Palavra na DSL | O que representa |
|---|---|---|
| Contexto | `person`, `softwareSystem` | Quem usa e que sistemas existem |
| Contêiner | `container` | Algo executável/implantável (API, banco, app) |
| Componente | `component` | Parte interna de um contêiner |
| Código | (fora da DSL, opcional) | Classes/funções |

## 3. Exemplo completo e comentado (fintech)

```
workspace "Plataforma de Pagamentos" "Modelo C4 de uma fintech (exemplo didático)" {

    model {
        // --- Pessoas ---
        cliente  = person "Cliente" "Titular de conta que faz transferências"
        analista = person "Analista de Risco" "Revisa operações suspeitas"

        // --- Sistema principal (com contêineres dentro) ---
        pagamentos = softwareSystem "Plataforma de Pagamentos" "Contas, transferências e extrato" {

            app = container "App Mobile" "Interface do cliente" "React Native"

            api = container "API de Pagamentos" "Casos de uso de conta e transferência" "Node.js / TypeScript" {
                // Componentes internos da API
                controller = component "TransferenciaController" "Recebe HTTP e chama o caso de uso" "Express"
                caso       = component "TransferirDinheiro" "Orquestra a transferência" "Caso de uso"
                dominio    = component "Conta" "Regras de saldo e limite" "Entidade de domínio"
                repo       = component "ContaRepositoryPostgres" "Persistência" "Adaptador"

                controller -> caso "Chama"
                caso -> dominio "Aplica regras"
                caso -> repo "Salva via porta"
            }

            fila  = container "Fila de Eventos" "Eventos de transferência" "Mensageria"
            risco = container "Serviço de Risco" "Score antifraude" "Python"
            banco = container "Banco de Dados" "Contas e lançamentos" "PostgreSQL" "Database"
        }

        // --- Sistemas externos ---
        spi = softwareSystem "Liquidação Interbancária" "Rede externa de liquidação" "Externo"
        sms = softwareSystem "Provedor de SMS" "Envio de notificações" "Externo"

        // --- Relações (sempre com verbo e, quando útil, tecnologia) ---
        cliente  -> app "Faz transferências usando"
        analista -> risco "Revisa alertas em"
        app      -> api "Chama" "HTTPS/JSON"
        api      -> banco "Lê e grava" "SQL"
        api      -> fila "Publica TransferenciaRealizada" "AMQP"
        fila     -> risco "Entrega eventos"
        api      -> spi "Liquida transferências" "HTTPS"
        api      -> sms "Notifica via" "HTTPS"
        repo     -> banco "Lê e grava" "SQL"

        // --- Implantação ---
        producao = deploymentEnvironment "Producao" {
            deploymentNode "Nuvem" "" "Provedor de nuvem" {
                deploymentNode "Cluster" "" "Kubernetes" {
                    containerInstance api
                    containerInstance risco
                }
                deploymentNode "Banco gerenciado" "" "PostgreSQL gerenciado" {
                    containerInstance banco
                }
            }
        }
    }

    views {
        // 1. Contexto: o sistema no mundo
        systemContext pagamentos "Contexto" {
            include *
            autolayout lr
        }

        // 2. Contêineres: por dentro do sistema
        container pagamentos "Conteineres" {
            include *
            autolayout lr
        }

        // 3. Componentes: por dentro da API
        component api "Componentes" {
            include *
            autolayout lr
        }

        // 4. Dinâmica: um fluxo em ordem
        dynamic pagamentos "FluxoTransferencia" "Transferência feita pelo cliente" {
            cliente -> app "1. Solicita transferência"
            app -> api "2. POST /transferencias"
            api -> banco "3. Debita e credita (transação)"
            api -> fila "4. Publica evento"
            autolayout lr
        }

        // 5. Implantação: onde roda
        deployment pagamentos "Producao" "Implantacao" {
            include *
            autolayout lr
        }

        // Estilos centralizados
        styles {
            element "Person"   { shape person  background #08427b color #ffffff }
            element "Database" { shape cylinder }
            element "Externo"  { background #999999 color #ffffff }
        }
    }
}
```

> Confira a sintaxe na documentação da versão atual do Structurizr antes de adotar: a DSL evolui.

## 4. As cinco visões e quando usar

| Visão | Pergunta que responde | Público |
|---|---|---|
| **Contexto** | Que sistemas e pessoas interagem? | Negócio, todos |
| **Contêiner** | Que peças executáveis existem e como falam? | Devs, ops |
| **Componente** | Como é por dentro de um contêiner? | Devs do módulo |
| **Dinâmica** | Em que ordem as coisas acontecem? | Devs, QA |
| **Implantação** | Onde cada coisa roda? | Ops, segurança |

**Regra:** cada visão mostra **um nível de abstração**. Misturar contexto e componente na mesma figura confunde.

## 5. Ferramentas e exportação (conceitos)

| Ferramenta | Para quê |
|---|---|
| **Structurizr Lite** | Renderizar o workspace localmente (via contêiner) com edição do `.dsl` |
| **Structurizr CLI** | Validar e **exportar** em lote (bom para pipeline) |
| **Exportadores** | Gerar **Mermaid**, **PlantUML**, DOT e outros a partir do mesmo modelo |
| **Structurizr (nuvem)** | Serviço hospedado (verifique planos e condições atuais) |

Fluxo típico: `docs/arquitetura/workspace.dsl` → CLI valida no CI → exporta Mermaid → embute no README/Wiki.

## 6. Versionar no Git e revisar em PR

```
repositorio/
├── docs/
│   └── arquitetura/
│       ├── workspace.dsl      # modelo e visões
│       └── adr/               # ADRs (SIS-03)
│           └── 0007-ledger-postgres.md
```

Boas práticas:

1. **Mudou arquitetura? Mude o `.dsl` no mesmo PR** do código.
2. Revisor olha o **diff do texto**: "por que apareceu uma relação nova API → SMS?".
3. CI **valida** o `.dsl` (falha se estiver quebrado).
4. Ligue **ADR ↔ modelo**: cite o ADR na descrição do elemento ou em comentário.

### Ligando ADR ao modelo

```
banco = container "Banco de Dados" "Contas e lançamentos. Ver ADR-007." "PostgreSQL" "Database"
```

## 7. Alternativas e quando usar cada

| Ferramenta | Ponto forte | Limite | Use quando |
|---|---|---|---|
| **Structurizr DSL** | Um modelo, várias visões, C4 completo | Curva de aprendizado da DSL | Arquitetura que precisa ficar consistente e viva |
| **Mermaid (C4 ou flowchart)** | Renderiza em GitHub/GitLab, simples | Sem modelo único; cada diagrama isolado | Diagramas rápidos dentro do README |
| **PlantUML + C4-PlantUML** | Maduro, muitos tipos de diagrama | Layout menos bonito, sintaxe verbosa | Time já usa PlantUML |
| **Excalidraw** | Rápido, informal, ótimo para workshop | Sem modelo; fica desatualizado | Brainstorm e esboço |
| **draw.io / Miro** | Flexível, colaborativo | Difícil versionar/revisar | Reuniões e diagramas pontuais |

**Regra prática:** esboce no **Excalidraw**, consolide no **Structurizr**, exponha no README via **Mermaid** exportado.

## 8. Checklist de revisão do modelo

- [ ] Todo `container` tem tecnologia e responsabilidade em uma frase?
- [ ] Toda relação tem **verbo** (e protocolo quando importa)?
- [ ] Sistemas externos estão marcados e com estilo próprio?
- [ ] Há legenda/estilos consistentes?
- [ ] Cada visão tem **título** e **um nível** de abstração?
- [ ] Mudanças recentes de arquitetura refletidas e ligadas a um ADR?
- [ ] O `.dsl` valida no CI?

## 9. Erros comuns

| Erro | Efeito |
|---|---|
| Modelar tudo no nível de componente | Ninguém lê; custo de manutenção alto |
| Relações sem verbo ("api -> banco") | O diagrama não explica nada |
| Modelo separado do código e sem dono | Desatualiza em semanas |
| Misturar níveis na mesma visão | Confusão |
| Exportar imagem e esquecer o `.dsl` | Perde a fonte de verdade |
| Tratar a DSL como fim | O objetivo é **comunicar**, não desenhar bonito |

## Exercícios

1. Reescreva o exemplo para uma **medtech** (paciente, médico, prontuário, laboratório externo) em DSL.
2. Acrescente uma visão **dinâmica** para "emissão de prescrição".
3. Crie um estilo para sistemas externos e outro para bancos de dados.
4. Simule um PR: adicione um contêiner "Serviço de Notificação" e escreva o ADR que o justifica.
5. Escolha, para três situações do seu dia a dia, a ferramenta ideal da tabela da seção 7 e justifique.

## Para memorizar

- **Um modelo, várias visões**: mudou uma vez, atualiza tudo.
- Texto no Git + revisão em PR + validação no CI = documentação viva.
- Cada visão com **um nível** e **relações com verbo**.
- Esboce no Excalidraw, consolide no Structurizr, publique em Mermaid.
- Verifique a sintaxe e os planos atuais das ferramentas antes de adotar.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar: o fluxo comercial → engenharia 2D/3D → PCP → logística/expedição vira um único workspace.

- **Contexto:** pessoas (vendedor, engenheiro, planejador do PCP, expedição) e sistemas externos (comercial existente, transportadora, emissão fiscal).
- **Contêineres:** app dos vendedores, API/BFF, módulos (Engenharia, Validação, PCP, Logística), banco relacional e object storage para arquivos CAD (SIS-08).
- **Dinâmica:** "pedido aprovado → validação → liberação → ordem de produção → expedição".
- **Implantação:** servidor local na fábrica versus nuvem (OPS-01, OPS-15), conforme a decisão.

O `.dsl` entra no repositório com o ADR da decisão (SIS-28) e ajuda a levar a conversa para a diretoria com um diagrama que nunca diverge do código.

Próximo: SIS-14 · Evolutionary Architecture e fitness functions
