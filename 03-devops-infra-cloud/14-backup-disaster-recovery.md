# OPS-14 · Backup e disaster recovery (DR)

> **Resumo:** backup responde "**tenho cópia?**"; disaster recovery responde "**em quanto tempo volto a operar, e quanto perdi?**". Duas siglas guiam tudo: **RPO** (quanto dado posso perder) e **RTO** (quanto tempo posso ficar parado). Elas vêm do **negócio**, não da tecnologia, e determinam o custo da solução.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-01 sobre HA).

## Glossário

| Termo | Em português claro |
|---|---|
| **Backup** | Cópia dos dados para recuperação |
| **Restore** | Restaurar a partir do backup |
| **RPO** (Recovery Point Objective) | **Quanto de dados** posso perder, medido em tempo (ex.: 15 min) |
| **RTO** (Recovery Time Objective) | **Quanto tempo** posso ficar fora (ex.: 4 h) |
| **DR (Disaster Recovery)** | Plano e infraestrutura para voltar após um desastre |
| **PITR** | Recuperação para um ponto exato no tempo (point-in-time recovery) |
| **Snapshot** | Foto do disco/volume em um instante |
| **Imutável (WORM)** | Backup que não pode ser alterado nem apagado durante um período |
| **BCP** | Plano de continuidade do negócio (inclui o que fazer sem o sistema) |
| **Retenção** | Por quanto tempo se guarda o backup |

## 1. Backup não é DR, e réplica não é backup

**Analogia:** backup é o **seguro**; DR é o **plano de mudança** quando a casa pega fogo.

| Mecanismo | Protege contra | **Não** protege contra |
|---|---|---|
| **Réplica do banco** | Falha do servidor | Exclusão acidental, corrupção, ransomware (o erro é replicado!) |
| **RAID/disco espelhado** | Falha de um disco | Apagar o dado, vírus |
| **Snapshot na mesma conta** | Erro humano rápido | Perda da conta/região, ransomware com acesso |
| **Backup isolado e testado** | Erro, corrupção, ransomware | (depende da retenção) |

Regra: **réplica = disponibilidade; backup = recuperação**. Precisa dos dois, para fins diferentes.

## 2. Regra 3-2-1 (e a versão moderna 3-2-1-1-0)

- **3** cópias dos dados (a produção + 2 backups).
- **2** tipos/mídias diferentes (disco local + objeto em nuvem, por exemplo).
- **1** cópia **fora do local** (outra região, outro prédio).
- **1** cópia **imutável ou offline** (protege contra ransomware).
- **0** erros: restaurou e verificou.

## 3. Tipos de backup

| Tipo | O que copia | Tamanho | Restore | Quando |
|---|---|---|---|---|
| **Completo (full)** | Tudo | Maior | O mais simples (1 conjunto) | Semanal/mensal |
| **Incremental** | Só o que mudou **desde o último backup** (qualquer tipo) | Menor | Precisa do full + todos os incrementais | Diário/horário |
| **Diferencial** | O que mudou **desde o último full** | Médio | Full + último diferencial | Meio-termo |
| **Contínuo (log/WAL)** | Cada alteração em tempo quase real | Pequeno e constante | Permite PITR | RPO de minutos/segundos |

**Analogia:** completo = foto de todo o caderno; incremental = só as páginas novas de hoje; diferencial = todas as páginas novas desde a última foto completa.

## 4. RPO e RTO: derivando do negócio

Não pergunte "quanto tempo de backup o TI quer?". Pergunte ao negócio:

1. **Se este sistema ficar parado, o que acontece e quanto custa por hora?**
2. **Se perdermos as últimas X horas de dados, conseguimos refazer? Como? A que custo?**

| Sistema | Pergunta ao negócio | RPO típico | RTO típico |
|---|---|---|---|
| **Ledger financeiro** (fintech) | Perder uma transação gera erro de saldo e passivo regulatório | **~0** (segundos) | Minutos |
| **Prontuário** (medtech) | Atendimento depende da informação | Minutos | 1 a 2 h |
| **PCP** | Linha de produção para; pode-se reconstruir ordens do dia no papel | 15 min a 1 h | 2 a 4 h |
| **Cadastro de clientes** | Raramente muda | 24 h | 1 dia |
| **Arquivos de engenharia (CAD)** | Retrabalho de horas de desenho | Poucas horas | 1 dia |
| **Relatórios/BI** | Reconstruível | 24 h ou mais | Dias |

### A relação com o custo

```
Custo
  ▲                                        ● multi-site ativo-ativo
  │                              ● warm standby
  │                    ● pilot light
  │          ● backup e restore
  └──────────────────────────────────────▶ RTO/RPO menores
```

Quanto **menor** RPO/RTO, **maior** o custo. Classifique os sistemas por **criticidade** (camadas) em vez de aplicar o máximo em tudo.

## 5. Estratégias de DR

| Estratégia | Como funciona | RTO | Custo | Exemplo |
|---|---|---|---|---|
| **Backup e restauração** | Backups em outro local; ao desastre, recria tudo e restaura | Horas a dias | Mais baixo | Cadastro, relatórios |
| **Pilot light** | Dados replicados e núcleo mínimo pronto; o resto é ligado na hora | Dezenas de minutos a horas | Baixo a médio | PCP, comercial |
| **Warm standby** | Versão reduzida **já rodando** em outro local | Minutos | Médio a alto | Prontuário, ordens críticas |
| **Multi-site ativo-ativo** | Dois ambientes completos servindo ao mesmo tempo | ~0 | Mais alto e mais complexo | Ledger, pagamentos |

Comece pelo mais simples que **cumpre o RTO/RPO** combinado.

## 6. Teste de restore: "backup que nunca foi restaurado não existe"

**Analogia do paraquedas:** a pior hora para descobrir que não abre é quando você pula.

O que testar, com calendário:
- **Restauração de arquivo/tabela** a cada mês (rápido).
- **Restauração completa do sistema** em ambiente separado a cada trimestre ou semestre, **medindo o tempo real** (esse é o seu RTO verdadeiro).
- **Verificação de integridade** (contagem de registros, hash, aplicação sobe e funciona).
- **Simulação de desastre** (game day) uma vez por ano, com o time seguindo o **runbook**.

Registre: data, quem, tempo gasto, problemas, correções. Se o restore leva 9 h e o RTO combinado é 4 h, **você descobriu o problema no momento certo**.

## 7. Backup de banco de dados

| Técnica | Como | Prós | Contras |
|---|---|---|---|
| **Dump lógico** (`pg_dump`, `mysqldump`) | Exporta os dados como SQL/formato lógico | Portável, simples, bom para bancos pequenos | Lento em bancos grandes; RPO igual ao intervalo |
| **Backup físico** (cópia dos arquivos, `pg_basebackup`) | Copia os arquivos do banco | Rápido para restaurar bancos grandes | Preso à versão/arquitetura |
| **PITR** (base + logs WAL/binlog) | Backup base + log contínuo | Restaura a **qualquer instante** (ex.: 1 min antes do DELETE errado) | Mais configuração |
| **Gerenciado pela cloud** | Backups automáticos + PITR do serviço | Pouco trabalho | Confirme retenção e **teste o restore** |

Exemplo de dump com credenciais **fora** do comando:

```bash
# Dump lógico do banco de PCP, comprimido, com data no nome.
# PGPASSWORD e PGHOST vêm do ambiente (ou do arquivo ~/.pgpass), nunca escritos no script.
pg_dump --host="$PGHOST" --username="$PGUSER" --format=custom \
  --file="pcp_$(date +%Y%m%d_%H%M).dump" "$PGDATABASE"

# Verificação mínima: lista o conteúdo do dump (se falhar, o arquivo está corrompido).
pg_restore --list "pcp_$(date +%Y%m%d_%H%M).dump" > /dev/null && echo "dump legível"
```

Pontos de atenção:
- **Consistência:** copie arquivos de banco "a quente" só com a técnica certa (snapshot consistente ou backup do próprio banco).
- **Criptografe** os backups e proteja as chaves (guarde-as separadas).
- **Arquivos de engenharia:** use armazenamento de objetos com **versionamento** (recupera arquivo apagado ou sobrescrito).
- **Operação destrutiva** (restaurar sobre produção): **faça antes uma cópia do estado atual** e confirme o alvo.

## 8. Retenção e LGPD

Retenção é equilíbrio entre **precisar recuperar** e **não guardar mais do que o necessário**.

| Tipo | Retenção típica (exemplo para discutir) |
|---|---|
| Backups operacionais | 7 a 35 dias |
| Backups mensais | 6 a 12 meses |
| Arquivamento legal/fiscal | Conforme exigência (por exemplo, prazos fiscais e trabalhistas) |

LGPD: quando um titular pede a **exclusão** de dados, eles continuam existindo nos backups até expirarem. Defina na política: **retenção máxima dos backups**, e como **reaplicar exclusões** após um restore. Prazos legais variam por tipo de dado: **valide com jurídico/DPO**.

## 9. Imutabilidade e ransomware

Ataque típico: o invasor criptografa a produção **e apaga os backups acessíveis**.

Defesas:
- **Backup imutável** (object lock/WORM) com período de retenção travado.
- **Conta/credencial separada** para backup, com permissões só de escrita (não de apagar).
- **Cópia offline ou em outra conta/região.**
- **MFA** e privilégio mínimo em quem administra backup.
- **Teste de restore a partir da cópia imutável.**
- Monitorar **picos de exclusão/criptografia** (alerta).

## 10. Plano de continuidade (BCP): e se o sistema não voltar logo?

Tecnologia não resolve sozinha. Pergunte: **como a fábrica opera sem o sistema por 4 horas?**

- **Modo contingência:** planilha/impressão das ordens do dia, formulário de papel para apontamento, etiquetas pré-impressas.
- **Quem decide** ativar a contingência e **quem comunica** o time.
- **Como reentrar os dados** depois (quem lança, em que ordem, quem confere).
- **Contatos e acessos de emergência** guardados **fora** do sistema que pode estar caído.

## 11. Exemplos de cálculo

### Sistema de PCP (RPO 1 h, RTO 4 h)

| Item | Decisão |
|---|---|
| Banco | Backup contínuo (WAL) + base diária → RPO de minutos |
| Aplicação | Imagem versionada + IaC (recria em minutos) |
| Estratégia DR | **Pilot light**: banco replicado em outra zona/região, aplicação desligada |
| Tempo estimado | Subir app (15 min) + promover banco (15 min) + DNS (15 min) + testes (30 min) ≈ **75 min** |
| Margem | RTO combinado 4 h → **folga de 2h45** |
| Contingência | Impressão automática das ordens do turno às 06:00 |
| Teste | Restore completo trimestral, medido |

### Ledger financeiro de fintech (RPO ~0, RTO 15 min)

| Item | Decisão |
|---|---|
| Banco | Replicação **síncrona** entre zonas + PITR |
| Estratégia DR | **Warm/ativo-ativo** em duas regiões (conforme exigência regulatória) |
| Backup | Imutável, criptografado, fora da conta principal |
| Riscos | Réplica síncrona aumenta latência: registre o trade-off em ADR |
| Teste | Game day semestral com failover real |

## Erros comuns

| Erro | Efeito |
|---|---|
| Achar que réplica é backup | Exclusão errada é replicada e some tudo |
| Nunca restaurar | Descobre-se o backup inútil no desastre |
| RPO/RTO definidos só pelo TI | Custo desalinhado com a dor do negócio |
| Backup no mesmo servidor/conta | Um incidente leva tudo |
| Chaves de criptografia perdidas | Backup indecifrável |
| Sem retenção definida | Custo e risco LGPD crescem |
| Aplicar o máximo de DR em tudo | Custo desnecessário |
| Sem plano de contingência da operação | Fábrica parada mesmo com o sistema "restaurável" |

## Exercícios

1. Defina RPO e RTO para 5 sistemas do fluxo (comercial, engenharia, PCP, logística, app mobile) justificando com o impacto no negócio.
2. Para o sistema de engenharia (arquivos 2D/3D), desenhe o esquema 3-2-1-1-0.
3. Calcule o tempo real de restore de um banco de 200 GB com link de 100 Mbps. (Dica: converta GB em Mb e divida pela taxa; some verificação e subida.)
4. Escreva um plano de contingência de 1 página para "PCP indisponível por 4 h".
5. Simule: alguém apagou uma tabela às 10:12. Qual técnica de backup permite restaurar até 10:11? Quais passos você seguiria antes de restaurar sobre produção?

## Para memorizar

- **Réplica ≠ backup.** Réplica mantém no ar; backup permite voltar no tempo.
- **RPO** = quanto dado perco; **RTO** = quanto tempo fico fora. Vêm do **negócio**.
- **3-2-1-1-0**, com uma cópia **imutável**.
- **Restore testado** ou não existe.
- Estratégia de DR proporcional à **criticidade**.
- Planeje também a **operação sem o sistema** (BCP).

Próximo: OPS-15 · Rede e edge no chão de fábrica
