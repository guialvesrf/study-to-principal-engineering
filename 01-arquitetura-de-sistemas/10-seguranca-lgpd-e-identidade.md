# SIS-10 · Segurança, LGPD e identidade na arquitetura

> **Resumo:** segurança não é uma camada colocada no fim, é uma **característica de arquitetura** (ver SIS-01): precisa ser priorizada, medida e custa trade-offs. Aqui você aprende a pensar como arquiteto: **quem pode fazer o quê** (identidade), **o que pode dar errado** (ameaças), **como proteger os dados** e **o que a LGPD muda no desenho**.

**Tempo estimado:** 2h30 · **Pré-requisito:** nenhum (ajuda ter lido SIS-01).

> **Aviso:** este material é educativo. Requisitos legais (LGPD e normas setoriais) devem ser validados com o setor jurídico/compliance e com o encarregado de dados (DPO) da empresa.

## Glossário

| Termo | Em português claro |
|---|---|
| **Autenticação (AuthN)** | Provar **quem você é** (login) |
| **Autorização (AuthZ)** | Definir **o que você pode fazer** (permissões) |
| **SSO** | Login único: entra uma vez e acessa vários sistemas |
| **OAuth2** | Protocolo de **autorização delegada** (dar acesso sem dar a senha) |
| **OIDC (OpenID Connect)** | Camada sobre o OAuth2 que adiciona **identidade** (quem é o usuário) |
| **JWT** | Token assinado que carrega informações do usuário |
| **RBAC** | Permissão por **papel** (ex.: "analista") |
| **ABAC** | Permissão por **atributos** (ex.: "do mesmo setor e em horário comercial") |
| **Menor privilégio** | Cada pessoa/sistema recebe **só** o acesso de que precisa |
| **Cofre de segredos** | Serviço que guarda senhas, tokens e chaves com controle e auditoria |
| **Dado pessoal** | Informação que identifica ou pode identificar uma pessoa |
| **Dado sensível** | Categoria de maior risco (saúde, biometria, origem racial etc.) |
| **Titular** | A pessoa a quem os dados se referem |
| **DPO / Encarregado** | Pessoa que responde pela proteção de dados na empresa |

## 1. Segurança como característica de arquitetura

**Analogia do prédio:** segurança não é só "colocar câmera depois da obra". É decidir na planta: onde ficam as portas, quem tem a chave de cada sala, onde guardar o cofre.

| Decisão | Ganha | Custa (trade-off) |
|---|---|---|
| Exigir MFA em toda ação | Muito mais segurança | Atrito para o usuário |
| Criptografar tudo em repouso | Proteção em vazamento de disco | Pequeno custo de desempenho e de gestão de chaves |
| Separar rede em zonas | Menor área de ataque | Mais complexidade operacional |
| Trilha de auditoria imutável | Rastreabilidade | Armazenamento e custo |

Como em SIS-02, **dê uma medida**: "100% das ações administrativas com trilha de auditoria", "0 segredos em repositório", "rotação de chaves a cada 90 dias".

## 2. Modelagem de ameaças (STRIDE)

Antes de construir, pergunte: **"o que pode dar errado aqui?"** O STRIDE é um roteiro com 6 tipos de ameaça:

| Letra | Ameaça | Pergunta | Exemplo fintech | Defesa típica |
|---|---|---|---|---|
| **S** | *Spoofing* (falsificar identidade) | Alguém pode se passar por outro? | Usar token de outro cliente | Autenticação forte, MFA |
| **T** | *Tampering* (adulterar) | Dá para alterar dados em trânsito/repouso? | Mudar o valor da transferência | Assinatura, TLS, validação |
| **R** | *Repudiation* (negar autoria) | Alguém pode negar que fez? | "Eu não aprovei esse Pix" | Trilha de auditoria assinada |
| **I** | *Information disclosure* (vazar) | Dado vai para quem não deve? | Extrato de outro cliente | Autorização, criptografia, mascaramento |
| **D** | *Denial of service* (derrubar) | Dá para tirar do ar? | Flood de requisições | Rate limit, filas, escala |
| **E** | *Elevation of privilege* (ganhar poder) | Usuário comum vira admin? | Alterar `papel=admin` na requisição | Autorização no servidor, menor privilégio |

### Como aplicar em 30 minutos

1. Desenhe o **C2** (ver SIS-09).
2. Marque as **fronteiras de confiança** (internet → API, API → banco, sistema → terceiro).
3. Para cada seta que cruza uma fronteira, passe pelas 6 letras do STRIDE.
4. Liste ameaças, **priorize por impacto × probabilidade** e registre as mitigações (viram requisitos e ADRs).

## 3. Menor privilégio (a regra mais barata e mais eficaz)

- Usuários, serviços e pipelines recebem **o mínimo** necessário.
- O serviço de relatórios **lê**; só o serviço de transferências **escreve** saldos.
- Contas de banco **separadas por serviço** (nunca uma conta "dona de tudo").
- Acesso temporário e com prazo para operações sensíveis.

## 4. Autenticação × autorização

| | Autenticação | Autorização |
|---|---|---|
| Pergunta | Quem é você? | O que você pode fazer? |
| Quando | No login | **A cada requisição** |
| Falha típica | Senha fraca, sem MFA | "Funciona se eu mudar o ID na URL" |

> **Regra de ouro:** a autorização é **sempre verificada no servidor**, para cada recurso. Esconder um botão na tela não é segurança.

```ts
// Erro clássico (IDOR): confia no ID enviado pelo cliente.
// RUIM: qualquer usuário autenticado lê qualquer prontuário
app.get("/prontuarios/:id", async (req, res) => {
  res.json(await repo.buscar(req.params.id));
});

// BOM: confere se o usuário logado tem direito àquele recurso
app.get("/prontuarios/:id", async (req, res) => {
  const prontuario = await repo.buscar(req.params.id);
  if (!prontuario || !podeLer(req.usuario, prontuario)) {
    return res.status(404).end(); // 404 evita revelar que o recurso existe
  }
  res.json(prontuario);
});
```

## 5. SSO, OAuth2 e OIDC (sem mistério)

**Analogia do hotel:** você faz **check-in uma vez** na recepção (provedor de identidade) e recebe um **cartão** (token). Cada porta (sistema) só confere o cartão, sem pedir seu documento de novo.

| Peça | Papel |
|---|---|
| **Provedor de identidade (IdP)** | Quem autentica (ex.: Keycloak, Entra ID, Auth0, Cognito) |
| **Aplicação cliente** | O sistema que quer saber quem é o usuário |
| **Servidor de recursos** | A API que protege os dados |
| **Token de acesso** | "Cartão" de curta duração para chamar APIs |
| **ID token (OIDC)** | Diz **quem** é o usuário |

Fluxo mais usado em apps web/mobile: **Authorization Code com PKCE** (o usuário faz login no IdP, a aplicação recebe um código e o troca por tokens).

**Decisão de arquitetura:** com **vários sistemas internos** (comercial, engenharia, PCP, logística), use **um IdP central com SSO**. Evita N cadastros de usuário e N senhas, e centraliza desligamento de quem sai da empresa.

> **Regra:** não escreva seu próprio sistema de login se um IdP pronto resolve (subdomínio genérico, ver COD-01).

## 6. JWT e sessões (conceito)

| | Sessão no servidor | JWT (token assinado) |
|---|---|---|
| Onde fica o estado | No servidor (ou cache) | No próprio token |
| Revogar na hora | **Fácil** | Difícil (precisa de lista de bloqueio ou expiração curta) |
| Escala entre serviços | Precisa de armazenamento compartilhado | **Fácil**: qualquer serviço valida a assinatura |
| Tamanho da requisição | Pequeno | Maior |

Boas práticas para JWT:
- **Expiração curta** (minutos) + *refresh token* de vida maior.
- Valide **assinatura, emissor, público e validade**.
- **Não coloque** dado sensível no corpo (ele é só *codificado*, qualquer um lê).
- Guarde com segurança no cliente (cookie `HttpOnly` e `Secure` costuma ser melhor que `localStorage`).

## 7. RBAC × ABAC

| | RBAC (papel) | ABAC (atributos) |
|---|---|---|
| Ideia | "Quem tem o papel X pode Y" | "Pode Y se [atributos] cumprem a regra" |
| Simples de entender | **Sim** | Menos |
| Granularidade | Média | **Alta** |
| Exemplo | `vendedor` vê pedidos | Vendedor vê **apenas pedidos da própria carteira** |
| Risco | Explosão de papéis | Regras difíceis de auditar |

```ts
// Combinação comum: RBAC para o grosso, ABAC para o refinamento.
function podeVerPedido(usuario: Usuario, pedido: Pedido): boolean {
  if (usuario.papeis.includes("gerente_comercial")) return true;           // RBAC
  if (usuario.papeis.includes("vendedor")) {
    return pedido.carteiraId === usuario.carteiraId;                       // ABAC
  }
  return false; // negar por padrão
}
```

**Princípio:** **negue por padrão**; permita explicitamente.

## 8. Segredos

| Prática | Detalhe |
|---|---|
| **Nunca no código nem no repositório** | Nem "temporariamente", nem em arquivo de exemplo com valor real |
| **Variáveis de ambiente** | Mínimo aceitável para começar |
| **Cofre de segredos** | Ideal (ex.: Vault, gerenciadores da nuvem). Dá auditoria, rotação e acesso por identidade |
| **Rotação** | Trocar periodicamente e **imediatamente** em caso de suspeita |
| **Escopo mínimo** | Uma chave por serviço, com permissões mínimas |
| **Varredura** | Ferramentas que detectam segredo em commit (ex.: gitleaks) no CI |

```ts
// Segredo vem do ambiente; se faltar, o serviço NÃO sobe (falha cedo).
const chaveProvedor = process.env.PROVEDOR_API_KEY;
if (!chaveProvedor) throw new Error("PROVEDOR_API_KEY não configurada");
```

> Se um segredo foi parar num repositório, **considere-o vazado**: revogue e gere outro. Apagar o commit não basta.

## 9. Criptografia em trânsito e em repouso

| | Em trânsito | Em repouso |
|---|---|---|
| Protege contra | Interceptação na rede | Furto de disco, backup ou snapshot |
| Como | **TLS** em tudo (inclusive entre serviços internos sensíveis) | Criptografia de disco/banco/objeto (gerenciada pela nuvem) |
| Atenção | Certificados vencidos derrubam serviços | **Gestão das chaves** (quem acessa, rotação) |

Para campos muito sensíveis (ex.: dado clínico), considere **criptografia no nível do campo**, com chave separada do banco.

**Senhas:** nunca guarde em texto puro nem com hash simples; use algoritmos próprios para senha (Argon2, bcrypt, scrypt). Idealmente nem guarde: use o IdP.

## 10. Auditoria e trilha

Perguntas que a trilha precisa responder: **quem, o quê, quando, de onde, em qual recurso e com qual resultado**.

```ts
// Registro de auditoria: sem dado sensível no texto, só referências.
type EventoAuditoria = {
  quando: string;        // ISO 8601
  usuarioId: string;     // referência, não nome/documento
  acao: "LEU_PRONTUARIO" | "EMITIU_PRESCRICAO" | "APROVOU_TRANSFERENCIA";
  recursoId: string;
  resultado: "PERMITIDO" | "NEGADO";
  origem: string;        // IP ou identificador do cliente
};
```

Boas práticas: **append-only** (não se edita), retenção definida, acesso restrito, sincronização de relógio. Leituras de dado sensível também entram na trilha (não só escritas).

## 11. OWASP Top 10 (resumo para arquitetos)

Lista dos riscos mais comuns em aplicações web (consulte a versão atual em owasp.org).

| Risco | Em uma frase | Defesa de arquitetura |
|---|---|---|
| **Controle de acesso quebrado** | Usuário acessa o que não devia | Autorização no servidor, negar por padrão |
| **Falhas criptográficas** | Dado exposto por cripto fraca ou ausente | TLS, cripto em repouso, gestão de chaves |
| **Injeção** (SQL, comando) | Entrada vira código | **Consultas parametrizadas**, validação |
| **Design inseguro** | Falta de modelagem de ameaças | STRIDE no desenho |
| **Configuração incorreta** | Padrões inseguros, portas abertas | Infra como código, revisão, *hardening* |
| **Componentes vulneráveis** | Biblioteca com falha conhecida | Varredura de dependências no CI |
| **Falhas de identificação e autenticação** | Login fraco, sem MFA | IdP, MFA, limite de tentativas |
| **Falhas de integridade** | Atualização/pipeline sem verificação | Assinatura, CI/CD protegido |
| **Falhas de log e monitoramento** | Ataque passa despercebido | Auditoria e alertas |
| **SSRF** | Servidor é induzido a chamar destinos internos | Lista de destinos permitidos, rede segmentada |

```ts
// Injeção: SEMPRE parametrize. Nunca concatene entrada do usuário no SQL.
const { rows } = await pool.query(
  "SELECT id, status FROM pedidos WHERE cliente_id = $1 AND status = $2",
  [clienteId, status],
);
```

## 12. Multi-tenant (vários clientes/unidades no mesmo sistema)

Pergunta central: **como garantir que o cliente A nunca veja dados do cliente B?**

| Modelo | Como | Isolamento | Custo |
|---|---|---|---|
| **Banco por tenant** | Um banco para cada | **Maior** | Maior |
| **Schema por tenant** | Mesmo banco, schemas separados | Alto | Médio |
| **Tabelas compartilhadas com `tenant_id`** | Toda tabela tem a coluna e todo filtro a usa | Menor (depende de disciplina) | **Menor** |

Se usar `tenant_id`, **não confie na disciplina de cada dev**: aplique no banco (ex.: *row-level security* no PostgreSQL) ou numa camada única de acesso a dados. Teste especificamente o vazamento entre tenants.

Mesmo em **sistemas internos**, o conceito vale para unidades/filiais/empresas do grupo com visão restrita.

## 13. LGPD para arquitetos

> Ponto de partida técnico. **A interpretação jurídica** (base legal, prazos, contratos) deve ser validada com o jurídico/DPO.

| Princípio | O que muda no desenho |
|---|---|
| **Minimização** | Coletar e guardar **só** o necessário. Cada campo precisa de justificativa |
| **Finalidade** | Dado coletado para um fim não serve para outro sem base adequada |
| **Base legal** | Todo tratamento precisa de uma base (ex.: execução de contrato, obrigação legal, consentimento). Quem define é o jurídico |
| **Retenção** | Defina **por quanto tempo** guardar e **como apagar/anonimizar** depois |
| **Direitos do titular** | O sistema deve conseguir **localizar, exportar, corrigir e eliminar** os dados de uma pessoa (quando aplicável) |
| **Segurança** | Medidas técnicas proporcionais ao risco (tudo que está neste estudo) |
| **Prestação de contas** | Conseguir **demonstrar** o que é feito (trilha, registro de tratamentos) |
| **Incidentes** | Ter processo para detectar e comunicar vazamentos nos prazos legais (com o DPO) |

### Decisões técnicas que ajudam

- **Mapa de dados:** liste quais sistemas guardam quais dados pessoais (isso vira insumo para o inventário de tratamentos).
- **Separar identificação de uso:** guardar `titularId` nas tabelas operacionais e os dados pessoais num **cadastro único** protegido.
- **Pseudonimização** (trocar identificador direto por código) e **anonimização** (sem como reidentificar) em ambientes de teste e análise.
- **Dados de teste fictícios**: nunca copie produção para homologação sem mascarar.
- **Logs sem dado pessoal** (ou mascarado).

### Mascaramento: exemplos

```ts
// Mascara para exibição e logs: mantém só o necessário para conferência.
export const mascararDocumento = (doc: string) =>
  doc.length < 6 ? "***" : `***.${doc.slice(3, 6)}.***-**`;      // ex.: ***.456.***-**

export const mascararEmail = (email: string) => {
  const [usuario, dominio] = email.split("@");
  return `${usuario.slice(0, 2)}***@${dominio}`;                 // ex.: jo***@exemplo.com
};
```

### Dados sensíveis (ex.: saúde)

Exigem **cuidado adicional**: acesso mais restrito, criptografia em campos, trilha de leitura, segregação de ambientes e revisão jurídica específica. Medtechs também têm normas setoriais além da LGPD (valide com compliance).

## 14. Segurança em integrações

| Cuidado | Detalhe |
|---|---|
| **Autentique o sistema chamador** | Chave de API, OAuth2 *client credentials* ou mTLS (entre serviços) |
| **Valide toda entrada externa** | Mesmo de parceiro "confiável" (use um adaptador/ACL, ver COD-01) |
| **Assine/valide webhooks** | Verifique assinatura e carimbo de tempo para evitar falsificação e repetição |
| **Idempotência** | Reenvio não pode duplicar uma operação (ver SIS-07) |
| **Limites e timeouts** | Evitam que um parceiro lento derrube você |
| **Menor privilégio** | Credencial do parceiro só acessa o que ele precisa |
| **Segredos por integração** | Rotacionáveis e revogáveis individualmente |

## 15. Zero trust básico

**Ideia:** **não confiar em algo só porque está "dentro da rede"**. Cada requisição é autenticada e autorizada, mesmo entre serviços internos.

| Prática | Significado |
|---|---|
| Identidade para tudo | Pessoas **e** serviços têm identidade verificável |
| Verificação contínua | Token válido e permissão checada a cada chamada |
| Segmentação | Rede dividida; serviço só fala com quem precisa |
| Assuma violação | Projete para limitar o dano se alguém entrar |
| Dispositivo e contexto | Acesso considera dispositivo, local e risco |

**Aplicação prática:** a VPN deixou de ser "porta mágica". Um sistema interno exposto só na rede da empresa **ainda precisa** de autenticação e autorização corretas.

## 16. Checklist de revisão de segurança de um novo sistema interno

**Identidade e acesso**
- [ ] Login via **IdP central (SSO)**, sem cadastro de senha próprio.
- [ ] **MFA** para perfis administrativos.
- [ ] Papéis definidos (RBAC) e regras de refinamento (ABAC) quando necessário.
- [ ] Autorização **no servidor**, negando por padrão.
- [ ] Processo de **desligamento** automático de quem sai.

**Dados**
- [ ] Mapeados os **dados pessoais** e sensíveis, com justificativa para cada campo.
- [ ] **Retenção** e descarte definidos.
- [ ] Criptografia **em trânsito (TLS)** e **em repouso**.
- [ ] Ambientes de teste **sem dados reais** (ou mascarados).
- [ ] Validação com **jurídico/DPO** quando há dado pessoal relevante.

**Aplicação**
- [ ] Consultas **parametrizadas**; entrada validada.
- [ ] Dependências **varridas** no CI; atualização periódica.
- [ ] Limite de requisições e *timeouts*.

**Segredos e infraestrutura**
- [ ] **Nenhum segredo** no repositório; varredura automática.
- [ ] Segredos em cofre/variáveis de ambiente, com **rotação**.
- [ ] Contas de serviço com **menor privilégio**.
- [ ] Backups **criptografados** e restauração testada (ver OPS-14).

**Observabilidade**
- [ ] **Trilha de auditoria** de ações sensíveis e leituras de dado sensível.
- [ ] Logs sem dado pessoal; alertas para comportamentos anormais.
- [ ] Plano de resposta a incidentes com responsáveis definidos.

**Integrações**
- [ ] Parceiros autenticados, webhooks validados, operações idempotentes.

## Erros comuns

| Erro | Efeito | Correção |
|---|---|---|
| "É sistema interno, não precisa de segurança" | Um acesso indevido vira acesso a tudo | Zero trust, autenticação em tudo |
| Autorização só no front-end | Qualquer um chama a API direto | Verificar no servidor |
| Cada sistema com seu próprio login | Senhas espalhadas, desligamento falho | IdP central + SSO |
| Segredo no repositório | Vazamento permanente | Cofre, rotação, varredura |
| Copiar dados de produção para teste | Vazamento de dado pessoal | Dados fictícios ou mascarados |
| JWT sem expiração curta | Token roubado vale por muito tempo | Expiração curta + refresh |
| Papel `admin` para todo mundo | Sem menor privilégio | Papéis granulares |
| Log com documento/senha/token | Dado vaza por log | Mascarar e filtrar |
| Deixar LGPD "pro fim" | Retrabalho caro | Entrar no desenho desde o início |

## Exercícios

1. Faça o **STRIDE** de um app mobile de vendedores que lista pedidos e preços de clientes. Liste ao menos uma ameaça por letra e a mitigação.
2. Num sistema de PCP e outro de logística, desenhe o fluxo de **SSO com OIDC** (quem autentica, quem recebe o token, quem valida). Use um diagrama de sequência (SIS-09).
3. Defina papéis (RBAC) e **uma regra ABAC** para um sistema de engenharia onde projetistas só editam projetos da própria equipe.
4. Pegue um sistema real seu e monte o **mapa de dados pessoais**: quais campos, onde estão, por quanto tempo e quem acessa. Leve ao jurídico/DPO.
5. Escreva a função `podeVerProntuario(usuario, prontuario)` em TypeScript com **negação por padrão** e um teste que prove que outro paciente é bloqueado.
6. Aplique o **checklist da seção 16** a um sistema interno. Quantos itens falham?

## Para memorizar

- Segurança é **característica de arquitetura**: priorize, meça, aceite trade-offs.
- **STRIDE** antes de construir; **menor privilégio** sempre; **autorização no servidor**.
- **Um IdP central com SSO** para vários sistemas internos; não crie login próprio.
- Segredos fora do código; cripto em trânsito e em repouso; trilha de auditoria.
- LGPD no desenho: **minimizar, limitar finalidade, definir retenção, permitir direitos do titular**. Valide com jurídico/DPO.
- Rede interna **não** é sinônimo de confiável.

**Próximo: SIS-11**

Próximo: SIS-11 · Prototipar decisões técnicas
