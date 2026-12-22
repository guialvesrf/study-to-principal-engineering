# COD-01 · DDD estratégico (linguagem, contextos e domínios)

> **Resumo:** o DDD estratégico é a parte **de conversa e de mapa**: antes de escrever código, o time alinha a linguagem do negócio e desenha **fronteiras** (contextos) onde cada termo tem um só significado. É a parte do DDD que mais evita retrabalho.

**Tempo estimado:** 1h30 · **Pré-requisito:** nenhum.

## Glossário

| Termo | Em português claro |
|---|---|
| **Domínio** | A área de negócio que o software atende (pagamentos, saúde) |
| **Subdomínio** | Uma parte do domínio (ex.: antifraude, cobrança, agenda) |
| **Linguagem ubíqua** | Vocabulário único, usado por negócio e devs, **inclusive no código** |
| **Bounded context** | Fronteira dentro da qual um termo tem **um significado só** |
| **Context map** | Mapa de como os contextos se relacionam |
| **Core / Supporting / Generic** | Tipos de subdomínio, por importância estratégica |

## 1. Linguagem ubíqua

**Analogia:** em um hospital, "alta" para o médico, para o faturamento e para a enfermagem pode ter significados diferentes. O resultado é software que mistura os três e ninguém entende.

**Prática:** o time (dev + negócio) cria um glossário, e **o código usa os mesmos nomes**.

| Ruim (técnico) | Bom (linguagem do negócio) |
|---|---|
| `TransactionRefund` | `Estorno` |
| `status = 3` | `Alta` |
| `UserAccountEntity` | `Conta` |
| `processPayment()` | `LiquidarBoleto()` |

**Teste:** se o gerente de produto lê o nome da classe e entende, está bom.

## 2. Bounded context (fronteira de significado)

O mesmo termo muda de sentido conforme o contexto. Em vez de uma classe gigante `Cliente`, cada contexto tem o seu modelo.

### Exemplo fintech

| Contexto | O que é "Cliente" |
|---|---|
| **Cadastro (KYC)** | Pessoa com documentos, endereço e status de verificação |
| **Cobrança** | Pagador com inadimplência e forma de pagamento |
| **Risco** | Perfil com score e histórico de fraude |

### Exemplo medtech

| Contexto | O que é "Paciente" |
|---|---|
| **Agenda** | Quem tem horário marcado, com contato |
| **Prontuário** | Histórico clínico, alergias, diagnósticos |
| **Faturamento** | Beneficiário de convênio com carteirinha |

**Regra:** um modelo, uma fronteira, um time responsável. Não tente criar o "Paciente universal".

## 3. Tipos de subdomínio (onde investir esforço)

| Tipo | Significado | Exemplo fintech | Como tratar |
|---|---|---|---|
| **Core** | Diferencial competitivo, onde está o valor | Motor de antifraude / score próprio | DDD completo, melhores devs |
| **Supporting** | Necessário, mas não diferencia | Cadastro de parceiros | Solução simples, CRUD |
| **Generic** | Problema resolvido pelo mercado | Envio de e-mail, autenticação | **Comprar/usar pronto** |

> **Decisão prática:** não gaste DDD sofisticado em subdomínio genérico. Invista no *core*.

## 4. Context map (como os contextos conversam)

| Relação | Em português claro | Exemplo |
|---|---|---|
| **Customer/Supplier** | Um contexto depende do outro e negocia o que precisa | Cobrança pede dados ao Cadastro |
| **Conformist** | Você aceita o modelo do outro lado como está | Integrar ao formato do banco central |
| **Anticorruption Layer (ACL)** | Camada que **traduz** o modelo externo para o seu, protegendo seu domínio | Adaptador que converte o JSON do provedor de pagamento em `Cobranca` |
| **Shared Kernel** | Dois contextos compartilham um pedaço de modelo (cuidado) | Tipo `Dinheiro` comum |
| **Open Host / Published Language** | Um contexto publica um contrato estável para vários | API pública de Pix |

### Exemplo de ACL em TypeScript

```ts
// Anticorruption Layer: o domínio NÃO conhece o formato do provedor.
// Aqui traduzimos o JSON externo para o nosso conceito "Cobranca".
type RespostaProvedor = { txid: string; valor: { original: string }; status: "ATIVA" | "CONCLUIDA" };

export function paraCobranca(r: RespostaProvedor): Cobranca {
  return new Cobranca(
    r.txid,
    Dinheiro.deCentavos(Math.round(parseFloat(r.valor.original) * 100)),
    r.status === "CONCLUIDA" ? "PAGA" : "ABERTA",
  );
}
```

## 5. Event Storming (como descobrir tudo isso, em equipe)

Workshop rápido com **post-its**:
1. Coloque na parede os **eventos de negócio** no passado (`TransferenciaRealizada`, `PrescricaoEmitida`).
2. Adicione **comandos** que causam os eventos e **quem** os dispara.
3. Agrupe eventos relacionados: cada grupo sugere um **contexto**.
4. Marque dúvidas e conflitos de linguagem. Esses pontos valem ouro.

## 6. Erros comuns

- Um modelo único para a empresa toda ("Cliente universal").
- Aplicar DDD pesado em subdomínio genérico.
- Devs inventando a linguagem sozinhos.
- Contextos que compartilham o mesmo banco e se atropelam.

## Exercícios

1. Liste 3 contextos de uma **medtech de telemedicina** e defina "Médico" em cada um.
2. Classifique em core/supporting/generic: envio de SMS, motor de recomendação de tratamento, cadastro de convênios.
3. Desenhe um context map simples entre *Cadastro*, *Cobrança* e *Risco* (fintech) com o tipo de relação em cada seta.
4. Onde você colocaria uma ACL ao integrar com um laboratório externo que envia resultados em XML?

## Para memorizar

- Linguagem ubíqua = o código fala como o negócio.
- Bounded context = fronteira onde o termo tem um significado.
- Invista pesado no *core*, compre o *genérico*.
- ACL protege seu modelo do modelo dos outros.

Próximo: COD-02 · DDD tático
