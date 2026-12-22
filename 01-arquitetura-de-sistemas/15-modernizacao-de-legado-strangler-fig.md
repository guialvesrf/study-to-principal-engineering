# SIS-15 · Modernização de legado: Strangler Fig e roadmap técnico

> **Resumo:** quase nunca vale reescrever um sistema legado do zero ("big bang"). O caminho seguro é **substituir por fatias**, mantendo o sistema antigo funcionando enquanto o novo cresce ao redor dele, o padrão **Strangler Fig**. Este estudo mostra as estratégias de modernização, como fatiar guiado por DDD, como tratar os dados e como montar um roadmap.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-05 e COD-01 (DDD estratégico).

## Glossário

| Termo | Em português claro |
|---|---|
| **Sistema legado** | Sistema antigo que ainda sustenta o negócio (não é "feio", é "valioso e difícil de mudar") |
| **Strangler Fig (figueira-estranguladora)** | Substituir aos poucos: o novo cresce em volta do antigo até substituí-lo |
| **Fachada / proxy** | Ponto de entrada que decide se a chamada vai para o antigo ou o novo |
| **Branch by Abstraction** | Introduzir uma abstração no código para trocar a implementação gradualmente |
| **ACL (camada anticorrupção)** | Tradutor que impede o modelo antigo de contaminar o novo (COD-01) |
| **Dual write** | Gravar nos dois sistemas ao mesmo tempo |
| **CDC** | Captura de mudanças do banco antigo para alimentar o novo |
| **Leitura sombra (shadow read)** | O novo lê em paralelo e compara com o antigo, sem afetar o usuário |
| **Big bang** | Trocar tudo em uma data só (alto risco) |

## 1. Por que não reescrever do zero

**Analogia do avião em voo:** trocar o motor de um avião em pleno voo, uma peça por vez, é difícil, mas o avião continua voando. Reescrever do zero é construir outro avião ao lado e torcer para que fique pronto antes de o primeiro cair.

| Problema do big bang | Consequência |
|---|---|
| O legado **continua mudando** durante a reescrita | O alvo se move |
| Regras escondidas no código antigo não documentadas | O novo "esquece" casos reais |
| Nada entrega valor até o fim | Patrocínio acaba antes |
| Troca única, rollback difícil | Risco concentrado |

## 2. Os 6 Rs da modernização

| Estratégia | O que faz | Esforço | Quando usar |
|---|---|---|---|
| **Rehost** (lift-and-shift) | Mover como está para outro servidor/nuvem | Baixo | Sair de hardware obsoleto rápido |
| **Replatform** | Pequenos ajustes ao mover (ex.: banco gerenciado) | Baixo-médio | Ganhar operação sem mexer na lógica |
| **Refactor / Rearchitect** | Reestruturar o código/arquitetura | Médio-alto | Regra valiosa, estrutura ruim |
| **Rebuild** | Reescrever mantendo o requisito | Alto | Tecnologia sem saída, regra bem entendida |
| **Replace** | Trocar por produto pronto (SaaS/ERP) | Variável | Subdomínio genérico (GES-03) |
| **Retire** | Desligar | Baixo | Ninguém usa mais |

> Também se fala em um 7º R, **Retain** (manter como está). Às vezes é a decisão correta.

**Decisão por parte:** cada módulo pode ter um R diferente. Ex.: o *core* é Refactor, o cadastro de e-mails é Replace, o relatório que ninguém abre é Retire.

## 3. Strangler Fig passo a passo

```mermaid
flowchart LR
    U["Usuários e sistemas"] --> F["Fachada / proxy"]
    F -->|"rota migrada"| N["Sistema novo"]
    F -->|"rota ainda no legado"| L["Sistema legado"]
    N -->|"ACL"| L
```

1. **Coloque uma fachada** na frente do legado (proxy/gateway). No início, repassa tudo.
2. **Escolha a primeira fatia** pequena, de valor e baixo risco.
3. **Construa a fatia nova** com seu modelo limpo.
4. **Direcione o tráfego** daquela rota para o novo (gradual, com flag).
5. **Compare** resultados (leitura sombra) antes de virar de vez.
6. **Desligue a funcionalidade antiga** quando estável.
7. **Repita** com a próxima fatia, até o legado sumir (ou virar um pedaço pequeno aceitável).

### Fachada com roteamento gradual (TypeScript)

```ts
// Decide se a chamada vai para o novo módulo ou para o legado.
// O percentual vem de configuração (feature flag), nunca fixo no código.
type Rota = "novo" | "legado";

export function escolherRota(pedidoId: string, percentualNovo: number): Rota {
  // Hash estável: o mesmo pedido sempre cai no mesmo lado (evita ida e volta)
  let hash = 0;
  for (const c of pedidoId) hash = (hash * 31 + c.charCodeAt(0)) % 100;
  return hash < percentualNovo ? "novo" : "legado";
}

export async function consultarPedido(
  pedidoId: string,
  cfg: { percentualNovo: number },
  clientes: { novo: (id: string) => Promise<unknown>; legado: (id: string) => Promise<unknown> },
) {
  const rota = escolherRota(pedidoId, cfg.percentualNovo);
  return clientes[rota](pedidoId);
}
// Rollback = colocar percentualNovo em 0, sem novo deploy.
```

## 4. Branch by Abstraction (quando não dá para colocar proxy)

Útil para **dentro** do mesmo código.

1. Crie uma **interface** na frente da parte antiga.
2. Faça o código existente usar a interface (a implementação continua a antiga).
3. Escreva a **implementação nova** atrás da mesma interface.
4. Troque por configuração, gradualmente.
5. Remova a implementação antiga e, se quiser, a interface.

```ts
// A porta fica estável; a implementação muda por trás.
export interface CalculadoraDeFrete {
  calcular(pedidoId: string): Promise<number>; // centavos
}
// FreteLegado chama a rotina antiga; FreteNovo usa o módulo novo.
// A escolha é feita no ponto de montagem, por configuração.
```

## 5. Camada anticorrupção (ACL)

O legado tem nomes e regras próprias (`CLI_COD`, `STATUS = 3`). A ACL **traduz** para o seu modelo, e o novo código nunca vê os termos antigos.

```ts
// ACL: tradução do registro do legado para o conceito do novo domínio.
type RegistroLegado = { PED_NUM: string; STATUS: number; VLR_TOT: string };

export function paraPedido(r: RegistroLegado): Pedido {
  const status = r.STATUS === 3 ? "APROVADO" : r.STATUS === 9 ? "CANCELADO" : "ABERTO";
  // VLR_TOT vem como "1234.56": converte para centavos inteiros
  const centavos = Math.round(parseFloat(r.VLR_TOT) * 100);
  return new Pedido(r.PED_NUM, status, centavos);
}
```

## 6. Dados na migração (a parte difícil)

| Técnica | Como funciona | Cuidado |
|---|---|---|
| **Banco compartilhado temporário** | Novo e legado usam o mesmo banco por um tempo | Acoplamento oculto; fase **curta** |
| **Dual write** | Aplicação grava nos dois | Risco de divergência se um falhar |
| **CDC / replicação** | Mudanças do legado alimentam o novo (ou o contrário) | Latência; mapeamento de esquema |
| **Leitura sombra** | Novo lê em paralelo e compara | Não afeta o usuário; revela diferenças |
| **Migração em lote + corte** | Copia o histórico, depois corta | Janela de manutenção |
| **Evento como ponte** | Legado publica eventos (outbox, SIS-20) | Exige alterar o legado |

**Regra:** defina **quem é a fonte da verdade** de cada dado em cada fase. Dois "donos" do mesmo dado é a fonte número 1 de bug de migração.

### Consulta de reconciliação (SQL parametrizado)

```sql
-- Compara pedidos que o legado e o novo discordam no mesmo período (parâmetros $1 e $2)
SELECT l.numero, l.valor_centavos AS valor_legado, n.valor_centavos AS valor_novo
FROM pedidos_legado l
JOIN pedidos_novo n ON n.numero = l.numero
WHERE l.data_pedido BETWEEN $1 AND $2
  AND l.valor_centavos <> n.valor_centavos;
```

## 7. Decomposição guiada por DDD (COD-01)

1. Rode um **Event Storming** do fluxo atual (COD-06).
2. Identifique **bounded contexts** candidatos.
3. Classifique em **core, supporting, generic** (COD-01).
4. Mapeie **dependências** entre contextos e dados.
5. Escolha as fatias nos contextos com **fronteira clara e dado próprio**.

## 8. Como escolher a ordem das fatias

| Critério | Prefira começar por... |
|---|---|
| Risco | Fatias de baixo risco para aprender |
| Valor | Fatias que entregam benefício visível |
| Acoplamento | Fatias com **poucas** dependências |
| Dados | Fatias com dado **próprio** (não compartilhado) |
| Mudança | Partes que **mais mudam** (pagam o investimento) |
| Dor | Partes que mais causam incidente |

Evite começar pelo **centro mais acoplado** (ex.: o motor de cálculo que todo mundo usa). Comece pelas **bordas**.

## 9. Medir progresso

| Métrica | O que mostra |
|---|---|
| % de rotas/tráfego no novo | Avanço do strangler |
| Nº de tabelas/regras migradas | Avanço dos dados |
| Divergências na leitura sombra | Qualidade da migração |
| Incidentes por módulo (antes × depois) | Benefício real |
| Lead time para mudar uma regra | Ganho de evolução |
| Custo de operar o legado | Argumento de negócio |

## 10. Roadmap técnico por horizontes

| Horizonte | Foco | Exemplos |
|---|---|---|
| **H0 · Estabilizar (0-3 meses)** | Reduzir risco, ganhar visibilidade | Backup testado, observabilidade, testes de caracterização |
| **H1 · Isolar (3-9 meses)** | Criar fachada e ACL, primeira fatia | Proxy, primeiro módulo migrado |
| **H2 · Migrar (9-24 meses)** | Fatias sucessivas, dados | Core migrando, leitura sombra |
| **H3 · Aposentar (24+ meses)** | Desligar o legado | Retire, arquivamento de dados |

**Testes de caracterização:** antes de mexer, escreva testes que **registram o comportamento atual** (mesmo errado). Eles protegem a migração.

## 11. Riscos e rollback

| Risco | Mitigação |
|---|---|
| Regra escondida esquecida | Leitura sombra e testes de caracterização |
| Dados divergentes | Fonte da verdade definida; reconciliação automática |
| Equipe dividida entre dois sistemas | Plano de desligamento com data |
| Fatia migrada piora o desempenho | Teste de carga antes de subir percentual |
| Patrocínio acaba | Entregar valor a cada fatia |

**Rollback:** o percentual da fachada volta a 0. Por isso a **migração reversível por fatia** é a grande vantagem do strangler.

## 12. Quando NÃO modernizar

- O sistema **funciona, muda pouco** e custa pouco (considere **Retain**).
- O custo da migração supera o benefício em 3-5 anos (GES-03, TCO).
- Não há quem conheça as regras e nem como validá-las.
- Existe produto pronto que cobre o subdomínio (**Replace**).
- O legado será aposentado em breve (**Retire**).

## 13. Erros comuns

| Erro | Efeito |
|---|---|
| Reescrever tudo "porque está feio" | Risco alto, sem valor entregue |
| Dois donos para o mesmo dado | Divergência permanente |
| Deixar a fase de banco compartilhado virar definitiva | Acoplamento oculto |
| Sem data para desligar o legado | Fica rodando para sempre, o custo dobra |
| Migrar sem testes de caracterização | Perde regras |
| Começar pelo núcleo mais acoplado | Fatia grande demais |

## Exercícios

1. Para um sistema legado de **faturamento** de medtech, classifique 5 módulos com um dos 6 Rs e justifique.
2. Desenhe (Mermaid) um strangler para trocar o módulo de **cálculo de tarifas** de uma fintech, com fachada e rollback.
3. Escreva a ACL que traduz `{ COD_CLI, SIT }` do legado para `{ clienteId, situacao }`.
4. Defina a **fonte da verdade** de cada dado em 3 fases (antes, durante e depois da migração) para o cadastro de clientes.
5. Monte um roadmap H0-H3 para um sistema que você conhece, com métricas por fase.

## Para memorizar

- **Fatie, não reescreva.** Strangler Fig = novo cresce em volta do antigo.
- Fachada + flag = migração **gradual e reversível**.
- ACL protege o modelo novo; **um dono por dado** em cada fase.
- Comece pelas **bordas**; meça progresso; marque **data para desligar** o legado.
- Nem tudo precisa ser modernizado: **Retain, Replace e Retire** são respostas válidas.

## Aplicação ao cenário industrial (hipótese)

Hipótese a validar: o sistema comercial com comissão já está pronto e funciona.

- **R recomendado (hipótese):** **Retain + integrar** o comercial; não reescrever. O novo módulo de validação/engenharia/PCP/logística nasce **ao redor**, falando com ele por **ACL** (SIS-07).
- **Fachada:** se houver telas ou planilhas antigas do PCP/expedição, use o strangler para migrá-las por rota, começando pela expedição (menos acoplada).
- **Dados:** cadastro de clientes com **dono único** (definir qual sistema); pedidos sincronizados por eventos com outbox.
- **Leitura sombra:** o novo PCP calcula em paralelo ao processo atual (planilha/sistema) e compara por algumas semanas.
- **Roadmap:** H0 = backup e observabilidade; H1 = fachada e primeira fatia; H2 = engenharia e PCP; H3 = aposentar planilhas.

Próximo: SIS-16 · Microsserviços na prática
