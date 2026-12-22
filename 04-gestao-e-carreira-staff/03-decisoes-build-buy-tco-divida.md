# GES-03 · Decisões: build × buy, TCO, risco e dívida técnica

> **Resumo:** boa parte das decisões de arquitetura é decisão de **dinheiro e risco**: construir, comprar ou integrar? Quanto custa de verdade em 3 a 5 anos? Que dívida vale assumir agora? Este estudo dá as ferramentas para responder com números, mesmo que aproximados, e para saber quais decisões são fáceis de desfazer.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido SIS-01).

> **Aviso:** custos, tributos, contratos de licença e questões trabalhistas ou fiscais aparecem aqui só como informação geral. Valide valores e regras com os setores financeiro, jurídico e de compras.

## Glossário

| Termo | Em português claro |
|---|---|
| **Build** | Construir internamente |
| **Buy** | Comprar uma solução pronta (SaaS, ERP, licença) |
| **Integrar / Compor** | Combinar produtos prontos com pouco código próprio |
| **TCO** | *Total Cost of Ownership*: custo total ao longo da vida (não só o preço inicial) |
| **ROI** | Retorno sobre investimento: quanto se ganha em relação ao que se gastou |
| **Payback** | Tempo para recuperar o investimento |
| **Custo de atraso** | Quanto se perde por cada mês sem a solução |
| **Dívida técnica** | Atalho que economiza agora e cobra juros depois |
| **Lock-in** | Dependência de um fornecedor, difícil de trocar |
| **Reversibilidade** | O quão fácil é voltar atrás numa decisão |

## 1. Build × Buy × Integrar

**Analogia da cozinha industrial:** você pode **construir** sua cozinha do zero, **comprar** uma franquia pronta ou **montar** com equipamentos prontos adaptados ao seu cardápio. Cada caminho muda custo, velocidade e controle.

| Opção | Quando faz sentido | Risco |
|---|---|---|
| **Build** | É o **diferencial** do negócio (core) e nada pronto atende | Custo contínuo de manutenção; dependência da equipe |
| **Buy** | Problema comum de mercado (genérico) | Lock-in; customização limitada; custo de licença crescente |
| **Integrar** | Há peças prontas boas e o diferencial está na ligação entre elas | Complexidade de integração; contratos entre sistemas |

**Regra prática (DDD estratégico, ver COD-01):**
- **Core** (diferencial) → construa ou personalize muito.
- **Apoio** (necessário) → solução simples ou comprada.
- **Genérico** (todo mundo precisa) → compre.

### Perguntas-chave

1. Isso é um **diferencial competitivo** nosso ou um problema comum?
2. Existe produto no mercado que cubra pelo menos **70-80%**? (os 20% finais costumam custar o dobro)
3. Quem vai **manter** isso daqui a 3 anos?
4. Quanto custa **sair** dessa solução (dados, contratos, retrabalho)?
5. Temos **capacidade** técnica e de tempo para construir bem?

## 2. TCO: o custo de verdade em 3 a 5 anos

O preço da licença ou das horas de desenvolvimento é só a **ponta do iceberg**.

| Categoria | Build | Buy (SaaS/licença) |
|---|---|---|
| **Aquisição** | Horas de desenvolvimento, discovery, design | Implantação, configuração, consultoria |
| **Operação** | Infraestrutura, monitoramento, suporte, plantão | Mensalidade, licenças por usuário, módulos extras |
| **Mudança** | Evolução e novas regras (horas de dev) | Customizações pagas, atualizações obrigatórias |
| **Integração** | APIs e adaptadores | Conectores, limites de API, taxas |
| **Pessoas** | Equipe para manter | Treinamento, administrador da ferramenta |
| **Risco** | Dependência de pessoas-chave | Reajuste, descontinuação, lock-in |
| **Saída** | Reescrever/migrar | Exportar dados e migrar |

### Planilha-modelo de TCO (5 anos)

| Item (R$) | Ano 1 | Ano 2 | Ano 3 | Ano 4 | Ano 5 | Total |
|---|---|---|---|---|---|---|
| Desenvolvimento / implantação | | | | | | |
| Licenças / mensalidades | | | | | | |
| Infraestrutura (nuvem/servidor) | | | | | | |
| Suporte e manutenção | | | | | | |
| Integrações | | | | | | |
| Treinamento | | | | | | |
| Evoluções e customizações | | | | | | |
| **Total por ano** | | | | | | **TCO** |

**Como usar:** preencha para cada alternativa (build, buy, integrar), com **faixas** (mínimo, provável, máximo) quando houver incerteza. Compare os totais **e** o que cada opção entrega.

**Cuidados:**
- Inclua o **custo da equipe interna** (horas × custo/hora), pois "gratuito" não existe.
- Para reajustes e moeda (contratos em dólar), use cenários conservadores.
- Impostos e regime contratual variam: confirme com o financeiro/fiscal.

## 3. ROI e payback simples

```
Ganho anual   = economia ou receita adicional por ano
Investimento  = custo inicial (build ou implantação)
Payback (meses) = Investimento ÷ (Ganho anual ÷ 12)
ROI (%)         = (Ganho total no período − Custo total) ÷ Custo total × 100
```

**Exemplo fictício (validação de pedidos comercial → engenharia):**
- Hoje: 100 pedidos/mês × 3 horas de retrabalho × R$ 80/hora = **R$ 24.000/mês**.
- Meta: reduzir 70% = **economia de R$ 16.800/mês** (R$ 201.600/ano).
- Investimento: R$ 120.000.
- **Payback ≈ 120.000 ÷ 16.800 ≈ 7 meses.**

> Sempre marque **premissas** (100 pedidos, 3 horas, 70%) e **meça no piloto**. Número sem premissa é só chute bonito.

## 4. Custo de atraso (cost of delay)

Quanto custa **cada mês** sem a solução?

| Tipo de perda | Exemplo |
|---|---|
| Retrabalho contínuo | Horas perdidas corrigindo pedidos errados |
| Receita não capturada | Vendedor sem app perde oportunidade em visita |
| Risco | Falha de processo que pode parar a linha |
| Oportunidade | Concorrente entrega prazo menor |

**Uso:** priorize o que tem **maior custo de atraso por esforço**. Um item barato e que dói todo mês costuma ganhar de um grande e "estratégico" sem urgência.

## 5. Dívida técnica

**Analogia do empréstimo:** pegar atalho é como pegar crédito. Pode ser inteligente (compra uma oportunidade) ou perigoso (juros que sufocam).

### Tipos

| Tipo | Exemplo | Intencional? |
|---|---|---|
| **Deliberada e prudente** | "Vamos lançar com monolito simples e revisar em 6 meses" | Sim |
| **Deliberada e imprudente** | "Não temos tempo para testes" | Sim (ruim) |
| **Acidental e prudente** | "Só entendemos o domínio agora, o modelo ficou errado" | Não |
| **Acidental e imprudente** | Falta de conhecimento e revisão | Não |

### Quando tomar dívida de propósito

- Validar uma hipótese rápida (MVP).
- Prazo regulatório ou comercial real.
- **Desde que** haja: registro (ADR), prazo para pagar e dono.

### Como medir

| Sinal | Como medir |
|---|---|
| Lentidão de mudança | Tempo médio para entregar uma alteração pequena |
| Bugs recorrentes | Taxa de falhas por release |
| Medo de mexer | Áreas do código que ninguém ousa tocar |
| Retrabalho | % do tempo corrigindo em vez de construir |
| Onboarding lento | Dias até o primeiro commit de um dev novo |

### Como negociar com o negócio

1. Traduza em **custo recorrente**: "cada nova regra custa 3 semanas, deveria custar 3 dias".
2. Proponha **pagamento em fatias** (ex.: 15-20% da capacidade por ciclo).
3. Vincule à **entrega de valor** ("para entregar o módulo X, precisamos resolver Y").
4. Registre em ADR e **crie gatilho de revisão**.

## 6. Matriz de decisão ponderada

Usada para comparar alternativas com critérios e pesos explícitos.

| Critério | Peso (1-5) | Build | Buy | Integrar |
|---|---|---|---|---|
| Aderência ao processo da fábrica | 5 | 5 | 3 | 4 |
| Tempo até o primeiro uso | 4 | 2 | 4 | 4 |
| TCO em 5 anos | 4 | 3 | 3 | 4 |
| Facilidade de integrar com outros sistemas | 4 | 5 | 2 | 4 |
| Risco de lock-in | 3 | 5 | 2 | 3 |
| Capacidade da equipe de manter | 3 | 2 | 4 | 3 |
| **Total ponderado** (nota × peso) | | **soma** | **soma** | **soma** |

Passos:
1. Defina critérios **antes** de olhar as opções.
2. Combine os pesos com os stakeholders.
3. Dê notas de 1 a 5 com justificativas curtas.
4. Se o resultado contrariar a intuição, **investigue**: falta um critério ou há viés.

> A matriz **organiza a conversa**, não decide sozinha. Se a diferença for pequena, é empate técnico: escolha pela reversibilidade.

## 7. Análise de riscos (probabilidade × impacto)

| Risco | Prob. (1-5) | Impacto (1-5) | Pontuação | Mitigação |
|---|---|---|---|---|
| Fornecedor aumenta preço | 3 | 3 | 9 | Contrato com teto de reajuste; plano de saída |
| Dev-chave sai | 3 | 5 | 15 | Documentação, ADRs, revezamento |
| Integração com ERP falha | 4 | 4 | 16 | Spike antecipado; fila com reprocessamento |
| Dados de clientes expostos | 2 | 5 | 10 | Controle de acesso, criptografia (validar LGPD com jurídico) |

**Pontuação = probabilidade × impacto.** Trate primeiro os maiores. Para cada risco, escolha: **evitar, reduzir, transferir (seguro/fornecedor) ou aceitar**.

## 8. Reversibilidade: portas de mão única × de duas vias

| Tipo | Característica | Exemplo | Como decidir |
|---|---|---|---|
| **Porta de duas vias** | Fácil de desfazer | Biblioteca de formulário, layout do app | Decida **rápido**, com pouca discussão |
| **Porta de mão única** | Caro ou impossível de desfazer | Banco de dados principal, fornecedor de ERP, formato de contrato entre sistemas | Decida **devagar**, com protótipo e ADR |

**Princípio:** gaste energia de decisão **proporcional ao custo de errar**. Para decisões reversíveis, errar rápido é barato; para irreversíveis, dados e protótipos valem o tempo.

Técnicas para tornar decisões mais reversíveis: camada de abstração nas integrações, exportação de dados em formato aberto, contratos curtos com cláusula de saída (validar com o jurídico), monolito modular com fronteiras claras.

## 9. Avaliação de fornecedores e ERP/SaaS

| Critério | Perguntas |
|---|---|
| **Aderência funcional** | Cobre o processo real da fábrica? O que é customizado e quanto custa? |
| **Integração** | Tem API documentada? Limites? Webhooks? Formatos abertos? |
| **Dados** | Posso exportar tudo? Em que formato? Onde ficam hospedados? |
| **Segurança e LGPD** | Certificações, controle de acesso, localização dos dados, contrato de tratamento (validar com jurídico) |
| **Disponibilidade** | SLA contratual, histórico de incidentes, suporte em horário local |
| **Custo** | Modelo de preço (usuário, módulo, volume), reajuste, taxas ocultas |
| **Roadmap** | Evolução prevista; risco de descontinuação |
| **Saída** | Como migrar? Prazo de carência? Multas? |
| **Prova** | Dá para fazer um piloto pago pequeno antes do contrato longo? |

**Dica:** peça uma **prova de conceito com seus dados reais anonimizados** (sem dados pessoais de clientes) e uma lista de **clientes de porte similar** para referência.

## 10. Exemplo aplicado A: Sistema de PCP (Planejamento e Controle da Produção)

| | Build | Buy (módulo de ERP ou software de PCP) | Integrar |
|---|---|---|---|
| Quando | Processo muito específico da fábrica | Processo padrão de manufatura | Mix: núcleo pronto + regras próprias |
| Prós | Aderência total; controle | Rápido; boas práticas embutidas | Equilíbrio |
| Contras | Complexo (sequenciamento, capacidade, estoque); alto risco | Customização cara; lock-in | Integração complexa |
| TCO | Alto no início, depende de equipe | Licença + customização + implantação | Médio |
| Veredito provisório | **Só se** o processo for diferencial | **Padrão** para a maioria dos casos | Muitas vezes o melhor caminho |

**Pergunta decisiva:** "Qual parte do PCP é diferencial nosso?" (ex.: regra de sequenciamento para produto sob medida). Compre o padrão e construa só o diferencial.

## 11. Exemplo aplicado B: App mobile para vendedores

| | Build | Buy (CRM/força de vendas com app) | Integrar (low-code + API) |
|---|---|---|---|
| Aderência | Total (comissão e catálogo próprios) | Boa para funis padrão | Boa com ajustes |
| Velocidade | Média | Alta | Alta |
| Offline (campo) | Exige projeto específico | Varia por produto | Varia |
| Integração com o comercial existente | Total (você controla) | Depende da API | Depende |
| Risco | Manter app em duas lojas (iOS/Android) | Lock-in e custo por usuário | Limites da plataforma |

**Pontos a avaliar:** funcionamento **offline** (vendedor sem sinal), integração com o sistema comercial e de comissão (já pronto), segurança do aparelho, custo por usuário × número de vendedores, e quem publica e mantém o app.

## Erros comuns

| Erro | Efeito |
|---|---|
| Comparar só preço de licença × horas de dev | Subestima manutenção e integração |
| "Build" por orgulho técnico | Custo contínuo sem diferencial |
| "Buy" sem testar com dados reais | Descobre limites depois do contrato |
| TCO sem custo da equipe interna | Opção "build" parece mais barata do que é |
| Ignorar a saída (lock-in) | Preso a um fornecedor |
| Dívida técnica sem registro nem prazo | Vira dívida permanente |
| Tratar todas as decisões como irreversíveis | Paralisia por análise |

## Exercícios

1. Monte a planilha de TCO em 5 anos para "build" e "buy" do **app de vendedores**, com faixas (mínimo, provável, máximo) e premissas.
2. Calcule o payback da automação de validação de pedidos usando números da sua realidade (marque o que é estimativa).
3. Faça a matriz ponderada para o PCP com 6 critérios e pesos combinados com um colega de outra área.
4. Classifique 5 decisões recentes da sua empresa em "mão única" ou "duas vias" e diga quanta análise cada uma mereceu.
5. Escreva um ADR de dívida técnica: o atalho, o motivo, o prazo para pagar e o dono.

## Para memorizar

- Core: construa. Apoio: simplifique. Genérico: compre.
- TCO inclui operação, mudança, integração, pessoas e **saída**.
- Todo número precisa de premissa e de plano para medir.
- Decida rápido o reversível; investigue o irreversível.
- Dívida técnica boa é **registrada, com prazo e dono**.

Próximo: GES-04
