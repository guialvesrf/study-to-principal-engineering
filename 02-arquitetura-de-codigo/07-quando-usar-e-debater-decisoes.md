# COD-07 · Quando usar cada arquitetura e como debater decisões

> **Resumo:** arquitetura é **custo** (mais arquivos, mais indireção) para comprar **benefício** (proteger regras que mudam e custam caro se erradas). Debater com convicção é mostrar **o trade-off**, não defender uma "religião".

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum (os estudos COD-01 a COD-04 ajudam, mas este é autocontido).

## Glossário rápido

| Termo | Em português claro |
|---|---|
| **DDD** | Modelar o negócio em objetos com a linguagem do negócio |
| **Hexagonal / Clean** | Isolar as regras do banco, tela e frameworks (dependências para dentro) |
| **CRUD** | Criar/ler/atualizar/apagar, sem regra relevante |
| **Over-engineering** | Complexidade maior que o problema exige |
| **Under-engineering** | Simplicidade tal que o sistema não aguenta crescer |

## 1. Os três em uma linha

| | Responde | Em uma frase |
|---|---|---|
| **DDD** | *O que* modelar | Regras e linguagem do negócio no centro |
| **Hexagonal** | *Como* o centro conversa | Portas e adaptadores |
| **Clean** | *Onde* cada coisa fica | Camadas concêntricas, dependência para dentro |

Os três se **combinam**; não são concorrentes.

## 2. Árvore de decisão

```
O módulo tem regras de negócio relevantes?
├── NÃO → CRUD em camadas simples (controller → service → repositório)
└── SIM
    ├── O erro custa caro (dinheiro, saúde, multa)?
    │   ├── SIM → DDD tático + Hexagonal/Clean
    │   └── NÃO → camadas com entidades ricas (DDD leve)
    └── Integra com vários sistemas externos / pode trocar provedor?
        └── SIM → portas e adaptadores (Hexagonal) + ACL
```

## 3. Matriz de sinais

| Sinal | Peso | Exemplo |
|---|---|---|
| Regras complexas e mutáveis | Forte a favor | Tarifas, limites, antifraude, doses |
| Erro custa caro | Forte a favor | Ledger, prescrição, prontuário |
| Vários times e contextos | A favor | Cobrança × Cadastro × Risco |
| Muitas integrações | A favor | Provedores de pagamento, convênios, laboratórios |
| Vida longa (5+ anos) | A favor | Core bancário |
| Quase só CRUD | **Contra** | Cadastro de parceiros |
| MVP / validar hipótese | **Contra** | Teste de 4 semanas |
| Time pequeno, sistema pequeno | Contra | Ferramenta interna |

## 4. Decida por módulo, não pelo sistema inteiro

### Fintech

| Módulo | Abordagem | Motivo |
|---|---|---|
| Motor de transferência / saldo | DDD + Hexagonal | Erro = prejuízo financeiro |
| Antifraude (core) | DDD completo | Diferencial competitivo |
| Cadastro de parceiros | CRUD simples | Sem regra |
| Relatórios | SQL direto (modelo de leitura) | Só consulta |
| Envio de e-mail/SMS | Serviço pronto + adaptador | Subdomínio genérico |

### Medtech

| Módulo | Abordagem | Motivo |
|---|---|---|
| Prescrição (interação, dose, alergia) | DDD rico | Erro afeta o paciente |
| Agenda | DDD leve ou camadas | Regras moderadas |
| Integração com laboratórios/convênios | Adaptadores + ACL | Formatos externos mudam |
| Listagem de pacientes (tela) | CRUD | Sem regra |

## 5. Custos reais (os críticos têm razão em parte)

- Mais arquivos e indireção para mudanças simples.
- Curva de aprendizado do time.
- Interfaces com uma só implementação "por precaução".
- **Modelo anêmico:** paga o custo do DDD sem o benefício (regra no service, entidade só com dados).

## 6. Seis perguntas antes de defender qualquer arquitetura

1. **Onde estão as regras?** No código ou no banco/ERP?
2. **Quanto custa errar** nessa parte?
3. **O que vai mudar** nos próximos 2 anos (regra, banco, provedor, canal)?
4. **Quantas pessoas/times** mexem aqui?
5. **Qual a vida útil** esperada?
6. **Como vou testar** a regra mais importante? Se exige subir banco e servidor, há um problema.

## 7. Roteiro de debate (como argumentar)

1. **Nomeie as características** em jogo (ex.: consistência e auditabilidade).
2. **Apresente 2-3 alternativas** reais, inclusive a mais simples.
3. **Mostre o trade-off** de cada uma: o que ganha e o que perde.
4. **Proponha um critério de validação** (teste, métrica, protótipo).
5. **Registre em ADR** e aceite revisar se o critério falhar.

### Respostas prontas

| Se alguém diz... | Você responde... |
|---|---|
| "Muita complexidade para um CRUD." | "Concordo. Aplicamos só no módulo [X], onde o erro custa [Y]." |
| "Vamos de DDD em tudo." | "Decidimos por contexto. Cadastro simples fica simples; investimos no core." |
| "Por que interface se só temos um banco?" | "Para testar a regra sem banco e trocar de provedor sem mexer no domínio. Se isso não for necessário, não criamos." |
| "Clean ou Hexagonal?" | "Impõem a mesma regra de dependência. Escolhemos a nomenclatura que o time entende e registramos em ADR." |
| "Vamos de microsserviços." | "Qual característica isso resolve? Qual custo operacional aceitamos? Podemos começar com monolito modular?" |
| "Funciona assim há anos." | "Ótimo ponto. Qual característica estamos perdendo hoje? Há medida?" |

## 8. Sinais de que a arquitetura está falhando

- `import` de camada externa dentro do domínio.
- `if` de regra de negócio em controller ou caso de uso (devia estar na entidade).
- Teste de regra que precisa de banco.
- Interfaces sem segunda implementação nem motivo.
- Mudança simples exige editar 8 arquivos.

## 9. Evolução (comece simples)

```
CRUD simples ─▶ camadas com entidades ricas ─▶ portas/adaptadores no que integra ─▶ DDD completo no core
   (MVP)          (regra aparece)               (provedor muda)                      (erro custa caro)
```

**Princípio:** evolua **quando a dor aparecer**, não por antecipação.

## Exercícios

1. Escolha um módulo real do seu trabalho. Responda as 6 perguntas e conclua: CRUD, camadas ou DDD + Hexagonal?
2. Argumente **contra** DDD para um painel administrativo de medtech e **a favor** para o módulo de prescrição.
3. Um colega propõe microsserviços para uma fintech de 5 devs. Escreva 3 perguntas para o debate.
4. Escreva um ADR de 5 linhas para a decisão do exercício 1.

## Para memorizar

- Decida **por módulo**. CRUD continua CRUD.
- Regra complexa + erro caro = arquitetura mais rica.
- Sempre fale em trade-off e valide com um critério mensurável.

Próximo: COD-08 · Qualidade: pirâmide de testes, TDD e BDD
