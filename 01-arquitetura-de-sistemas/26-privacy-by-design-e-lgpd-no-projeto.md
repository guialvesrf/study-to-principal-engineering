# SIS-26 · Privacy by Design e LGPD no projeto

> **Resumo:** privacidade não se "adiciona" no fim, ela é decidida **no desenho**: que dados coletar, para quê, por quanto tempo, quem acessa, como proteger e como atender o direito do titular. Este estudo traduz a LGPD em **decisões de arquitetura**: minimização, classificação, pseudonimização, criptografia, retenção, direitos do titular, incidentes e uma checklist de revisão. Aprofunda a parte de LGPD de SIS-10.

**Tempo estimado:** 2h30 · **Pré-requisito:** SIS-10 e SIS-24.

> **Aviso importante:** este material é **informação geral e educativa**, não é parecer jurídico. Bases legais, prazos, comunicação à autoridade (ANPD) e contratos devem ser **validados com o jurídico/compliance e com o encarregado (DPO)** da empresa. A legislação e a regulamentação mudam: confirme as normas vigentes.

## Glossário

| Termo | Em português claro |
|---|---|
| **Dado pessoal** | Informação relacionada a pessoa natural identificada ou identificável |
| **Dado pessoal sensível** | Categoria de maior risco (saúde, biometria, origem racial, convicção religiosa, vida sexual, genético etc.) |
| **Titular** | A pessoa a quem os dados se referem |
| **Controlador** | Quem decide **por que e como** os dados são tratados |
| **Operador** | Quem trata dados **em nome** do controlador (ex.: provedor de nuvem) |
| **Encarregado (DPO)** | Canal entre a empresa, os titulares e a ANPD |
| **Base legal** | Fundamento que autoriza o tratamento (consentimento, contrato, obrigação legal, legítimo interesse etc.) |
| **Finalidade** | Para que o dado é usado; deve ser específica e informada |
| **Minimização** | Coletar e manter **só** o necessário |
| **Pseudonimização** | Trocar o identificador direto por um código, mantendo a correspondência separada |
| **Anonimização** | Tornar a identificação **irreversível** (dado deixa de ser pessoal, se realmente irreversível) |
| **Tokenização** | Substituir o dado por um token sem valor fora do cofre |
| **ROPA / mapeamento** | Registro das operações de tratamento (quais dados, onde, por quê, quem acessa) |
| **RIPD / DPIA** | Relatório de impacto à proteção de dados |

## 1. Privacy by Design: sete princípios (Ann Cavoukian)

| # | Princípio | Em prática de arquitetura |
|---|---|---|
| 1 | **Proativo, não reativo** | Modelar riscos de privacidade antes de construir (LINDDUN, SIS-24) |
| 2 | **Privacidade como padrão** | Configuração inicial já é a mais protetora; sem opt-out escondido |
| 3 | **Privacidade incorporada ao design** | Faz parte da arquitetura, não é complemento |
| 4 | **Funcionalidade total (soma positiva)** | Proteger sem sacrificar a função: não é "segurança × usabilidade" |
| 5 | **Segurança ponta a ponta** | Proteção do ciclo de vida inteiro: coleta, uso, retenção, descarte |
| 6 | **Visibilidade e transparência** | Titular e auditor entendem o que é feito (logs, políticas, avisos) |
| 7 | **Respeito pelo usuário** | Foco no titular: acesso, correção, controle |

## 2. Princípios da LGPD que viram requisitos

Visão geral (valide com jurídico/DPO):

| Princípio | O que exige do sistema |
|---|---|
| **Finalidade** | Cada dado ligado a uma finalidade documentada |
| **Adequação** | Uso compatível com a finalidade informada |
| **Necessidade (minimização)** | Não coletar "por via das dúvidas" |
| **Livre acesso** | Titular consulta seus dados facilmente |
| **Qualidade dos dados** | Dados corretos e atualizáveis |
| **Transparência** | Informações claras sobre o tratamento |
| **Segurança** | Medidas técnicas e administrativas adequadas |
| **Prevenção** | Evitar danos |
| **Não discriminação** | Sem uso discriminatório ilícito |
| **Responsabilização** | Demonstrar que as medidas funcionam (evidências) |

## 3. Passo 1: mapear os dados (ROPA/data mapping)

Antes de qualquer controle, **saiba o que você tem**. Um mapeamento mínimo por sistema:

| Campo do mapeamento | Exemplo (fictício) |
|---|---|
| Dado | Nome, e-mail corporativo, telefone, endereço de entrega |
| Titular | Cliente pessoa física / contato de empresa |
| Finalidade | Emitir proposta e entregar o produto |
| Base legal (a confirmar com jurídico) | Execução de contrato |
| Origem | Formulário no app de vendedores |
| Onde fica | Banco do comercial; cópia no analítico (SIS-23) |
| Quem acessa | Vendedor da carteira, financeiro, logística |
| Compartilhamento | Transportadora (operador) |
| Retenção | Conforme prazo definido (ex.: 5 anos após o contrato; **valide**) |
| Classificação | Pessoal / interno |

## 4. Passo 2: classificar os dados

| Classe | Exemplos | Controles mínimos |
|---|---|---|
| **Público** | Catálogo, preços públicos | Integridade |
| **Interno** | Processos, ordens de produção | Acesso por papel, TLS |
| **Confidencial** | Preços e margens, projetos de engenharia, dados pessoais comuns | Acesso restrito, criptografia em repouso, auditoria, mascaramento |
| **Sensível** | Dados de saúde, biometria, dados financeiros críticos | Acesso mínimo e justificado, criptografia (campo), log de acesso revisado, **base legal reforçada** (validar) |

A classificação alimenta **política automática**: quem pode ver, se pode ir ao analítico, se exige mascaramento em ambientes de teste.

## 5. Técnicas de proteção na arquitetura

| Técnica | O que faz | Reversível? | Exemplo |
|---|---|---|---|
| **Minimização** | Não coleta/retém o desnecessário | n/a | Pedir só o necessário no cadastro |
| **Mascaramento** | Oculta parte na exibição | Não (na tela) | `***.456.789-**` |
| **Pseudonimização** | Troca identificador por código; tabela de correspondência separada e protegida | Sim, com a tabela | `cliente_8f3a` no analítico |
| **Anonimização** | Remove vínculo de forma irreversível | Não | Estatística agregada sem identificadores |
| **Tokenização** | Troca dado por token; original num cofre | Sim, via cofre | Cartão → token |
| **Criptografia em trânsito** | TLS | Sim (com chave) | HTTPS/mTLS |
| **Criptografia em repouso** | Disco/banco cifrado | Sim (com chave) | Volume cifrado, KMS |
| **Criptografia por campo** | Campo específico cifrado | Sim (com chave) | Diagnóstico cifrado na coluna |
| **Segregação** | Dados pessoais em armazenamento/schema separado | n/a | Tabela de identificação isolada |

> **Cuidado com anonimização:** combinar poucos campos (CEP + data de nascimento + sexo) pode reidentificar pessoas. Trate como pseudonimização, a menos que especialista comprove irreversibilidade.

### Modelo de dados com campos sensíveis e mascaramento (TypeScript)

```ts
// Separa identificação (sensível) do restante e mascara na saída. Dados FICTÍCIOS.
type Cliente = {
  id: string;                 // identificador interno (não é dado pessoal por si só)
  cpfCifrado: string;         // cifrado por campo; chave no KMS/Vault (SIS-25)
  nome: string;
  email: string;
};

// Mascaramento para exibição e logs: nunca registre o valor completo.
export const mascararCpf = (cpf: string) =>
  cpf.replace(/^(\d{3})\.?(\d{3})\.?(\d{3})-?(\d{2})$/, "***.$2.$3-**"); // ***.456.789-**

export const mascararEmail = (email: string) => {
  const [usuario, dominio] = email.split("@");
  return `${usuario.slice(0, 2)}***@${dominio}`;
};

// DTO de saída: expõe só o necessário para a tela (minimização na API).
export function paraTela(c: Cliente, cpfPlano: string) {
  return { id: c.id, nome: c.nome, cpf: mascararCpf(cpfPlano), email: mascararEmail(c.email) };
}
```

```ts
// Logger que remove campos pessoais antes de gravar.
const CAMPOS_PESSOAIS = new Set(["cpf", "email", "telefone", "endereco", "nome"]);
export function limparParaLog(obj: Record<string, unknown>) {
  return Object.fromEntries(
    Object.entries(obj).map(([k, v]) => [k, CAMPOS_PESSOAIS.has(k) ? "[REMOVIDO]" : v])
  );
}
```

## 6. Retenção e descarte automatizado

**Regra:** todo dado pessoal tem **prazo** e **mecanismo de descarte**.

| Elemento | Decisão |
|---|---|
| Prazo | Definido com jurídico (obrigações legais, prescrição, finalidade) |
| Descarte | Job agendado que elimina/anonimiza; registra evidência |
| Backups | Têm prazo próprio de expiração (ver §8) |
| Logs | Rotação curta e sem dado pessoal |
| Analítico | Mesmas regras (SIS-23) |

```sql
-- Anonimiza clientes inativos além do prazo de retenção (exemplo conceitual).
-- O prazo vem de um parâmetro definido com o jurídico; valores abaixo são fictícios.
UPDATE clientes
   SET nome = 'ANONIMIZADO', email = NULL, telefone = NULL, anonimizado_em = now()
 WHERE ultimo_contrato_encerrado_em < now() - make_interval(months => $1)
   AND anonimizado_em IS NULL;
-- Rode primeiro em homologação e com SELECT de contagem (operação irreversível!).
```

## 7. Direitos do titular como funcionalidade

Direitos previstos na LGPD (visão geral; valide prazos e procedimentos com o jurídico/DPO):

| Direito | O que o sistema precisa suportar |
|---|---|
| **Confirmação e acesso** | Localizar todos os dados da pessoa e exportá-los |
| **Correção** | Atualizar dados incorretos, propagando para cópias |
| **Anonimização, bloqueio ou eliminação** | Eliminar/anonimizar em todos os locais |
| **Portabilidade** | Exportar em formato estruturado |
| **Informação sobre compartilhamento** | Saber com quem os dados foram compartilhados |
| **Revogação de consentimento** | Parar o tratamento baseado nele |
| **Revisão de decisões automatizadas** | Explicar/rever decisões automáticas relevantes |

**Implicação de arquitetura:** isso só é viável se você **sabe onde está cada dado pessoal**. Por isso, mapeamento (§3), **identificador único do titular** e **eventos de eliminação** propagados para sistemas derivados (analítico, cache, índices de busca, grafo).

### Conflitos clássicos

| Situação | Tensão | Estratégias (validar com jurídico) |
|---|---|---|
| **Event sourcing × eliminação** | Eventos são imutáveis | Não gravar dado pessoal nos eventos (referência a um cofre); **crypto-shredding** (apagar a chave que cifra os dados do titular) |
| **Backups × eliminação** | Não dá para editar backup | Prazo curto de retenção de backup; registrar eliminação e reaplicar após restauração |
| **Auditoria × eliminação** | Precisa guardar a prova | Reter o mínimo necessário (ex.: hash/identificador pseudonimizado) com base legal |
| **Obrigação legal de guardar** | Pode prevalecer sobre a eliminação | Segregar e restringir acesso; descartar ao fim do prazo |

## 8. Consentimento, finalidade e logs

- **Consentimento**, quando for a base legal, deve ser **livre, informado e específico**, e **revogável**; registre quando, o quê e qual versão do texto foi aceita.
- **Não use** consentimento "guarda-chuva" para tudo; valide a base legal correta com o jurídico (execução de contrato, obrigação legal etc. podem ser mais adequadas).
- **Logs sem dado pessoal:** identificadores internos em vez de nome/CPF; mascaramento obrigatório; logs de acesso a dados sensíveis são úteis (auditoria) e devem ter acesso restrito e retenção definida.

## 9. Terceiros, operadores e transferência internacional

| Tema | Ponto de atenção (visão geral) |
|---|---|
| **Operadores** (nuvem, SaaS, transportadora) | Contrato com cláusulas de proteção de dados; avaliar onde os dados ficam |
| **Compartilhamento** | Registrar com quem, para quê e sob qual base legal |
| **Transferência internacional** | Regras específicas para enviar dado para fora do país (inclusive servidores em nuvem de outra região): **validar com jurídico** |
| **Dados de IA** | Não enviar dado pessoal/segredo a provedores sem base e contrato (ver SIS-27) |

## 10. Incidente de segurança (fluxo geral)

```mermaid
flowchart LR
    D[Detecção] --> C[Contenção]
    C --> A[Avaliação<br/>quais dados, quantos titulares, risco]
    A --> J{Risco relevante<br/>aos titulares?}
    J -- Sim --> N[Comunicação à ANPD e aos titulares<br/>conforme regras e prazos vigentes]
    J -- Não --> R[Registrar a decisão e a justificativa]
    N --> P[Pós-incidente: causa raiz e melhorias]
    R --> P
```

- **Prepare antes:** quem decide, quem comunica, modelo de aviso, contatos do jurídico e do DPO.
- **Prazos e conteúdo da comunicação:** definidos pela regulamentação vigente da ANPD; **valide sempre com jurídico/DPO**.
- **Evidências:** logs imutáveis e trilha de auditoria (SIS-24, R) permitem dimensionar o incidente.

## 11. Dados de saúde (medtech)

Dado de saúde é **sensível**. Decisões de arquitetura típicas (validar requisitos legais e setoriais com jurídico/DPO):

| Decisão | Prática |
|---|---|
| Acesso | Por **vínculo assistencial** (profissional com atendimento ativo), com registro de cada acesso |
| Criptografia | Em trânsito, em repouso e, quando adequado, **por campo** |
| Ambientes de teste | **Somente dados sintéticos ou mascarados** |
| Analítico | Agregar e anonimizar; reidentificação é risco real |
| Terceiros | Laboratórios, convênios: contratos e minimização no compartilhamento |
| Retenção | Prazos específicos de prontuário (regras setoriais): validar |
| Auditoria | Revisão periódica de acessos incomuns |

## 12. RIPD/DPIA: checklist de decisão

Considere elaborar um relatório de impacto (com DPO) quando houver: dado sensível em larga escala, perfilamento, decisão automatizada relevante, monitoramento sistemático, nova tecnologia ou tratamento de crianças/adolescentes.

| Pergunta | Resposta registrada |
|---|---|
| Qual a finalidade e a base legal (a validar)? | |
| Quais dados e quais titulares? | |
| É estritamente necessário cada campo? | |
| Quais riscos aos titulares (vazamento, discriminação, reidentificação)? | |
| Quais medidas reduzem cada risco? | |
| Risco residual aceito, por quem e quando revisar? | |

## 13. Checklist de revisão de privacidade (para PR/design)

- [ ] Existe **mapeamento** dos dados pessoais deste sistema?
- [ ] Cada campo tem **finalidade** e é **necessário**?
- [ ] Dados classificados e controles proporcionais à classe?
- [ ] Criptografia em trânsito e em repouso; campos sensíveis cifrados quando cabível?
- [ ] Acesso por **menor privilégio** e **auditado**?
- [ ] **Logs** sem dados pessoais e com mascaramento?
- [ ] **Retenção** definida e descarte automatizado e testado?
- [ ] É possível **localizar e eliminar/anonimizar** os dados de um titular em todos os sistemas derivados?
- [ ] **Ambientes de teste** sem dados reais?
- [ ] Terceiros/operadores com **contrato** e minimização?
- [ ] Fluxo de **incidente** conhecido pela equipe?
- [ ] DPO/jurídico consultados nas decisões de base legal e retenção?

## Erros comuns

- Coletar "porque pode ser útil".
- Copiar produção para testes com dados reais.
- Dados pessoais em logs, URLs e mensagens de erro.
- Não saber onde um dado pessoal está (impossível atender o titular).
- Backups e analítico fora da política de retenção.
- Chamar de "anonimizado" um dado apenas pseudonimizado.
- Tratar LGPD como tarefa só do jurídico, sem decisões de arquitetura.
- Enviar dados a serviços de terceiros/IA sem avaliar base e contrato.

## Exercícios

1. Preencha o mapeamento (§3) para um sistema seu com 6 campos pessoais e marque a classe de cada um.
2. Proponha como atender "eliminar os dados do titular X" em: banco operacional, cache, analítico, backups e logs.
3. Escreva a função que gera um relatório de acesso do titular sem expor dados de terceiros.
4. Defina uma política de retenção (prazo a validar com jurídico) e escreva o job de descarte com teste em homologação.
5. Faça o checklist da §13 para o app de vendedores e liste três lacunas.

## Para memorizar

- Privacidade se decide **no desenho**: **minimizar, classificar, proteger, reter pouco, ser transparente**.
- Sem **mapeamento**, não há como atender direitos do titular.
- **Pseudonimizar ≠ anonimizar.** Mascarar não protege o dado guardado.
- Eventos imutáveis e backups exigem **estratégia** (crypto-shredding, retenção curta).
- Logs e ambientes de teste **sem dados pessoais reais**.
- Base legal, prazos e comunicação de incidentes: **sempre com jurídico/DPO**.

## Aplicação ao cenário industrial (hipótese)

No fluxo comercial → engenharia 2D/3D → PCP → logística/expedição, os dados pessoais mais prováveis são de **clientes pessoa física, contatos de empresas, vendedores/colaboradores (comissões, localização do app em campo)** e **destinatários de entrega** (nome, endereço, telefone). Projetos de engenharia e preços/margens são **confidenciais** (não pessoais), mas merecem a mesma disciplina de acesso. O app mobile pode coletar **geolocalização**: avalie se é necessária e por qual finalidade. A logística compartilha dados com **transportadoras** (operadores): contrato e minimização. Antes de levar dados ao analítico (SIS-23), pseudonimize clientes. Valide com o jurídico/DPO: bases legais, prazos de retenção por tipo de dado e o fluxo de resposta a incidentes.

Próximo: SIS-27 · Segurança de sistemas com IA (OWASP LLM)
