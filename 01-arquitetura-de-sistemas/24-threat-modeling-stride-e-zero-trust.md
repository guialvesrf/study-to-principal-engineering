# SIS-24 · Threat modeling (STRIDE), trust boundaries e Zero Trust

> **Resumo:** *threat modeling* é o hábito de perguntar, **durante o desenho**, "o que pode dar errado aqui e o que faremos a respeito?". Em vez de descobrir falhas após o ataque, você desenha o fluxo de dados, marca as **fronteiras de confiança**, passa por cada ameaça do **STRIDE**, prioriza e transforma as mitigações em requisitos. **Zero Trust** é a postura de arquitetura que decorre disso: nunca confiar só porque "está dentro da rede". Aprofunda a introdução de SIS-10.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-09 (diagramas) e SIS-10 (segurança, introdução).

## Glossário

| Termo | Em português claro |
|---|---|
| **Threat modeling** | Análise estruturada de ameaças feita durante o design |
| **Shift-left** | Antecipar a segurança para o início do ciclo, onde corrigir é barato |
| **DFD** | *Data Flow Diagram*: diagrama de como os dados fluem entre atores, processos e armazenamentos |
| **Trust boundary** | Fronteira onde muda o nível de confiança (internet → API, API → banco, sistema → terceiro) |
| **Ativo (asset)** | O que vale proteger (dado, serviço, reputação, dinheiro) |
| **Ameaça** | Algo que pode dar errado e causar dano |
| **Vulnerabilidade** | Fraqueza que permite concretizar a ameaça |
| **Mitigação** | Controle que reduz a probabilidade ou o impacto |
| **STRIDE** | Mnemônico de seis categorias de ameaça |
| **Zero Trust** | "Nunca confie, sempre verifique": cada acesso é autenticado e autorizado |
| **mTLS** | TLS mútuo: cliente e servidor provam identidade com certificados |
| **Microsegmentação** | Dividir a rede em zonas pequenas com regras estritas entre elas |
| **Superfície de ataque** | Soma de pontos por onde alguém pode atacar |

## 1. Por que modelar ameaças

**Analogia da planta do prédio:** é muito mais barato decidir onde ficam portas e cofre **na planta** do que quebrar parede depois do assalto.

| Quando se acha a falha | Custo relativo |
|---|---|
| No desenho (threat modeling) | Baixo: muda um diagrama |
| No desenvolvimento | Médio: refatoração |
| Em produção, após incidente | Alto: dano, multa, reputação, correção emergencial |

Threat modeling **não** exige especialista em segurança: exige conhecer o sistema e seguir um roteiro.

## 2. As quatro perguntas (modelo de Shostack)

| # | Pergunta | Entregável |
|---|---|---|
| 1 | **O que estamos construindo?** | DFD com fronteiras de confiança |
| 2 | **O que pode dar errado?** | Lista de ameaças (STRIDE) |
| 3 | **O que vamos fazer a respeito?** | Mitigações, aceitação ou transferência de risco |
| 4 | **Fizemos um bom trabalho?** | Revisão, testes e validação das mitigações |

## 3. Passo 1: desenhar o DFD

Elementos: **atores externos** (retângulo), **processos** (círculo), **armazenamentos** (barras) e **fluxos** (setas). As **fronteiras de confiança** são linhas tracejadas.

```mermaid
flowchart LR
    U[Usuário<br/>app/web] -->|HTTPS| GW((API Gateway))
    subgraph ZONA_APP [Zona da aplicação]
        GW --> SVC((Serviço de pagamentos))
        SVC --> DB[(Banco de contas)]
        SVC --> FILA[(Fila de eventos)]
    end
    SVC -->|HTTPS + mTLS| PSP[Provedor externo<br/>de pagamento]
    FILA --> AUD((Serviço de auditoria))
    AUD --> LOG[(Log imutável)]
    classDef ext fill:#eee,stroke:#999;
    class U,PSP ext;
```

> Trace mentalmente as fronteiras: **internet → gateway**, **gateway → serviços**, **serviços → banco**, **serviço → terceiro**. Cada seta que **cruza** uma fronteira é onde você mais procura ameaças.

### Trust boundaries: como identificar

| Muda... | Exemplo | Por quê é fronteira |
|---|---|---|
| **Quem controla** | Seu sistema ↔ provedor externo | Você não controla o outro lado |
| **Nível de privilégio** | Usuário comum ↔ administrador | Escalada de privilégio |
| **Rede/zona** | Internet ↔ rede interna ↔ rede do banco | Movimento lateral |
| **Processo/host** | Navegador ↔ servidor | O cliente **nunca** é confiável |
| **Sensibilidade do dado** | Dado público ↔ dado de saúde | Regras e controles diferentes |

**Regra de ouro:** tudo que **cruza** uma fronteira de confiança é **entrada não confiável** até ser validada.

## 4. Passo 2: STRIDE em detalhe

Para cada elemento e fluxo do DFD, pergunte as seis letras.

| Letra | Ameaça | Propriedade violada | Exemplo | Mitigações típicas |
|---|---|---|---|---|
| **S** | **Spoofing** (falsificar identidade) | Autenticidade | Usar token roubado; serviço falso se passando pelo provedor | MFA, tokens de curta duração, **mTLS**, validação de certificados |
| **T** | **Tampering** (adulterar) | Integridade | Alterar o valor da transferência em trânsito ou no banco | TLS, assinatura de mensagens, constraints, controle de versão otimista |
| **R** | **Repudiation** (negar autoria) | Não repúdio | "Eu não aprovei essa prescrição" | Trilha de auditoria assinada e imutável, relógios sincronizados |
| **I** | **Information disclosure** (vazar) | Confidencialidade | Extrato de outro cliente (IDOR), log com CPF | Autorização por objeto, criptografia, mascaramento, minimização |
| **D** | **Denial of service** (negar serviço) | Disponibilidade | Flood de requisições; mensagem gigante | Rate limit, quotas, timeouts, filas, autoscaling (OPS-07) |
| **E** | **Elevation of privilege** (escalar) | Autorização | Mudar `papel=admin` na requisição; SQL injection | Autorização no servidor, menor privilégio, consultas parametrizadas |

### Aplicação por tipo de elemento

| Elemento do DFD | Ameaças mais relevantes |
|---|---|
| Ator externo | S, R |
| Processo | S, T, R, I, D, E (todas) |
| Armazenamento | T, I, D (e R se for log) |
| Fluxo de dados | T, I, D |

## 5. Passo 3: priorizar e decidir

### Matriz simples (probabilidade × impacto)

| Impacto \ Probabilidade | Baixa | Média | Alta |
|---|---|---|---|
| **Alto** | Média | Alta | **Crítica** |
| **Médio** | Baixa | Média | Alta |
| **Baixo** | Baixa | Baixa | Média |

Alternativa: **DREAD** (dano, reprodutibilidade, exploração, usuários afetados, descoberta), pontuando 1 a 3 e somando. É subjetivo: use para **ordenar**, não como verdade absoluta.

### Quatro respostas possíveis a cada risco

| Resposta | Significado | Exemplo |
|---|---|---|
| **Mitigar** | Adicionar controle | Rate limit na API |
| **Eliminar** | Remover o recurso/dado | Parar de guardar o CVV |
| **Transferir** | Passar o risco (seguro, terceiro) | Usar provedor certificado de pagamento |
| **Aceitar** | Assumir conscientemente, **registrado em ADR** | Risco baixo com custo de mitigação alto |

## 6. Exemplo completo A: API de pagamentos (fintech)

Fluxo: app → gateway → serviço de pagamentos → banco/fila/provedor. Fictício.

| ID | Elemento/fluxo | STRIDE | Ameaça | Prob. | Impacto | Risco | Mitigação | Responsável |
|---|---|---|---|---|---|---|---|---|
| T1 | App → Gateway | S | Token roubado reutilizado | Média | Alto | Alta | Tokens curtos, refresh rotativo, MFA em ações sensíveis (SIS-25) | Time Identidade |
| T2 | Gateway → Serviço | T | Alterar valor da requisição | Baixa | Alto | Média | Validação no servidor, assinatura de requisição crítica | Time Pagamentos |
| T3 | Serviço → Banco | E | SQL injection eleva acesso | Baixa | Alto | Média | Consultas parametrizadas, conta de banco com menor privilégio | Time Pagamentos |
| T4 | Serviço → Provedor | S | Resposta forjada de "pago" | Baixa | Alto | Média | mTLS, validação de assinatura de webhook, conciliação diária | Time Pagamentos |
| T5 | API pública | D | Flood de requisições | Alta | Médio | Alta | Rate limit por cliente, WAF, autoscaling | Plataforma |
| T6 | Log de auditoria | R | Apagar/alterar registro de operação | Baixa | Alto | Média | Log imutável (WORM), hash encadeado, acesso restrito | Segurança |
| T7 | Endpoint de extrato | I | Acessar extrato de outro cliente (IDOR) | Média | Alto | Alta | Autorização por objeto (cliente do token = dono da conta) | Time Pagamentos |
| T8 | Logs de aplicação | I | CPF e valores em log | Média | Médio | Média | Mascaramento, política de logs sem dado pessoal (SIS-26) | Todos |

### Mitigação de T7 em código (autorização por objeto)

```ts
// Toda consulta de extrato valida que a conta pertence ao cliente do token.
// O id do cliente vem do token validado (SIS-25), NUNCA do corpo/parâmetro da requisição.
async function obterExtrato(clienteId: string, contaId: string) {
  const conta = await contas.buscarPorId(contaId);           // consulta parametrizada
  if (!conta || conta.clienteId !== clienteId) {
    // Mesma resposta para "não existe" e "não é sua": não revela a existência de contas alheias.
    throw new ErroNaoEncontrado("Conta não encontrada");
  }
  return extratos.listar(contaId);
}
```

## 7. Exemplo completo B: app de prontuário (medtech)

| ID | Ameaça | STRIDE | Risco | Mitigação |
|---|---|---|---|---|
| M1 | Profissional acessa prontuário de paciente que não atende ("curiosidade") | I | Alta | Autorização por vínculo (ABAC): só profissional com atendimento ativo; **registro de acesso** e revisão periódica |
| M2 | Prescrição alterada após emissão | T | Alta | Prescrição imutável; alteração gera nova versão com assinatura e carimbo de tempo |
| M3 | Médico nega ter emitido prescrição | R | Média | Assinatura digital e trilha de auditoria |
| M4 | Exportação em massa de prontuários por conta comprometida | I | Crítica | Limite e alerta de volume, MFA, aprovação para exportação, DLP |
| M5 | Indisponibilidade em pronto-atendimento | D | Alta | Alta disponibilidade, modo degradado com leitura offline (OPS-14, OPS-15) |
| M6 | Dado de saúde em ambiente de testes | I | Alta | Dados sintéticos/mascarados em dev e homologação (SIS-26) |

> Dado de saúde é **sensível** pela LGPD: valide requisitos com jurídico/DPO e, se houver, com normas setoriais.

## 8. Outras metodologias (resumo)

| Método | Foco | Use quando |
|---|---|---|
| **STRIDE** | Ameaças por tipo, sobre o DFD | Ponto de partida geral (**recomendado**) |
| **PASTA** | Processo em 7 etapas, centrado em risco de negócio e simulação de ataque | Análises mais formais e orientadas ao negócio |
| **LINDDUN** | Ameaças de **privacidade** (vinculação, identificação, não repúdio indesejado, detecção, divulgação, desconhecimento, não conformidade) | Sistemas com muito dado pessoal |
| **Attack trees** | Árvore que decompõe um objetivo do atacante em passos | Aprofundar um risco crítico específico |

**Ferramentas:** OWASP Threat Dragon (código aberto, DFD + ameaças), Microsoft Threat Modeling Tool, ou o próprio Mermaid + uma planilha/tabela versionada. A ferramenta importa menos que **manter o modelo vivo no repositório**, junto dos ADRs (SIS-03).

## 9. Zero Trust

**Analogia do condomínio:** o modelo antigo é "se passou pela portaria, pode entrar em qualquer apartamento". Zero Trust é "cada porta confere quem você é, toda vez".

### Princípios

| Princípio | Significado | Como aplicar |
|---|---|---|
| **Nunca confie, sempre verifique** | Estar "na rede interna" não dá confiança | Autenticar e autorizar **cada** requisição, inclusive interna |
| **Menor privilégio** | Só o acesso mínimo e necessário | Papéis estreitos; permissões de serviço por função |
| **Assuma a violação** | Planeje como se já houvesse invasor | Segmentação, detecção, logs, resposta a incidente |
| **Verifique explicitamente** | Use todos os sinais (identidade, dispositivo, contexto) | Acesso condicional, MFA adaptativo |
| **Acesso just-in-time** | Privilégio temporário | Elevação por tempo limitado e com aprovação |

### Blocos de arquitetura

| Bloco | Papel |
|---|---|
| **Identidade forte** (usuário e serviço) | Base de tudo (SIS-25) |
| **mTLS entre serviços** | Cada serviço prova quem é; o tráfego é cifrado |
| **Microsegmentação** | Políticas de rede: o serviço A só fala com B e C |
| **Autorização contínua** | Políticas avaliadas a cada requisição (OPA, OPS-17) |
| **Segredos gerenciados e rotativos** | Sem credenciais fixas (Vault, SIS-25) |
| **Observabilidade e auditoria** | Detectar e investigar (OPS-10) |

```yaml
# Exemplo conceitual de política de rede (Kubernetes NetworkPolicy):
# só o gateway pode falar com o serviço de pagamentos; todo o resto é negado.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: pagamentos-somente-gateway
spec:
  podSelector: { matchLabels: { app: pagamentos } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: { matchLabels: { app: gateway } }
      ports:
        - { protocol: TCP, port: 8080 }
```

### Zero Trust não é produto

Não existe "comprar Zero Trust". É uma **direção** feita de decisões: identidade, segmentação, políticas e monitoramento. Avance por etapas, começando pelos ativos mais críticos.

## 10. Threat modeling contínuo

| Gatilho | Ação |
|---|---|
| Nova funcionalidade com dado sensível ou nova integração | Sessão curta de modelagem antes de construir |
| Mudança de fronteira (novo provedor, novo canal, exposição pública) | Atualizar DFD e revisar ameaças |
| Incidente ou *near miss* | Revisar o modelo: o que não previmos? |
| Revisão periódica (ex.: semestral) | Reavaliar riscos aceitos |

### Modelo de sessão de 90 minutos

| Tempo | Atividade | Quem |
|---|---|---|
| 0–10 | Objetivo e escopo (qual fluxo?) | Facilitador |
| 10–30 | Desenhar o DFD e marcar fronteiras | Devs + arquiteto |
| 30–60 | STRIDE por elemento; anotar ameaças | Todos (incluir segurança, negócio, operação) |
| 60–80 | Priorizar e escolher respostas | Arquiteto + tech lead |
| 80–90 | Itens de ação com dono e prazo; registrar em ADR/backlog | Facilitador |

**Saídas:** DFD versionado, tabela de ameaças, ADRs de riscos aceitos e itens no backlog. Meça: nº de ameaças mitigadas, tempo de correção e incidentes evitados.

## Erros comuns

- Modelar só depois do código pronto.
- DFD sem fronteiras de confiança (sem elas, STRIDE vira lista aleatória).
- Confiar no que vem do cliente (validação só no front-end).
- Tratar a rede interna como confiável.
- Lista de ameaças sem dono nem prazo.
- Aceitar risco sem registrar quem aceitou e por quê.
- Fazer uma vez e nunca atualizar.

## Exercícios

1. Desenhe o DFD do fluxo "vendedor cria pedido no app → comercial → validação" com as fronteiras de confiança.
2. Aplique STRIDE em três setas do DFD e escreva uma mitigação para cada.
3. Priorize 5 ameaças com a matriz probabilidade × impacto e escolha mitigar/eliminar/transferir/aceitar.
4. Escreva o ADR de um risco **aceito** (com dono, justificativa e data de revisão).
5. Planeje uma sessão de 90 minutos para um sistema seu: quem convida e quais artefatos entrega?

## Para memorizar

- Quatro perguntas: **construindo? errar? fazer? bom trabalho?**
- **Tudo que cruza fronteira de confiança é não confiável** até validar.
- STRIDE: **S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**oS, **E**levation.
- Quatro respostas ao risco: **mitigar, eliminar, transferir, aceitar (registrado)**.
- Zero Trust = **verificar sempre, menor privilégio, assumir violação**.

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, as fronteiras prováveis são: **app mobile (internet) → API**, **API → sistema comercial existente**, **upload/download de arquivos CAD**, **integração com transportadoras** e, se houver, **máquinas e coletores do chão de fábrica** (OPS-15). Ameaças típicas: vendedor acessando clientes de outra carteira ou **vazando propostas e comissões** (I), **adulteração de um projeto liberado** depois da validação (T, com risco de produzir a peça errada), alguém negando uma aprovação (R), e **indisponibilidade na fábrica** (D). Um primeiro threat model deve cobrir o **handoff validação → PCP**, onde erro vira produção errada. Valide com negócio e TI quais ativos são mais valiosos (projetos, preços, comissões) e quem acessa o quê.

Próximo: SIS-25 · Identidade e segredos (OAuth2/OIDC, Keycloak, Vault)
