# SIS-09 · Diagramas de arquitetura: C4, Excalidraw e Mermaid

> **Resumo:** um diagrama de arquitetura só serve se **outra pessoa entende sem você explicar**. O modelo **C4** dá 4 níveis de zoom (como o Google Maps), o **Mermaid** transforma diagrama em texto versionável, e o **Excalidraw** é ótimo para rascunhar e discutir. Saber desenhar bem é metade de saber defender uma decisão.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-01 e SIS-03).

## Glossário

| Termo | Em português claro |
|---|---|
| **C4** | Modelo de 4 níveis de zoom: Contexto, Contêiner, Componente, Código |
| **Contêiner (C4)** | Algo que **roda e guarda dados**: app web, API, banco, fila. **Não** é só Docker |
| **Componente** | Bloco de código dentro de um contêiner (módulo, serviço interno) |
| **Mermaid** | Linguagem em texto que gera diagramas (renderiza no GitHub, GitLab, Notion, VS Code) |
| **Excalidraw** | Quadro branco com visual "feito à mão", rápido para rascunhar |
| **Diagrama como código** | O diagrama é um arquivo de texto, versionado e revisado como código |
| **Legenda** | Explica o que cada forma, cor e seta significa |

## 1. Por que desenhar (e por que desenhar bem)

**Analogia do mapa:** ninguém usa o mesmo mapa para atravessar o país e para achar uma rua. Você dá **zoom**. Um diagrama que mistura "servidor", "classe" e "departamento" é um mapa que tenta mostrar tudo ao mesmo tempo e não ajuda ninguém.

Diagramas servem para:
- **Alinhar** o time e o negócio antes de construir.
- **Defender** uma decisão (acompanha o ADR, ver SIS-03).
- **Onboarding** de pessoas novas.
- **Achar problemas** cedo (a seta que nunca deveria existir fica visível).

## 2. O modelo C4 (4 níveis de zoom)

| Nível | Pergunta que responde | Público | Exemplo |
|---|---|---|---|
| **1. Contexto** | Que sistema é este e com quem ele fala? | Todos, inclusive negócio | Plataforma de pagamentos, clientes, banco central |
| **2. Contêiner** | De que peças executáveis ele é feito? | Devs, arquitetos, ops | App web, API, banco, fila |
| **3. Componente** | O que há dentro de um contêiner? | Devs do time | Módulos da API |
| **4. Código** | Como as classes se relacionam? | Quase nunca desenhado (a IDE gera) | Diagrama de classes |

**Regra prática:** na maioria dos projetos, **níveis 1 e 2 bastam**. Faça o 3 só para a parte complexa. O 4 raramente vale o esforço.

### 2.1 Nível 1: Contexto (exemplo fintech)

```mermaid
flowchart TB
    cliente["👤 Cliente<br/>[Pessoa]<br/>Faz transferências pelo app"]
    analista["👤 Analista de Risco<br/>[Pessoa]<br/>Revisa operações suspeitas"]

    pix["💳 Plataforma de Pagamentos<br/>[Sistema em construção]<br/>Executa transferências e mantém saldos"]

    bacen["🏦 Rede de Pagamentos Instantâneos<br/>[Sistema externo]<br/>Liquida os Pix"]
    sms["📱 Provedor de SMS<br/>[Sistema externo]<br/>Envia códigos de confirmação"]

    cliente -->|"Transfere dinheiro"| pix
    analista -->|"Aprova ou bloqueia"| pix
    pix -->|"Envia ordem de pagamento [HTTPS]"| bacen
    pix -->|"Envia código [HTTPS]"| sms
```

O que este nível mostra: **pessoas e sistemas**. Nenhuma tecnologia. Qualquer pessoa do negócio entende.

### 2.2 Nível 2: Contêiner (a mesma fintech, por dentro)

```mermaid
flowchart TB
    cliente["👤 Cliente"]
    analista["👤 Analista de Risco"]

    subgraph plataforma["Plataforma de Pagamentos"]
        app["App Mobile<br/>[React Native]<br/>Tela do cliente"]
        painel["Painel de Risco<br/>[Web, TypeScript]<br/>Revisão de operações"]
        api["API de Transferências<br/>[Node.js]<br/>Regras de saldo e limite"]
        worker["Worker de Liquidação<br/>[Node.js]<br/>Fala com a rede de pagamentos"]
        fila[("Fila de Eventos<br/>[RabbitMQ]")]
        banco[("Banco de Contas<br/>[PostgreSQL]<br/>Saldos e lançamentos")]
    end

    bacen["🏦 Rede de Pagamentos [externo]"]

    cliente --> app
    analista --> painel
    app -->|"JSON/HTTPS"| api
    painel -->|"JSON/HTTPS"| api
    api -->|"SQL (transação)"| banco
    api -->|"Publica TransferenciaSolicitada"| fila
    fila -->|"Consome"| worker
    worker -->|"HTTPS"| bacen
```

Observe: cada caixa tem **nome + tecnologia + responsabilidade**. As setas dizem **o que trafega e como**.

### 2.3 Nível 3: Componente (dentro da "API de Transferências")

```mermaid
flowchart LR
    subgraph api["API de Transferências [Node.js]"]
        ctrl["TransferenciaController<br/>[HTTP]"]
        caso["TransferirDinheiro<br/>[Caso de uso]"]
        dominio["Conta, Dinheiro<br/>[Domínio]"]
        repo["ContaRepositoryPostgres<br/>[Adaptador]"]
        pub["PublicadorDeEventos<br/>[Adaptador]"]
    end
    banco[("PostgreSQL")]
    fila[("RabbitMQ")]

    ctrl --> caso
    caso --> dominio
    caso --> repo
    caso --> pub
    repo --> banco
    pub --> fila
```

Este nível é o ponto de encontro com a arquitetura de código (ver COD-03 e COD-04).

### 2.4 Nível 4: Código

Normalmente **não se desenha à mão**. Gere pela IDE ou ferramenta se alguém pedir. Se você está desenhando classes para "documentar", provavelmente o código já é a melhor documentação.

## 3. Outros diagramas que todo arquiteto deve saber fazer

### 3.1 Sequência (quem fala com quem, em que ordem)

Ótimo para **fluxos** e para provar onde está o risco (tempo, falha, consistência).

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant A as App
    participant API as API de Transferências
    participant DB as Banco
    participant Q as Fila
    participant W as Worker
    participant R as Rede de Pagamentos

    C->>A: Confirma transferência
    A->>API: POST /transferencias
    API->>DB: Debita saldo (transação)
    DB-->>API: OK
    API->>Q: Publica TransferenciaSolicitada
    API-->>A: 202 Aceita (protocolo)
    Q->>W: Entrega evento
    W->>R: Envia ordem
    alt Rede responde OK
        R-->>W: Liquidada
        W->>DB: Marca como concluída
    else Rede falha ou expira
        R--xW: Timeout
        W->>DB: Estorna saldo
    end
```

Uma boa pergunta para este diagrama: "o que acontece se o worker cair entre os passos 5 e 8?" Se ninguém sabe, achou um risco.

### 3.2 Implantação (onde cada coisa roda)

```mermaid
flowchart TB
    subgraph nuvem["Nuvem (região única, 2 zonas)"]
        subgraph zonaA["Zona A"]
            apiA["API (2 instâncias)"]
            dbP[("PostgreSQL primário")]
        end
        subgraph zonaB["Zona B"]
            apiB["API (2 instâncias)"]
            dbR[("PostgreSQL réplica")]
        end
        lb["Balanceador de carga"]
    end
    internet(("Internet")) --> lb
    lb --> apiA
    lb --> apiB
    apiA --> dbP
    apiB --> dbP
    dbP -. replicação .-> dbR
```

Serve para conversar sobre **disponibilidade, custo e falhas** (ver OPS-01 e OPS-14).

### 3.3 Dados (entidades e relações)

```mermaid
erDiagram
    CONTA ||--o{ LANCAMENTO : possui
    CONTA {
        uuid id PK
        string titular_ref "referência, sem dado pessoal aqui"
        bigint saldo_centavos
    }
    LANCAMENTO {
        uuid id PK
        uuid conta_id FK
        bigint valor_centavos
        string tipo "DEBITO ou CREDITO"
        timestamp criado_em
    }
    TRANSFERENCIA ||--|{ LANCAMENTO : gera
    TRANSFERENCIA {
        uuid id PK
        string status
        timestamp solicitada_em
    }
```

## 4. Excalidraw: passo a passo para montar um diagrama

O Excalidraw (excalidraw.com, também plugin do VS Code e do Obsidian) é ideal para **rascunhar em reunião**. Fluxo sugerido:

1. **Defina o objetivo:** "qual pergunta este diagrama responde?" (escreva como título).
2. **Escolha o nível C4** (contexto ou contêiner). Não misture.
3. **Posicione as pessoas e sistemas externos** nas bordas; o sistema principal ao centro.
4. **Use formas com significado fixo:**

| Forma | Significado sugerido |
|---|---|
| Retângulo | Aplicação / serviço |
| Cilindro (ou retângulo com topo arredondado) | Banco de dados / armazenamento |
| Losango | Decisão (apenas em fluxos) |
| Figura de pessoa | Usuário / ator |
| Retângulo tracejado | Fronteira (sistema, rede, nuvem) |

5. **Use cores com significado fixo** (e coloque na legenda):

| Cor | Significado sugerido |
|---|---|
| Azul | Sistema que estamos construindo |
| Cinza | Sistema externo |
| Verde | Armazenamento de dados |
| Laranja | Ponto de atenção / risco |

6. **Desenhe setas rotuladas:** de quem para quem, **o que trafega** e **como** (ex.: "JSON/HTTPS", "evento").
7. **Adicione a legenda** num canto: formas, cores, tipos de seta (contínua = síncrona, tracejada = assíncrona).
8. **Revise** com o checklist da seção 8.
9. **Exporte:**
   - **`.excalidraw`** (arquivo editável, guarde no repositório).
   - **PNG/SVG** (para documentos e apresentações; marque "Incorporar cena" para poder reabrir o PNG no editor).
10. **Versione** no repositório, por exemplo em `docs/arquitetura/` com o nome do nível (`c2-conteineres.excalidraw`).

**Dica:** monte uma **biblioteca** própria (ícones de banco, fila, nuvem, usuário) e importe em qualquer desenho. O Excalidraw tem bibliotecas públicas prontas (busque por "AWS", "Azure", "Kubernetes").

## 5. Mermaid ou Excalidraw? (quando usar cada um)

| Critério | Mermaid | Excalidraw |
|---|---|---|
| Mudança frequente | **Ótimo** (muda texto) | Trabalhoso |
| Revisão em pull request | **Ótimo** (diff de texto) | Ruim (diff de JSON) |
| Rascunho em reunião / workshop | Ruim | **Ótimo** |
| Controle de layout | Limitado | **Total** |
| Apresentação para diretoria | Médio | **Bom** |
| Acompanha o ADR no repositório | **Ótimo** | Bom |

**Regra prática:** *rascunhe* no Excalidraw, *consolide* em Mermaid o que precisa viver junto do código.

## 6. Alternativas de ferramentas

| Ferramenta | Tipo | Quando considerar |
|---|---|---|
| **draw.io (diagrams.net)** | Visual, gratuita, offline | Diagramas formais, muitas bibliotecas de nuvem |
| **Structurizr** | Código (DSL do C4) | Quer **um modelo único** que gera todos os níveis C4 |
| **PlantUML** | Código | Time já usa; muito completo para sequência e UML |
| **Miro / FigJam** | Quadro colaborativo | Workshops (Event Storming, ver COD-01) com muita gente |
| **Lucidchart** | Visual (pago) | Empresa já licencia e quer integração com o pacote de escritório |

Qualquer uma serve. O que importa é **padronizar no time** e **guardar de forma que todos acessem e atualizem**.

## 7. Diagrama como código junto do ADR

```
docs/
├── adr/
│   ├── 0007-ledger-em-postgres.md
│   └── 0008-liquidacao-assincrona.md
└── arquitetura/
    ├── c1-contexto.md          # contém o bloco mermaid
    ├── c2-conteineres.md
    ├── fluxo-transferencia.md   # sequência
    └── c2-conteineres.excalidraw
```

Boas práticas:
- O **ADR referencia** o diagrama ("ver `c2-conteineres.md`") e o diagrama referencia o ADR.
- **Mudou a arquitetura, muda o diagrama no mesmo pull request.**
- Data e versão no rodapé do diagrama ("atualizado em DD/MM/AAAA").

## 8. Checklist de revisão de diagrama

- [ ] Tem **título** que diz o que mostra e o nível (ex.: "C2 · Contêineres da Plataforma de Pagamentos").
- [ ] Tem **legenda** (formas, cores, tipos de seta).
- [ ] Mantém **um único nível de abstração** (não mistura servidor com classe).
- [ ] Toda caixa tem **nome + responsabilidade** (e tecnologia, a partir do C2).
- [ ] Toda seta tem **rótulo** (o que trafega e como) e **direção** clara.
- [ ] Fronteiras (nuvem, rede, sistema) estão **explícitas**.
- [ ] Cabe em **uma tela** (se não cabe, divida em dois diagramas).
- [ ] Alguém que **não participou** da reunião entende em 1 minuto.
- [ ] Mostra onde ficam os **dados sensíveis** e as **integrações externas**.
- [ ] Tem **data** e **dono** (quem atualiza).

## Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| Caixas e setas sem significado ("caixinha com setinha") | Cada pessoa interpreta de um jeito | Legenda + rótulos |
| Misturar níveis (usuário, tabela e classe no mesmo desenho) | Ninguém sabe o que olhar | Um nível por diagrama |
| Setas sem rótulo | Não dá para saber se é HTTP, fila ou arquivo | Rotule sempre |
| Diagrama "enorme" com 40 caixas | Ilegível | Dividir por contexto/fluxo |
| Diagrama desatualizado | Pior que nenhum: engana | Atualizar no mesmo pull request |
| Só desenhar o "caminho feliz" | Esconde falhas | Fluxo de erro no diagrama de sequência |
| Desenhar tecnologia no nível 1 | Afasta o negócio | Nível 1 só pessoas e sistemas |
| Guardar só em PNG | Ninguém consegue editar | Guardar o fonte (`.excalidraw` ou Mermaid) |

## Exercícios

1. Desenhe o **C1** de uma medtech de telemedicina: paciente, médico, plataforma, laboratório externo, convênio.
2. A partir do C1, desenhe o **C2** com app, API, banco, fila e serviço de vídeo. Rotule todas as setas.
3. Escreva em Mermaid um **diagrama de sequência** do fluxo "médico emite prescrição que o paciente recebe no app". Inclua o caminho de falha (notificação não entregue).
4. Monte no Excalidraw o mesmo C2 com **cores e legenda**, exporte `.excalidraw` e PNG com cena incorporada.
5. Pegue um diagrama antigo do seu trabalho e aplique o **checklist da seção 8**. Quantos itens falharam?

## Para memorizar

- C4 = zoom em 4 níveis. **Níveis 1 e 2 resolvem quase tudo.**
- Todo diagrama tem **título, legenda e setas rotuladas**.
- **Rascunhe** no Excalidraw, **consolide** em Mermaid, **versione** junto do ADR.
- Diagrama desatualizado é pior que nenhum.

**Próximo: SIS-10**

Próximo: SIS-10 · Segurança, LGPD e identidade
