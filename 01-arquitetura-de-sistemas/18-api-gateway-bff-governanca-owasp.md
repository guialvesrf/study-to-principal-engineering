# SIS-18 · API Gateway, BFF, governança de APIs e OWASP API Top 10

> **Resumo:** quando há várias APIs e vários consumidores (web, mobile, parceiros), é preciso **uma porta de entrada**, **adaptações por canal** e **regras de governança**. Este estudo cobre o API Gateway (roteamento, autenticação, rate limiting), o padrão BFF, padrões de composição e o ciclo de vida das APIs. Termina com o **OWASP API Security Top 10** e um checklist de revisão.

**Tempo estimado:** 3h · **Pré-requisito:** SIS-07 e SIS-17.

## Glossário

| Termo | Em português claro |
|---|---|
| **API Gateway** | Porta de entrada única: roteia, autentica, limita e observa as chamadas |
| **Rate limiting** | Limitar quantas chamadas um cliente pode fazer num período |
| **BFF** (Backend for Frontend) | Backend feito sob medida para **um tipo de cliente** (ex.: app mobile) |
| **API composition / aggregator** | Componente que chama vários serviços e junta o resultado |
| **ACL** | Camada que traduz o modelo de outro sistema (COD-01) |
| **Catálogo de APIs** | Lista oficial das APIs: dono, versão, contrato, status |
| **Deprecação** | Aviso de que uma versão/rota será desligada em data definida |
| **BOLA** | Acesso indevido a objeto de **outro** usuário (falha de autorização) |
| **OWASP API Top 10** | Lista das falhas de segurança mais comuns em APIs |

## 1. API Gateway

**Analogia da portaria do prédio:** todo visitante passa pela portaria, que **identifica**, **limita** e **encaminha** ao apartamento certo. Os moradores (serviços) não precisam repetir esse trabalho.

```mermaid
flowchart LR
    APP[App mobile] --> GW[API Gateway]
    WEB[Web interna] --> GW
    PAR[Parceiro] --> GW
    GW -->|/pedidos| S1[Serviço Pedidos]
    GW -->|/clientes| S2[Serviço Clientes]
    GW -->|/expedicao| S3[Serviço Logística]
```

### O que o gateway faz (e o que NÃO deve fazer)

| Responsabilidade | Detalhe |
|---|---|
| **Roteamento** | `/pedidos` → serviço de pedidos; versões lado a lado |
| **Autenticação** | Valida token (JWT/OIDC, SIS-25) antes de chegar ao serviço |
| **Rate limiting e quotas** | Protege contra abuso e picos |
| **Cache** | Respostas de leitura frequentes |
| **Transformação** | Ajustes simples de cabeçalho/formato |
| **Observabilidade** | Logs, métricas e `traceId` na entrada (OPS-11) |
| **TLS e WAF** | Termina HTTPS, filtra ataques comuns |
| ❌ **Regra de negócio** | **Não!** Vira um monolito escondido |
| ❌ **Autorização fina por objeto** | Quem decide é o **serviço dono** do dado |

### Opções (conceitos e critérios, sem preços)

| Opção | Perfil | Quando considerar |
|---|---|---|
| **Kong** (open source/enterprise) | Gateway programável por plugins, autohospedável | Quer controle, roda em Kubernetes ou VM (OPS-06) |
| **AWS API Gateway** | Gerenciado, integra com Lambda/IAM/Cognito | Já está na AWS e quer menos operação (SIS-21) |
| **Proxy reverso** (Nginx, Envoy, Traefik) | Leve; funções básicas | Poucas APIs, necessidade simples |
| **Service mesh** | Segurança e tráfego **entre** serviços | Muitos serviços em Kubernetes; não substitui o gateway de borda |

**Critérios de escolha:** onde roda (nuvem/local), autenticação suportada, limites e custo operacional, extensibilidade (plugins), observabilidade, **lock-in** (OPS-02) e quem opera. Registre em ADR (SIS-03).

## 2. Rate limiting: algoritmos

| Algoritmo | Ideia | Comportamento |
|---|---|---|
| **Janela fixa** | Conta chamadas por minuto "cheio" | Simples; permite **rajada dupla** na virada da janela |
| **Janela deslizante** | Conta nos últimos N segundos | Mais justo; um pouco mais caro |
| **Token bucket** | Balde que enche a X fichas/s; cada chamada gasta uma | Permite **rajadas** curtas, taxa média controlada |
| **Leaky bucket** | Fila que "vaza" a taxa constante | Suaviza a saída (bom para proteger o provedor) |

```ts
// Token bucket em memória: capacidade máxima e reposição contínua de fichas.
// ponto de atenção: em produção com várias instâncias, use contador compartilhado (ex.: Redis).
export class TokenBucket {
  private fichas: number;
  private ultimo = Date.now();

  constructor(private capacidade: number, private fichasPorSegundo: number) {
    this.fichas = capacidade;
  }

  tentar(): boolean {
    const agora = Date.now();
    const decorrido = (agora - this.ultimo) / 1000;
    this.ultimo = agora;
    // repõe fichas proporcionalmente ao tempo, sem passar da capacidade
    this.fichas = Math.min(this.capacidade, this.fichas + decorrido * this.fichasPorSegundo);
    if (this.fichas < 1) return false;   // sem ficha: responder 429
    this.fichas -= 1;
    return true;
  }
}

// uso: um balde por chave de API (ou por usuário)
const baldes = new Map<string, TokenBucket>();
export function permitir(chaveApi: string): boolean {
  if (!baldes.has(chaveApi)) baldes.set(chaveApi, new TokenBucket(20, 5)); // 20 de rajada, 5/s média
  return baldes.get(chaveApi)!.tentar();
}
// ao negar: HTTP 429 + cabeçalho Retry-After
```

**Boas práticas:** limite **por cliente** (não só global); cabeçalhos `Retry-After`; limites **diferentes** para rotas caras (relatórios) e baratas; limite também em **login** (força bruta).

## 3. BFF (Backend for Frontend)

**Problema:** o app mobile quer **pouco dado** e poucas chamadas (rede ruim, bateria); a web interna quer **telas completas**; um parceiro quer um contrato estável. Uma única API "serve todos mal".

| Sem BFF | Com BFF |
|---|---|
| App faz 6 chamadas para montar uma tela | O BFF faz as 6 e devolve **1 resposta** enxuta |
| Regras de tela vazam para os serviços | Ficam no BFF do canal |
| Mudança na tela exige mudar serviço de domínio | Muda só o BFF |

**Quando usar:** canais com necessidades **bem diferentes** e time dono de cada canal. **Quando NÃO:** um único cliente, ou time pequeno que ainda não sente a dor (um BFF só = mais um componente para operar).

### Exemplo: vendedor em campo × web interna

| Característica | BFF Mobile (vendedores) | BFF Web (back-office) |
|---|---|---|
| Payload | Compacto, campos mínimos | Completo, tabelas |
| Rede | Instável, **offline-first** (OPS-15) | Estável |
| Operações | Lote de pedidos pendentes para sincronizar | Telas administrativas |
| Idempotência | `Idempotency-Key` obrigatória (SIS-17) | Importante, mas menos crítica |

```ts
// BFF Mobile: agrega 3 serviços em 1 resposta enxuta para a tela "Resumo do cliente".
// Chamadas em paralelo, com timeout e fallback (padrões de SIS-16).
export async function resumoCliente(id: string) {
  const [cli, ped, fin] = await Promise.allSettled([
    clientes.obter(id),            // dado essencial
    pedidos.ultimos(id, 5),        // dado secundário
    financeiro.situacao(id),       // dado secundário
  ]);

  if (cli.status === "rejected") throw new Error("Cliente indisponível"); // sem o essencial, falha

  return {
    nome: cli.value.nome,
    ultimosPedidos: ped.status === "fulfilled" ? ped.value : [],     // degradação graciosa
    situacaoFinanceira: fin.status === "fulfilled" ? fin.value : "INDISPONIVEL",
  };
}
```

## 4. Padrões de integração (resumo)

| Padrão | O que faz | Cuidado |
|---|---|---|
| **API composition / aggregator** | Junta respostas de vários serviços | Latência = a do mais lento; use paralelismo e timeouts |
| **Anticorruption layer** | Traduz o modelo de um legado/terceiro para o seu (COD-01) | Mantenha o mapeamento testado |
| **Gateway de integração** | Um adaptador por sistema externo | Cada um com circuit breaker (SIS-16) |
| **Strangler Fig** | Roteia aos poucos do legado para o novo (SIS-15) | Gateway decide qual lado atende |
| **Webhook com assinatura** | Parceiro avisa evento | Valide assinatura e trate repetição |

## 5. Governança de APIs

**Analogia da biblioteca:** sem catálogo, ninguém acha o livro, existem três edições do mesmo e ninguém sabe qual é a atual.

| Prática | O que garante |
|---|---|
| **Catálogo de APIs** | Lista com dono, contrato, versão, ambiente, consumidores |
| **Padrões de design** | Nomes, erros, paginação, autenticação iguais em toda a empresa (SIS-17) |
| **Linter no CI** | Regras aplicadas automaticamente (Spectral) |
| **Dono por API** | Alguém responde por qualidade, segurança e prazos |
| **Ciclo de vida** | Rascunho → Beta → Estável → Deprecada → Desligada |
| **Inventário de versões e hosts** | Nada "esquecido" no ar (veja API9 abaixo) |

### Deprecação segura (passo a passo)

1. **Anuncie** com data (ex.: desligamento em 30/06/2027) no portal e por e-mail aos consumidores.
2. Adicione cabeçalhos `Deprecation` e `Sunset` nas respostas.
3. **Meça** quem ainda usa (logs por cliente).
4. Contate os consumidores restantes.
5. Desligue **primeiro em homologação**, depois em produção; mantenha rollback.

### Versionamento seguro

- Nova versão **convive** com a antiga por prazo definido.
- Correções de segurança vão para **todas** as versões ativas.
- Não mantenha versões antigas "para sempre": cada uma é superfície de ataque.

## 6. OWASP API Security Top 10

> Lista da edição **2023** (verifique a edição vigente em owasp.org antes de usar em auditoria). Para visão geral de segurança, ver SIS-10 e SIS-24.

| # | Risco | Explicação | Exemplo conceitual de ataque | Mitigação |
|---|---|---|---|---|
| **API1** | **Broken Object Level Authorization (BOLA)** | A API não verifica se o objeto pertence ao usuário | Trocar `/pedidos/123` por `/pedidos/124` e ver pedido alheio | Checar **dono do objeto** em toda consulta; IDs não previsíveis (UUID) ajudam, mas **não substituem** a checagem |
| **API2** | **Broken Authentication** | Login/token fraco ou mal validado | Força bruta; token sem expiração; aceitar `alg: none` | MFA, limite de tentativas, validar assinatura/`exp`/`aud` do token, OIDC (SIS-25) |
| **API3** | **Broken Object Property Level Authorization** | Expõe ou aceita **propriedades** que o usuário não deveria | Enviar `"perfil":"admin"` no corpo (mass assignment); resposta traz `salarioCentavos` | **Lista permitida** de campos de entrada e saída; DTOs separados do modelo do banco |
| **API4** | **Unrestricted Resource Consumption** | Sem limites de recurso | Pedir `?limite=1000000`; subir arquivo de 50 GB; milhares de chamadas | Rate limit, limite de página/tamanho/tempo, quotas, timeouts |
| **API5** | **Broken Function Level Authorization** | Usuário comum acessa função de admin | Chamar `DELETE /usuarios/9` ou `/admin/relatorios` sendo comum | Autorização **por função** negada por padrão; testes por perfil |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Fluxo de negócio abusado em massa | Robô compra todo o estoque; cria milhares de contas para ganhar bônus | Limites por fluxo, detecção de automação, CAPTCHA/verificação adicional |
| **API7** | **Server-Side Request Forgery (SSRF)** | A API busca uma URL fornecida pelo usuário | Informar `http://169.254.169.254/...` para ler metadados da nuvem | Lista de destinos permitidos, bloquear IPs internos, sem seguir redirecionamentos cegamente |
| **API8** | **Security Misconfiguration** | Padrões inseguros e erros de configuração | CORS aberto `*`; debug ligado; cabeçalhos faltando; erro mostra stack trace | Configuração endurecida e **como código** (OPS-08), revisão automatizada, mensagens genéricas |
| **API9** | **Improper Inventory Management** | APIs/versões esquecidas e sem proteção | `/v1/` antiga sem autenticação; ambiente de teste exposto | Catálogo e inventário de hosts/versões; desligar o que não é usado |
| **API10** | **Unsafe Consumption of APIs** | Confiar demais em **APIs de terceiros** | Provedor comprometido devolve dado malicioso que vira SQL/HTML | Validar e sanear **toda** resposta externa; timeouts; TLS; não seguir redirecionamentos |

```ts
// Mitigação de API1 (BOLA): sempre filtrar pelo DONO, nunca só pelo id.
// Consulta parametrizada; usuarioId vem do TOKEN validado, não da requisição.
const r = await db.query(
  "SELECT id, status, total_centavos FROM pedidos WHERE id = $1 AND cliente_id = $2",
  [req.params.id, req.usuario.clienteId],
);
if (r.rowCount === 0) return res.status(404).end(); // 404, não revela se existe para outro

// Mitigação de API3 (mass assignment): copiar só campos permitidos.
const PERMITIDOS = ["clienteId", "itens"] as const;
const dados = Object.fromEntries(PERMITIDOS.map((k) => [k, req.body[k]]));
```

## 7. Checklist de revisão de API

| Área | Verificação |
|---|---|
| **Contrato** | OpenAPI válido, exemplos, erros em `problem+json` (SIS-17) |
| **AuthN/AuthZ** | Token validado; autorização por **objeto**, **propriedade** e **função** |
| **Limites** | Rate limit, tamanho de página/corpo, timeouts |
| **Dados** | Resposta sem campos sensíveis desnecessários (LGPD, SIS-26) |
| **Erros** | Sem stack trace/SQL; mensagens genéricas |
| **Idempotência** | `Idempotency-Key` em operações que criam/alteram |
| **Observabilidade** | `traceId`, métricas de latência e erro (OPS-13) |
| **Versão/ciclo de vida** | Versão, dono, política de deprecação |
| **Terceiros** | Respostas externas validadas; segredos em cofre (SIS-25) |
| **Inventário** | Registrada no catálogo; sem versões esquecidas |

## Erros comuns

| Erro | Efeito |
|---|---|
| Regra de negócio dentro do gateway | Monolito oculto, difícil de testar |
| Autorizar só no gateway | Serviços ficam vulneráveis a chamadas diretas |
| BFF para cada tela | Explosão de componentes |
| Rate limit só global | Um cliente abusivo derruba os demais |
| IDs sequenciais + sem checagem de dono | BOLA clássico |
| Versões antigas "esquecidas" no ar | Superfície de ataque (API9) |

## Exercícios

1. Desenhe (Mermaid) um gateway com 3 serviços e um BFF mobile. Marque onde ficam autenticação, rate limit e autorização por objeto.
2. Implemente um limite de **5 tentativas de login por minuto por IP** usando o `TokenBucket` e diga por que, com várias instâncias, ele precisa de armazenamento compartilhado.
3. Para `GET /pedidos/{id}`, escreva a consulta segura contra **BOLA** e um teste que tenta acessar pedido de outro cliente.
4. Liste 3 campos que **nunca** devem ser aceitos do corpo de `PATCH /usuarios/{id}` (mass assignment).
5. Escreva o plano de deprecação da `v1` de uma API, com datas e comunicação.

## Para memorizar

- Gateway = **portaria** (roteia, autentica, limita, observa); **sem regra de negócio**.
- Rate limiting: **token bucket** permite rajada; **leaky bucket** suaviza.
- BFF só quando **canais diferentes** pedem respostas diferentes.
- Governança = catálogo, padrões, linter, dono e ciclo de vida.
- OWASP API: **autorização por objeto (API1)** e por propriedade/função são as falhas mais caras.

## Aplicação ao cenário industrial (hipótese)

Hipótese: um **gateway simples** (proxy reverso ou Kong) na frente do monolito modular e da integração com o comercial existente, com autenticação única e rate limit por usuário. O **app de vendedores** ganha um **BFF mobile** apenas se a API do monólito entregar respostas grandes demais para rede móvel; caso contrário, comece sem BFF. Telas do chão de fábrica (PCP) e do comercial têm perfis distintos, então a **autorização por função e por objeto** (API1, API5) é obrigatória: vendedor vê só seus clientes; PCP vê ordens, não comissões. Inventariar também as APIs de transportadora e nota fiscal (API9, API10). A validar: se o comercial atual tem gateway/autenticação próprios e quantos consumidores externos existem.

Próximo: SIS-19 · Event-Driven Architecture: Kafka, RabbitMQ, DLQ e idempotência
