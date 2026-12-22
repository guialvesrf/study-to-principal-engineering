# SIS-25 · Identidade e segredos: OAuth2, OIDC, Keycloak e Vault

> **Resumo:** dois problemas aparentemente separados formam a base da segurança de um sistema: **quem é você e o que pode fazer** (identidade e autorização) e **onde ficam as chaves do castelo** (segredos). Este estudo mostra OAuth2 e OIDC de forma prática, como validar um JWT, o que o **Keycloak** entrega, e como o **HashiCorp Vault** gerencia segredos estáticos e **dinâmicos**. Fecha com a pergunta de Staff: "isso vale o custo para o nosso time, ou um serviço gerenciado resolve?"

**Tempo estimado:** 3h30 · **Pré-requisito:** SIS-10 (introdução) e SIS-24 (threat modeling). Versões e telas das ferramentas mudam: confirme na documentação oficial.

## Glossário

| Termo | Em português claro |
|---|---|
| **OAuth2** | Protocolo de **autorização delegada**: dar acesso a um recurso sem entregar a senha |
| **OIDC** | OpenID Connect: camada sobre OAuth2 que acrescenta **identidade** (quem logou) |
| **Resource owner** | Dono do dado (o usuário) |
| **Client** | Aplicação que pede acesso (app, site, serviço) |
| **Authorization server** | Quem autentica e emite tokens (ex.: Keycloak) |
| **Resource server** | API que protege os recursos e valida tokens |
| **Access token** | Credencial de curta duração para chamar a API |
| **ID token** | Token OIDC que descreve o usuário autenticado |
| **Refresh token** | Credencial para obter novos access tokens |
| **Scope / claim** | Permissão pedida / afirmação dentro do token (ex.: `email`, `roles`) |
| **PKCE** | Proteção do fluxo *authorization code* para apps públicos |
| **JWT / JWKS** | Token assinado / conjunto de chaves públicas para validá-lo |
| **Realm (Keycloak)** | "Inquilino": espaço isolado com usuários, clients e papéis |
| **Segredo** | Senha, token, chave de API, certificado |
| **Segredo dinâmico** | Credencial **criada sob demanda**, com prazo, para cada cliente |
| **Lease** | Prazo de validade de um segredo emitido |
| **RBAC / ABAC / ReBAC** | Permissão por papel / por atributos / por relação |

## Parte A · Identidade e autorização

## 1. OAuth2 e OIDC sem mistério

**Analogia do manobrista (valet):** você entrega ao manobrista uma **chave que só liga o carro por 1 hora e não abre o porta-malas** (o *access token* com escopo e prazo), em vez da chave mestra (a sua senha).

| | O que resolve | Pergunta que responde |
|---|---|---|
| **OAuth2** | Autorização: o app pode acessar este recurso? | "O que este token permite?" |
| **OIDC** | Autenticação: quem é o usuário? | "Quem fez login?" |

### 1.1 Papéis

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as App (client)
    participant A as Authorization Server (Keycloak)
    participant R as API (resource server)
    U->>C: Clica em "Entrar"
    C->>A: Redireciona para login (code_challenge PKCE)
    U->>A: Autentica (senha + MFA)
    A->>C: Devolve authorization code
    C->>A: Troca code + code_verifier por tokens
    A->>C: access token + ID token (+ refresh token)
    C->>R: Chama API com Authorization: Bearer <access token>
    R->>R: Valida assinatura, exp, aud, iss, scopes
    R->>C: Resposta
```

### 1.2 Fluxos (grant types): qual usar

| Fluxo | Quando usar | Observação |
|---|---|---|
| **Authorization Code + PKCE** | Web, SPA e **app mobile** com usuário | Padrão atual recomendado |
| **Client Credentials** | **Serviço para serviço**, sem usuário | O client é a identidade |
| **Device Code** | Dispositivos sem teclado (TV, coletor) | Usuário aprova em outro aparelho |
| **Refresh Token** | Renovar sessão sem novo login | Rotacione e revogue |
| ~~Implicit~~ | **Evitar** | Token exposto na URL; substituído por code + PKCE |
| ~~Password (ROPC)~~ | **Evitar** | App vê a senha do usuário |

## 2. JWT na prática

Um JWT tem três partes: **cabeçalho**, **payload (claims)** e **assinatura**. Ele é **assinado, não secreto**: qualquer um lê o payload. Nunca ponha dado sensível nele.

### 2.1 O que a API **deve** validar

| Verificação | Por quê |
|---|---|
| **Assinatura** (com a chave pública do JWKS) | Garante que o emissor é legítimo e nada foi alterado |
| **`exp`** (expiração) | Rejeita token vencido |
| **`iss`** (emissor) | Aceita só o seu servidor de identidade |
| **`aud`** (audiência) | O token foi emitido **para esta API** |
| **`nbf`/`iat`** | Janelas de tempo |
| **Algoritmo permitido** | Bloqueia ataque `alg: none` ou troca de algoritmo |
| **Scopes/roles** | Autorização para a operação pedida |

```ts
// auth.ts: valida o JWT do Keycloak na API usando a biblioteca "jose".
import { createRemoteJWKSet, jwtVerify } from "jose";

// Endereços vêm do ambiente; nunca fixos no código.
const ISSUER   = process.env.OIDC_ISSUER!;        // ex.: https://sso.empresa.exemplo/realms/interno
const AUDIENCE = process.env.OIDC_AUDIENCE!;      // identificador desta API
// JWKS: chaves públicas do servidor; a biblioteca faz cache e rotação.
const jwks = createRemoteJWKSet(new URL(`${ISSUER}/protocol/openid-connect/certs`));

export async function autenticar(cabecalhoAuthorization?: string) {
  const token = cabecalhoAuthorization?.startsWith("Bearer ")
    ? cabecalhoAuthorization.slice(7) : null;
  if (!token) throw new ErroNaoAutenticado();

  // Verifica assinatura, expiração, emissor e audiência de uma vez.
  const { payload } = await jwtVerify(token, jwks, {
    issuer: ISSUER,
    audience: AUDIENCE,
    algorithms: ["RS256"],                         // só o algoritmo esperado
  });

  return {
    usuarioId: payload.sub as string,
    papeis: (payload as any).realm_access?.roles ?? [], // claim de papéis do Keycloak
  };
}

// Autorização é SEMPRE no servidor, por operação e por objeto (SIS-24, T7).
export function exigirPapel(papeis: string[], necessario: string) {
  if (!papeis.includes(necessario)) throw new ErroProibido();
}
```

### 2.2 Riscos comuns com JWT

- **Token longo demais:** use access tokens curtos (minutos) + refresh rotativo.
- **Guardar token em local acessível a scripts** (XSS): prefira cookies `HttpOnly` + `SameSite` em web, e armazenamento seguro do SO no mobile.
- **Revogação:** JWT já emitido vale até expirar; para revogar rápido, use expiração curta, lista de revogação ou introspecção.
- **Confiar em claims sem validar `aud`/`iss`.**
- **Colocar dados sensíveis no payload.**

### 2.3 Sessão × token

| | Sessão no servidor (cookie) | Token (JWT) |
|---|---|---|
| Estado | No servidor | No cliente (stateless) |
| Revogação | Imediata | Difícil até expirar |
| Escala | Precisa de armazenamento compartilhado | Natural |
| Uso típico | Web tradicional | APIs, mobile, microsserviços |

Ambos são válidos; o que importa é entender o trade-off (SIS-01).

## 3. SSO (login único)

Um **provedor de identidade** central autentica uma vez; vários sistemas confiam nele. Benefícios: menos senhas, **MFA em um só lugar**, desligamento de usuário em um ponto, auditoria central. Custo: o provedor de identidade vira **componente crítico** (disponibilidade e segurança dele são requisitos de todos).

## 4. Keycloak

**Keycloak** é um servidor de identidade de código aberto que implementa OAuth2, OIDC e SAML.

### 4.1 Conceitos

| Conceito | Significado | Exemplo |
|---|---|---|
| **Realm** | Espaço isolado de usuários, papéis e clients | `interno` (colaboradores), `clientes` |
| **Client** | Aplicação registrada | `app-vendedores`, `api-pedidos` |
| **Roles** | Papéis (por realm ou por client) | `vendedor`, `engenharia`, `pcp` |
| **Groups** | Agrupamentos que herdam papéis | `Comercial-Sul` |
| **Identity brokering** | Login por outro IdP (Google, Entra ID) | Colaboradores entram com a conta corporativa |
| **User federation** | Ler usuários de LDAP/Active Directory | Usar o AD já existente |
| **MFA** | TOTP, WebAuthn | Exigir para papéis sensíveis |
| **Mappers** | Definem quais claims entram no token | Incluir `roles` e `departamento` |

### 4.2 Configuração conceitual (passo a passo)

1. Crie o **realm** `interno`.
2. Registre o client `app-vendedores` como **público**, fluxo *code + PKCE*, com URIs de redirecionamento exatas.
3. Registre o client `api-pedidos` como **resource server** (valida tokens; audiência).
4. Crie **roles** (`vendedor`, `gerente-comercial`) e **grupos**; associe usuários.
5. Ative **MFA** para papéis administrativos e políticas de senha/bloqueio.
6. Configure **federação** com AD/LDAP, se houver.
7. Exporte a configuração do realm (JSON) e **versione sem segredos** (IaC de identidade).

### 4.3 Autorização no Keycloak e fora dele

| Modelo | Como funciona | Quando |
|---|---|---|
| **RBAC** | Papéis ("vendedor") decidem | Maioria dos sistemas internos |
| **ABAC** | Atributos (setor, região, horário) decidem | Regras contextuais (vendedor só vê clientes da sua carteira) |
| **ReBAC** | Relação (dono, membro de) decide | Compartilhamento granular (ex.: Google Drive) |
| **Policy-based** | Regras externas (OPA, OPS-17) | Políticas complexas, auditáveis, centralizadas |

O Keycloak oferece *authorization services* para políticas finas. **Regra prática:** papéis grossos no token (RBAC) + **regras de negócio por objeto na aplicação** ("este pedido é da sua carteira?").

### 4.4 Alternativas gerenciadas: como decidir

| Critério | Keycloak (autogerenciado) | Serviço gerenciado (Auth0, Cognito, Entra ID, etc.) |
|---|---|---|
| Controle e personalização | Alto | Médio |
| Quem opera (HA, upgrades, patches) | **Você** | O provedor |
| Custo | Infra + pessoas | Licença/uso (pode escalar com usuários) |
| Dados residem | Onde você decidir | Região/termos do provedor (validar LGPD) |
| Lock-in | Baixo (padrões abertos) | Médio |
| Velocidade para começar | Média | Alta |

> Se já existe **Active Directory/Entra ID** na empresa, avalie usá-lo como provedor antes de adicionar outro sistema de identidade.

## 5. Service-to-service

| Mecanismo | Como | Uso |
|---|---|---|
| **Client Credentials** (OAuth2) | O serviço obtém token com seu `client_id` e segredo/certificado | Chamadas autenticadas entre serviços |
| **mTLS** | Ambos apresentam certificados | Cifra + identidade de serviço (SIS-24, malha de serviços) |
| **Tokens de identidade da plataforma** | Cloud/Kubernetes emitem identidade ao workload | Evita segredo fixo (preferível) |

**Princípio:** serviço também é identidade, com **menor privilégio** e credencial **rotativa**.

## Parte B · Segredos

## 6. O problema dos segredos

**Analogia do molho de chaves:** se todas as chaves ficam penduradas na porta, quem entra leva tudo. Segredo em repositório, imagem ou `.env` versionado é a chave pendurada na porta.

| Anti-padrão | Risco |
|---|---|
| Senha no código ou no Git (inclusive histórico) | Vazamento permanente |
| `.env` copiado por chat/e-mail | Propagação sem controle |
| Mesma credencial em todos os ambientes | Um vazamento compromete tudo |
| Credencial sem prazo e sem dono | Nunca é rotacionada |
| Segredo em log ou mensagem de erro | Vazamento por observabilidade |

> Se um segredo foi exposto: **trate como comprometido, revogue e troque** (não basta apagar do Git).

## 7. HashiCorp Vault

### 7.1 Segredos estáticos × dinâmicos

| | Estático | Dinâmico |
|---|---|---|
| O que é | Valor guardado e lido (ex.: chave de API de terceiro) | Credencial **gerada sob demanda**, com validade |
| Exemplo | Token do provedor de pagamento | Usuário de banco temporário por instância |
| Vantagem | Simples; central; auditado | **Vazamento tem prazo curto**; cada cliente tem credencial própria; rastreabilidade |
| Atenção | Rotação manual ou agendada | Aplicação precisa renovar/reconectar |

### 7.2 Conceitos

| Conceito | Significado |
|---|---|
| **Secrets engines** | Módulos que guardam/geram segredos: **KV** (chave-valor), **Database** (credenciais dinâmicas), **PKI** (certificados), AWS, etc. |
| **Auth methods** | Como o cliente prova quem é ao Vault: **AppRole**, **Kubernetes**, JWT/OIDC, cloud IAM |
| **Policies** | Regras de caminho e capacidade (`read`, `create`...) com **menor privilégio** |
| **Lease** | Prazo de um segredo dinâmico; renovável ou revogável |
| **Seal/Unseal** | O Vault inicia "selado"; precisa ser "aberto" por chaves (ou *auto-unseal* via KMS da nuvem) |
| **Audit devices** | Log de **toda** operação |

### 7.3 Exemplos (placeholders; sem token no código)

```bash
# Endereço do Vault e autenticação vêm do ambiente/identidade da plataforma.
# NUNCA escreva token em script versionado. Em produção a aplicação usa
# um auth method (Kubernetes/AppRole) e recebe um token curto automaticamente.
export VAULT_ADDR="https://vault.interno.exemplo:8200"

# 1) Segredo estático (KV v2)
vault kv put secrets/pagamentos/provedor chave_api="<valor-vem-do-operador>"
vault kv get -field=chave_api secrets/pagamentos/provedor

# 2) Política de menor privilégio: o serviço só LÊ o próprio caminho
cat > pagamentos.hcl <<'EOF'
path "secrets/data/pagamentos/*" { capabilities = ["read"] }
path "database/creds/pagamentos-leitura-escrita" { capabilities = ["read"] }
EOF
vault policy write pagamentos pagamentos.hcl

# 3) Credencial dinâmica de banco: cada leitura gera um usuário novo com validade
vault read database/creds/pagamentos-leitura-escrita
# Retorna username/password temporários e um lease_id; ao expirar, o Vault remove o usuário.
```

```ts
// Leitura de segredo no serviço (conceito): o token do Vault vem da identidade da plataforma
// (ex.: login Kubernetes), não do código. Endereço pela variável de ambiente.
const resposta = await fetch(`${process.env.VAULT_ADDR}/v1/secrets/data/pagamentos/provedor`, {
  headers: { "X-Vault-Token": await obterTokenViaAuthMethod() }, // token curto, nunca fixo
});
const { data } = await resposta.json();
const chaveApi = data.data.chave_api;       // usar em memória; nunca logar
```

### 7.4 Rotação, auditoria e operação

| Tema | Boa prática |
|---|---|
| **Rotação** | Prefira dinâmico; para estático, agende rotação e teste a troca sem downtime |
| **Auditoria** | Ative audit devices; envie logs a local imutável; alerte em acessos anormais |
| **Alta disponibilidade** | Cluster com armazenamento integrado ou externo; teste *failover* |
| **Backup** | Snapshots do armazenamento; **teste de restauração** (OPS-14) |
| **Auto-unseal** | Via KMS da nuvem para evitar intervenção manual |
| **Quem opera** | Vault é infraestrutura crítica: **sem o Vault, as aplicações podem não subir** |

### 7.5 Alternativas

| Opção | Quando considerar |
|---|---|
| **AWS Secrets Manager / Parameter Store** (ou equivalente de outra nuvem) | Já está na AWS; rotação nativa para alguns bancos; menos operação |
| **SOPS (+ KMS/age)** | Segredos **cifrados no Git** para GitOps (OPS-19) em times pequenos |
| **Kubernetes Secrets** | Apenas base64 por padrão: **habilite cifragem em repouso** e restrinja RBAC; combine com **External Secrets** para buscar de um cofre real |
| **External Secrets Operator** | Sincroniza segredos do cofre (Vault/Secrets Manager) para o cluster |

## 8. Decisão: quando Vault e Keycloak valem o custo

| Pergunta | Se "não", prefira serviço gerenciado |
|---|---|
| Há **time** para operar um componente crítico 24h (HA, upgrade, backup)? | |
| Você precisa de **segredos dinâmicos**, PKI interna ou multi-nuvem/on-premises? | |
| O requisito de **residência/controle** de dados impede o SaaS? | |
| O custo por usuário/uso do serviço gerenciado supera o custo de operar? | |
| Já existe AD/Entra ID ou cofre da nuvem que resolve? | |

**Regra para time pequeno:** comece com o **cofre da sua nuvem** (ou SOPS) e o **provedor de identidade que a empresa já tem**. Adote Keycloak/Vault quando um requisito concreto (on-premises, segredos dinâmicos, federação complexa, custo por usuário) justificar, e registre em **ADR** (SIS-03).

## Erros comuns

- Implementar login/senha **na unha** em vez de usar um provedor padrão.
- Validar só a assinatura do JWT e esquecer `aud`, `iss` e `exp`.
- Autorização apenas no front-end.
- Usar fluxo *implicit* ou *password*.
- Access tokens de longa duração e sem refresh rotativo.
- Segredos em repositório, imagem Docker, variáveis impressas em log.
- Mesmo segredo em dev, homologação e produção.
- Vault sem plano de HA, backup e unseal; ou sem política de menor privilégio.
- Adotar Keycloak/Vault sem quem opere.

## Exercícios

1. Desenhe o diagrama de sequência do login do **app de vendedores** com code + PKCE e a chamada à API de pedidos.
2. Liste, para a sua API, as seis validações do JWT e escreva um teste para um token com `aud` errado.
3. Defina papéis e atributos para "vendedor só vê clientes da sua carteira": RBAC, ABAC ou ambos? Onde cada regra é aplicada?
4. Escreva a política do Vault (HCL) para um serviço que só lê um segredo e obtém credencial de banco dinâmica.
5. Monte a matriz de decisão **Keycloak × serviço gerenciado × AD existente** para o seu cenário e escreva um ADR.

## Para memorizar

- **OAuth2** = autorização; **OIDC** = identidade. Use **code + PKCE**; evite implicit/password.
- JWT é **assinado, não secreto**: valide **assinatura, exp, iss, aud, algoritmo**.
- Autorização por **papel + regra de negócio por objeto**, sempre no servidor.
- Segredo no código/Git = **comprometido**: revogue e troque.
- **Dinâmico > estático**; **menor privilégio**; **auditoria**; rotação.
- Time pequeno: **gerenciado primeiro**; autogerenciado quando houver requisito e quem opere.

## Aplicação ao cenário industrial (hipótese)

Para comercial → engenharia 2D/3D → PCP → logística/expedição, um **único login corporativo (SSO)** evitaria senhas separadas em cada sistema e permitiria desligar acessos em um ponto. Se a empresa já usa Active Directory/Entra ID ou conta Google corporativa, é o primeiro candidato a provedor de identidade, antes de subir Keycloak. Papéis prováveis: `vendedor`, `gerente-comercial`, `engenharia`, `pcp`, `logistica`, `admin`, com ABAC para "só vê a própria carteira". O **sistema comercial existente** pode ter autenticação própria: avalie integrá-lo via ACL/SSO sem reescrevê-lo (SIS-28). Segredos (chaves de transportadora, banco, storage de CAD) devem ir para um cofre, com credencial por ambiente. Valide: quem opera hoje a identidade, se há AD, e se o chão de fábrica precisa de login offline (OPS-15).

Próximo: SIS-26 · Privacy by Design e LGPD no projeto
