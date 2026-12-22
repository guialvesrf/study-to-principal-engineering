# SIS-05 · Monolito ou distribuído: como decidir

> **Resumo:** a pergunta mais cara da arquitetura é "quebramos em serviços?". A resposta honesta quase sempre é **"ainda não, mas com fronteiras prontas para quando for preciso"**. Este estudo dá os critérios, os sinais de que chegou a hora de distribuir, o caminho de migração gradual e como debater isso com time e gestão.

**Tempo estimado:** 2h · **Pré-requisito:** SIS-02 e SIS-04.

## Glossário

| Termo | Em português claro |
|---|---|
| **Monolito** | Uma única unidade de deploy |
| **Monolito modular** | Monolito com módulos de fronteira rígida |
| **Sistema distribuído** | Partes em processos/máquinas diferentes conversando pela rede |
| **Monolito distribuído** | Vários serviços tão acoplados que precisam ser implantados juntos (pior cenário) |
| **Lei de Conway** | A arquitetura reflete a estrutura de comunicação da organização |
| **Strangler fig** | Migrar substituindo o sistema antigo por partes, até "estrangulá-lo" |
| **Falácias da computação distribuída** | Suposições falsas sobre a rede, que causam bugs caros |

## 1. As oito falácias (o que muda quando você usa a rede)

Chamar uma função é rápido e confiável. Chamar **outro serviço pela rede** não é.

| Falácia ("a rede...") | Realidade | Consequência prática |
|---|---|---|
| ...é confiável | Pacotes se perdem, serviços caem | Retry, timeout, idempotência |
| ...tem latência zero | Milissegundos viram segundos | Evite conversas "tagarelas" entre serviços |
| ...tem banda infinita | Payload grande congestiona | Envie IDs, não objetos gigantes |
| ...é segura | Pode ser interceptada | TLS, autenticação entre serviços |
| ...topologia não muda | IPs e instâncias mudam | Descoberta de serviço, DNS |
| ...tem um administrador | Vários times, vários ambientes | Governança e contratos |
| ...transporte é gratuito | Custa tempo, dinheiro, CPU | Custo de nuvem entre zonas |
| ...é homogênea | Versões e tecnologias diferentes | Contratos versionados |

**Analogia:** trocar de "falar com o colega ao lado" para "mandar uma carta pelo correio". Mesmo conteúdo, mas agora há atraso, extravio e ninguém garante a entrega.

## 2. O custo escondido dos microsserviços

Cada serviço novo traz um "imposto" fixo:

| Imposto | O que significa |
|---|---|
| Deploy e CI/CD | Um pipeline por serviço |
| Observabilidade | Logs, métricas e *traces* entre serviços |
| Consistência | Sem transação única; sagas, compensações |
| Versões de contrato | Mudar uma API sem quebrar consumidores |
| Segurança | Autenticação serviço a serviço |
| Plantão e suporte | Mais coisas que podem quebrar de madrugada |
| Testes | Testes de integração e de contrato |
| Dados | Relatórios que cruzam serviços ficam difíceis |

Regra de bolso: **só pague esse imposto se o benefício for maior** (autonomia de times, escala seletiva, isolamento de falha).

## 3. Lei de Conway (arquitetura segue a organização)

> "Organizações projetam sistemas que copiam sua estrutura de comunicação."

| Situação | Efeito na arquitetura |
|---|---|
| 1 time de 5 devs | 1 monolito (modular) funciona melhor |
| 4 times com donos diferentes por área | Fronteiras por área fazem sentido |
| Times por camada (front, back, banco) | Toda mudança cruza 3 times (lento) |

**Manobra inversa de Conway:** desenhe a organização (times por contexto de negócio) para obter a arquitetura desejada. Serviço sem **dono claro** vira órfão.

## 4. "Monolith first" e o monolito modular

Experiência recorrente do mercado: quem começa com microsserviços **erra as fronteiras** (ainda não entende o negócio) e paga caro para corrigir. Fronteira errada em um monolito é refatoração; em microsserviços é **migração entre equipes e bancos**.

**Caminho sensato:**

```
Monolito modular  ──(sinais claros)──▶  Extrair 1 serviço  ──▶  Repetir só se necessário
(fronteiras por contexto, 1 deploy)       (o que realmente precisa)
```

### Regras do monolito modular (para valer)

1. Cada módulo = um **contexto de negócio** (ver COD-01, DDD estratégico).
2. Módulos conversam por **interface pública** (função/evento interno), nunca por tabela do outro.
3. Cada módulo é dono do seu **esquema** (prefixo ou schema próprio no banco).
4. Sem JOIN entre tabelas de módulos diferentes.
5. **Teste de arquitetura** automatizado que quebra o build se uma regra for violada.

```ts
// Teste de arquitetura simples: módulos não importam "interno" de outros módulos.
import { readdirSync, readFileSync, statSync } from "node:fs";
import { join } from "node:path";

function arquivos(dir: string): string[] {
  return readdirSync(dir).flatMap(n => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? arquivos(p) : p.endsWith(".ts") ? [p] : [];
  });
}

for (const arq of arquivos("src/modulos")) {
  const donoDoArquivo = arq.split("/")[2]; // src/modulos/<modulo>/...
  const texto = readFileSync(arq, "utf8");
  // Procura import de "modulos/<outro>/interno/..."
  for (const m of texto.matchAll(/modulos\/(\w+)\/interno/g)) {
    console.assert(m[1] === donoDoArquivo, `Violação: ${arq} acessa interno de ${m[1]}`);
  }
}
```

## 5. Sinais de que é hora de extrair um serviço

Extraia **quando houver dor real e mensurável**, não por antecipação.

| Sinal | Exemplo |
|---|---|
| **Escala muito diferente** de uma parte | Conversão de arquivos 3D consome CPU e derruba o resto |
| **Ritmo de mudança diferente** | Módulo de regras muda diariamente; o resto, trimestralmente |
| **Times que se atropelam** no mesmo código | 3 times, conflitos e deploys travados |
| **Necessidade de isolamento de falha** | Integração instável não pode derrubar o checkout |
| **Requisito de segurança/conformidade** | Dados sensíveis em ambiente separado |
| **Tecnologia diferente** necessária | Motor de cálculo em outra linguagem |
| **Deploy bloqueado** pelo ciclo do monolito | Hotfix espera a "release" inteira |

Sem pelo menos um sinal forte e medido, **continue modular**.

## 6. Quando NÃO distribuir

- Time pequeno (menos de ~8 devs) e um só produto.
- Domínio ainda sendo descoberto (fronteiras incertas).
- **Consistência forte entre as partes** é requisito (ex.: reservar estoque e liberar ordem na mesma transação).
- Sem observabilidade, CI/CD e plantão maduros.
- Carga baixa e previsível.
- Pressão de prazo curto (MVP).

## 7. Árvore de decisão

```
Há mais de um time autônomo mexendo no sistema?
├── NÃO → Monolito modular (fim)
└── SIM
    ├── As fronteiras de negócio já são estáveis e conhecidas?
    │   ├── NÃO → Monolito modular + descobrir fronteiras
    │   └── SIM
    │       ├── Existe sinal forte de escala/ritmo/isolamento (seção 5)?
    │       │   ├── NÃO → Monolito modular
    │       │   └── SIM
    │       │       ├── Há capacidade operacional (CI/CD, observabilidade, plantão)?
    │       │       │   ├── NÃO → Invista nisso primeiro; extraia 1 só serviço depois
    │       │       │   └── SIM → Extrair serviço(s) pontualmente (strangler)
```

## 8. Checklist antes de extrair um serviço

- [ ] Existe um **dono** (time) claro para o serviço?
- [ ] A fronteira corresponde a um **contexto de negócio**?
- [ ] O serviço tem **seu próprio dado** (sem JOIN com outros)?
- [ ] O contrato (API/eventos) está **definido e versionado**?
- [ ] Sabemos lidar com **falha do outro lado** (timeout, retry, fila)?
- [ ] Há **observabilidade** (logs, métricas, traces) pronta?
- [ ] O benefício foi **medido** e justifica o custo?
- [ ] Existe **plano de reversão**?

## 9. Strangler fig (migração gradual)

**Analogia:** a figueira-estranguladora cresce ao redor da árvore antiga até substituí-la, sem derrubar nada de uma vez.

Passos:
1. Coloque uma **fachada** (proxy/roteador) na frente do monolito.
2. Escolha **uma funcionalidade** de baixo risco e alto valor.
3. Construa o novo serviço e roteie **uma fração do tráfego** para ele (ex.: 5%).
4. Compare resultados, aumente até 100%.
5. Remova o código antigo do monolito.
6. Repita só se houver necessidade.

```ts
// Fachada simples: decide para onde vai a chamada (percentual de migração).
function destino(requisicaoId: string, percentualNovo: number): "novo" | "legado" {
  // Hash estável: a mesma requisição/cliente cai sempre no mesmo lado.
  let h = 0;
  for (const c of requisicaoId) h = (h * 31 + c.charCodeAt(0)) % 100;
  return h < percentualNovo ? "novo" : "legado";
}
```

## 10. Como debater com time e gestão

| Se dizem... | Você pergunta/responde... |
|---|---|
| "Todo mundo usa microsserviços" | "Qual problema nosso eles resolvem? Qual dos nossos *drivers* melhora?" |
| "Vamos escalar a empresa" | "Escalar o quê: tráfego, times ou funcionalidades? Cada um pede uma solução diferente." |
| "Monolito é legado" | "Monolito modular é decisão atual e reversível; o custo de distribuir cedo é alto e difícil de desfazer." |
| "Precisamos de autonomia" | "Autonomia de deploy exige maturidade de operação. Já temos CI/CD e observabilidade?" |
| "Vai custar mais?" (gestão) | Traga o custo do "imposto" (seção 2): pessoas, ferramentas, plantão, tempo de entrega. |

**Formato para a conversa com gestão:** problema → opções (modular, 1 serviço, tudo distribuído) → custo e prazo de cada → risco → recomendação → gatilho de revisão. Registre em ADR (SIS-03).

## Erros comuns

| Erro | Efeito |
|---|---|
| Microsserviços desde o dia 1 | Fronteiras erradas, lentidão de entrega |
| Serviços compartilhando o mesmo banco/tabelas | Monolito distribuído: acoplado e frágil |
| Serviço sem dono | Ninguém corrige nem evolui |
| Extrair por "limpeza" sem sinal medido | Custo sem benefício |
| Transação distribuída "no braço" | Dados inconsistentes em falha |
| Ignorar a operação | Incidentes sem diagnóstico |

## Exercícios

1. Liste 3 sinais **medidos** que justificariam extrair a conversão de arquivos 3D de um monolito.
2. Aplique a árvore de decisão a: (a) fintech de 40 devs em 6 times; (b) sistema interno de produção com 5 devs.
3. Desenhe uma migração strangler para tirar o módulo de "notificações" de um monolito em 5 passos.
4. Explique por que compartilhar banco entre serviços cria um "monolito distribuído".
5. Escreva as 5 linhas centrais de um ADR: "manter monolito modular por 12 meses e rever com gatilhos definidos".

## Para memorizar

- Rede ≠ chamada de função: falha, atraso e duplicidade viram requisitos.
- Microsserviços cobram "imposto" fixo; pague só com benefício medido.
- Monolito modular + fronteiras testadas é a base mais segura; extraia por **sinal**.
- Arquitetura segue a organização (Conway): sem time dono, não há serviço.
- Debata com problema, opções, custos e gatilho de revisão.

Próximo: SIS-06
