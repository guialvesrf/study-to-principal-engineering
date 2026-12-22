# SIS-04 · Estilos arquiteturais

> **Resumo:** estilo arquitetural é o **formato geral** do sistema: como as partes são agrupadas, implantadas e conversam. Não existe o "melhor": cada estilo troca simplicidade por flexibilidade, ou desempenho por isolamento. Este estudo apresenta 9 estilos, quando cada um serve e uma tabela comparativa para você escolher com argumento.

**Tempo estimado:** 2h30 · **Pré-requisito:** SIS-01 e SIS-02 (características e como medi-las).

## Glossário

| Termo | Em português claro |
|---|---|
| **Estilo arquitetural** | Padrão de alto nível de organização do sistema |
| **Deploy (implantação)** | Colocar uma versão do software em funcionamento |
| **Unidade de deploy** | O "pacote" que sobe junto (1 monolito = 1 unidade; 10 serviços = 10) |
| **Acoplamento** | O quanto uma parte depende da outra |
| **Coesão** | O quanto o que está junto realmente pertence junto |
| **Síncrono / assíncrono** | Esperar a resposta × avisar e seguir em frente |
| **Quantum arquitetural** | Menor parte implantável de forma independente, com alta coesão |

## 1. Duas famílias

| Família | Ideia | Estilos |
|---|---|---|
| **Monolíticos** | Uma unidade de deploy | Camadas, monolito modular, pipeline, microkernel |
| **Distribuídos** | Várias unidades se falando pela rede | SOA, microsserviços, event-driven, serverless, space-based |

**Analogia da casa × condomínio:** monolito é uma casa (tudo sob o mesmo teto, fácil de circular, difícil de reformar uma parte sem afetar o resto). Distribuído é um condomínio de casas (cada uma independente, mas agora você precisa de portaria, ruas e combinados).

## 2. Monolito em camadas

**Ideia:** apresentação → negócio → dados, uma unidade só.

- **Serve:** CRUD, sistemas internos, MVP, time pequeno.
- **Ganhos:** simples de desenvolver, testar e operar; transação única no banco.
- **Custos:** escala só "tudo junto"; com o tempo vira um "bolo" (camadas viram um emaranhado).
- **Exemplo:** cadastro de clientes e comissões de um sistema comercial interno.

## 3. Monolito modular

**Ideia:** uma unidade de deploy, mas **módulos com fronteiras rígidas** (cada módulo expõe uma interface; ninguém acessa as tabelas de outro).

- **Serve:** sistemas de médio porte com vários contextos de negócio e time pequeno/médio.
- **Ganhos:** simplicidade operacional do monolito + organização para futura extração de serviços.
- **Custos:** exige **disciplina** (fronteiras não impostas pelo compilador viram vazamento).
- **Exemplo:** ERP interno com módulos Comercial, Engenharia, PCP e Logística no mesmo deploy, cada um com seu esquema de dados.

```ts
// Fronteira do módulo: só o "index" é público; o resto é interno.
// modulos/pcp/index.ts
export interface PcpApi {
  liberarOrdem(pedidoId: string): Promise<{ ordemId: string }>;
}
export { criarPcp } from "./interno/fabrica"; // implementação escondida
// Outros módulos importam APENAS de "modulos/pcp", nunca de "modulos/pcp/interno/*".
```

## 4. Arquitetura em pipeline (pipes and filters)

**Ideia:** dados passam por **etapas encadeadas** (filtros), cada uma transforma e entrega à próxima.

- **Serve:** ETL, processamento de arquivos, geração de relatórios, validação em estágios.
- **Ganhos:** etapas simples, reaproveitáveis e testáveis isoladamente.
- **Custos:** não serve para interação em tempo real com muitas ramificações; erro no meio exige reprocesso.
- **Exemplo:** importar projetos de engenharia: *ler arquivo → validar → extrair lista de materiais → gravar*.

## 5. Microkernel (plug-ins)

**Ideia:** um **núcleo** pequeno + **plug-ins** que adicionam recursos.

- **Serve:** produtos extensíveis, regras variáveis por cliente (ex.: cálculos de comissão por regra).
- **Ganhos:** extensibilidade, isolamento de variações.
- **Custos:** contrato do plug-in difícil de acertar; versão do núcleo × plug-ins.
- **Exemplo:** motor de regras de comissão com um plug-in por tipo de vendedor ou região.

## 6. SOA (Service-Oriented Architecture)

**Ideia:** serviços **grandes e reutilizáveis** de negócio, comunicando via barramento (ESB) com forte governança central.

- **Serve:** grandes empresas integrando sistemas legados heterogêneos.
- **Ganhos:** reuso, integração padronizada.
- **Custos:** barramento vira gargalo e ponto único de falha; governança pesada; lento para mudar.
- **Exemplo:** ERP legado + CRM + sistema fiscal integrados por um barramento corporativo.

## 7. Microsserviços

**Ideia:** muitos serviços **pequenos, independentes**, cada um dono do seu dado, implantável sozinho, em torno de um contexto de negócio.

- **Serve:** sistemas grandes, vários times autônomos, partes com necessidades de escala e ritmo de mudança muito diferentes.
- **Ganhos:** deploy independente, escala seletiva, isolamento de falhas, autonomia de times, liberdade tecnológica.
- **Custos:** **complexidade distribuída** (rede, consistência, observabilidade, versões), custo operacional alto, transações entre serviços difíceis. Ver SIS-05.
- **Exemplo:** fintech com serviços de Contas, Transferências, Antifraude, Notificações e Extrato.

## 8. Orientada a eventos (event-driven)

**Ideia:** componentes **publicam eventos** ("OrdemLiberada") e outros **reagem**, sem se conhecerem diretamente (via fila ou broker).

- **Serve:** fluxos assíncronos, integração desacoplada, picos de carga, auditoria por eventos.
- **Ganhos:** baixo acoplamento, absorve picos (fila), fácil adicionar novos consumidores.
- **Custos:** fluxo difícil de enxergar e depurar; consistência eventual; idempotência obrigatória; ordem de mensagens.
- **Exemplo:** `PedidoAprovado` → Engenharia valida → `ProjetoValidado` → PCP programa → `OrdemLiberada` → Expedição prepara.

```ts
// Evento publicado: fatos no passado, com dados suficientes para o consumidor.
type OrdemLiberada = {
  tipo: "OrdemLiberada";
  idEvento: string;        // para idempotência no consumidor
  ordemId: string;
  pedidoId: string;
  liberadaEm: string;      // ISO 8601
};
```

## 9. Serverless (funções sob demanda)

**Ideia:** você entrega **funções**; o provedor cuida de servidores, escala e cobra por execução.

- **Serve:** cargas esporádicas, webhooks, processamento de arquivo, automações, picos imprevisíveis.
- **Ganhos:** zero gestão de servidor, escala automática, paga pelo uso.
- **Custos:** *cold start* (latência inicial), limites de tempo/memória, dependência do provedor (*lock-in*), difícil depurar e testar localmente, custo imprevisível em alto volume constante.
- **Exemplo:** função que converte um PDF enviado ao storage em miniatura, ou webhook que recebe confirmação de pagamento.

## 10. Space-based (baseada em espaço / grade de dados)

**Ideia:** dados e processamento ficam em **memória distribuída** replicada em várias unidades, removendo o banco como gargalo.

- **Serve:** picos extremos e imprevisíveis (venda de ingressos, leilões, trading).
- **Ganhos:** escalabilidade elástica altíssima.
- **Custos:** complexidade grande, consistência difícil, custo e curva de aprendizado altos.
- **Exemplo:** plataforma de leilão online com milhares de lances por segundo.

## 11. Tabela comparativa (nota de 1 = fraco a 5 = forte)

Notas de **referência didática**, não verdade absoluta. Ajuste ao seu contexto.

| Característica | Camadas | Monolito modular | Pipeline | Microkernel | SOA | Microsserviços | Event-driven | Serverless | Space-based |
|---|---|---|---|---|---|---|---|---|---|
| Simplicidade | 5 | 4 | 4 | 4 | 2 | 1 | 2 | 3 | 1 |
| Custo inicial baixo | 5 | 4 | 4 | 4 | 2 | 1 | 2 | 4 | 1 |
| Deploy independente | 1 | 1 | 2 | 2 | 3 | 5 | 4 | 5 | 3 |
| Escalabilidade | 1 | 2 | 3 | 1 | 3 | 5 | 5 | 5 | 5 |
| Tolerância a falhas | 1 | 2 | 3 | 2 | 3 | 4 | 4 | 4 | 4 |
| Testabilidade | 3 | 4 | 5 | 4 | 2 | 3 | 2 | 2 | 1 |
| Evolutividade | 1 | 3 | 4 | 5 | 3 | 5 | 5 | 4 | 3 |
| Desempenho local | 4 | 4 | 3 | 4 | 2 | 2 | 3 | 2 | 5 |
| Consistência forte | 5 | 5 | 3 | 5 | 3 | 1 | 1 | 2 | 1 |

> Leia a tabela pelos **seus drivers** (SIS-02), não pela soma. Se seu driver é "consistência forte", microsserviços perdem pontos que importam mais que os ganhos de escala.

## 12. Como escolher (fluxo rápido)

1. Quais são os 3 a 5 *drivers*? (SIS-02)
2. Tamanho do time e número de times? (1 time pequeno raramente precisa de distribuído)
3. Necessidade real de deploy/escala independentes?
4. Precisa de consistência forte entre os dados?
5. Há capacidade operacional (observabilidade, plantão, CI/CD) para um distribuído?
6. Comece pelo **mais simples que atende aos drivers** e registre o gatilho de evolução em ADR (SIS-03).

**Combinação é normal:** monolito modular como base, uma função serverless para webhook, uma fila (event-driven) entre dois módulos. Estilo "puro" é raro.

## Erros comuns

| Erro | Efeito |
|---|---|
| Escolher microsserviços por moda | Custo operacional sem benefício; "monolito distribuído" |
| Chamar de modular um monolito sem fronteiras | Vira bolo de lama |
| Event-driven sem idempotência | Duplicidade (ex.: pedido processado 2×) |
| Serverless para carga constante e alta | Custo maior que servidor dedicado |
| Ignorar o time | Arquitetura que o time não consegue operar |
| Decidir pelo "melhor em teoria" | Ignora drivers e restrições reais |

## Exercícios

1. Para um **sistema de comissões** com regras diferentes por região, qual estilo você usaria e por quê (microkernel, camadas ou outro)?
2. Classifique em estilo: (a) importação noturna de arquivos de engenharia; (b) webhook de pagamento; (c) ERP interno com 4 módulos e 6 devs.
3. Explique por que "monolito distribuído" é o pior dos dois mundos.
4. Monte sua versão da tabela da seção 11 com apenas 3 estilos e os pesos dos seus drivers.
5. Descreva um fluxo orientado a eventos de 4 passos em uma **medtech** (do agendamento à cobrança).

## Para memorizar

- Duas famílias: **monolíticos** (1 deploy) e **distribuídos** (vários).
- Monolito modular é o ponto de partida mais sensato para a maioria dos sistemas internos.
- Distribuir compra autonomia e escala; cobra complexidade, consistência e operação.
- O estilo vem dos **drivers**, do **time** e da **capacidade de operar**.

Próximo: SIS-05
