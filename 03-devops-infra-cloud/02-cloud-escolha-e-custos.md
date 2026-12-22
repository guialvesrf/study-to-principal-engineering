# OPS-02 · Cloud: como escolher e como controlar custos

> **Resumo:** cloud não é "o computador de outra pessoa", é um **modelo de responsabilidade e de cobrança**. Escolher provedor e serviços sem entender região, lock-in e custos escondidos é a forma mais comum de gastar mais do que o previsto. Este estudo ensina a **comparar com critérios**, a **calcular** e a **registrar a decisão**.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-01).

## Glossário

| Termo | Em português claro |
|---|---|
| **Região** | Localização geográfica de um conjunto de datacenters (ex.: São Paulo) |
| **Zona de disponibilidade (AZ)** | Datacenter isolado dentro da região; usar 2+ protege contra falha de um |
| **IaaS** | Você aluga infraestrutura (VM, disco, rede) |
| **PaaS** | Você entrega código; a plataforma cuida do resto |
| **SaaS** | Software pronto, usado pelo navegador (e-mail, CRM) |
| **Responsabilidade compartilhada** | O provedor cuida **da** nuvem; você cuida **do que coloca nela** |
| **Lock-in** | Dependência que torna a saída cara |
| **Egress** | Tráfego de **saída** de dados da cloud (geralmente cobrado) |
| **FinOps** | Prática de gerir e otimizar custos de cloud |
| **TCO** | Custo total de propriedade (tudo que se gasta ao longo da vida) |
| **Rightsizing** | Ajustar o tamanho do recurso ao uso real |

## 1. Conceitos que sustentam tudo

### Região e zonas
```
Região "Brasil-Sudeste"
 ├── Zona A (datacenter 1)
 ├── Zona B (datacenter 2)
 └── Zona C (datacenter 3)
```
- **Uma zona** é mais barata, mas se cair, seu sistema cai.
- **Duas ou mais zonas** toleram a falha de um datacenter inteiro.
- **Duas regiões** protegem contra desastre regional (e custam bem mais).

**Escolha da região:** latência para os usuários, **onde os dados podem ficar** (LGPD, contratos), preço do serviço e disponibilidade do serviço naquela região.

### IaaS × PaaS × SaaS (analogia da pizza)
- **IaaS:** você compra os ingredientes e faz a pizza em casa (VM).
- **PaaS:** você leva a massa e eles assam (você entrega código).
- **SaaS:** você pede a pizza pronta (usa o software).

Quanto mais à direita, **menos trabalho e menos controle**.

### Responsabilidade compartilhada

| Camada | IaaS | PaaS | SaaS |
|---|---|---|---|
| Datacenter, hardware | Provedor | Provedor | Provedor |
| Sistema operacional | **Você** | Provedor | Provedor |
| Runtime e patches | **Você** | Provedor | Provedor |
| Aplicação | **Você** | **Você** | Provedor |
| **Dados e acessos** | **Você** | **Você** | **Você** |

> Mesmo em SaaS, **dados, usuários e permissões continuam sendo seus**. Vazamento por permissão mal configurada é o incidente de cloud mais comum.

## 2. Provedores: como comparar sem torcida

Provedores globais comuns: **AWS**, **Microsoft Azure**, **Google Cloud (GCP)**. Alternativas: provedores regionais e **VPS** (servidores virtuais de menor porte, como DigitalOcean, Hetzner, Locaweb, Oracle Cloud) e opções nacionais.

**Não existe "o melhor".** Existe o mais adequado para: seu time, seus sistemas, seus contratos e seu orçamento.

### Critérios de comparação

| Critério | Pergunta |
|---|---|
| **Conhecimento do time** | Quem já sabe operar? Quanto custa treinar? |
| **Serviços necessários** | Tem banco gerenciado, fila, objeto, observabilidade no nível que preciso? |
| **Região/localização** | Há região no Brasil/América do Sul? Latência da fábrica? |
| **Integração existente** | Já usamos Microsoft 365/Entra ID? (inclina para Azure) |
| **Preço e modelo de cobrança** | Previsível ou variável? Descontos por compromisso? |
| **Suporte e SLA** | Plano de suporte, SLA contratado, idioma |
| **Conformidade** | Certificações exigidas (ISO 27001, SOC 2) |
| **Saída (lock-in)** | Quanto custa migrar depois? |

## 3. Serviços equivalentes (referência)

| Necessidade | AWS | Azure | GCP | Alternativa simples |
|---|---|---|---|---|
| VM | EC2 | Virtual Machines | Compute Engine | VPS |
| Container gerenciado | ECS/Fargate | Container Apps | Cloud Run | Docker em VM |
| Kubernetes | EKS | AKS | GKE | K3s em VPS |
| PaaS de apps | Elastic Beanstalk / App Runner | App Service | App Engine | PaaS independente |
| Serverless | Lambda | Functions | Cloud Functions | n8n/cron em VM |
| Banco relacional gerenciado | RDS / Aurora | Azure Database | Cloud SQL | Postgres em VM + backup |
| Armazenamento de objetos | S3 | Blob Storage | Cloud Storage | MinIO/S3 compatível |
| Fila/mensageria | SQS / SNS | Service Bus | Pub/Sub | RabbitMQ |
| CDN | CloudFront | Front Door/CDN | Cloud CDN | Cloudflare |
| Identidade | IAM/Cognito | Entra ID | Cloud Identity | Keycloak |
| Monitoramento | CloudWatch | Monitor | Cloud Monitoring | Grafana + Prometheus |

Use isso só para se orientar. **Confirme nomes e recursos na documentação oficial**: eles mudam.

## 4. Lock-in: dependência é inevitável, o importante é saber o preço

**Analogia:** casar com um provedor não é errado, mas é bom saber **quanto custa o divórcio**.

| Nível de dependência | Exemplo | Custo de saída |
|---|---|---|
| Baixo | Containers, Postgres, S3-compatível, Terraform | Baixo a médio |
| Médio | Banco gerenciado proprietário, filas específicas | Médio |
| Alto | Funções serverless com eventos proprietários, banco NoSQL exclusivo, ferramentas de BI e IA fechadas | Alto (reescrita) |

**Como avaliar:**
1. Liste os serviços proprietários que você usará.
2. Para cada um, estime **horas de migração** se precisar sair.
3. Compare com o **benefício** de usá-lo (tempo ganho, custo operacional evitado).
4. Se o benefício vale mais que o custo de saída, aceite e **registre no ADR**.

**Estratégia prática:** padrões abertos (Postgres, containers, S3-compatível, OpenTelemetry) nas partes de **core**; serviços proprietários nas partes de **apoio**, onde o ganho é grande.

## 5. FinOps: gerir o custo desde o primeiro dia

### Práticas essenciais

| Prática | O que fazer |
|---|---|
| **Tags** | Etiquete todo recurso com `sistema`, `ambiente`, `responsavel`, `centro-de-custo` |
| **Orçamento e alertas** | Defina limite mensal e alertas em 50%, 80% e 100% |
| **Rightsizing** | Revise o uso real de CPU/RAM; reduza instâncias ociosas |
| **Desligar o que não usa** | Homologação e desenvolvimento fora do horário comercial |
| **Reservas/Savings Plans** | Compromisso de 1 a 3 anos para cargas **estáveis** (desconto significativo) |
| **Armazenamento em camadas** | Dados antigos em classes mais baratas (arquivo frio) |
| **Revisão mensal** | 30 minutos com o relatório de custos |

### Custos escondidos (os que surpreendem)

| Custo | Por que surpreende |
|---|---|
| **Egress** (saída de dados) | Baixar muitos arquivos grandes (CAD 3D) para a fábrica pode custar mais que o servidor |
| **Tráfego entre zonas/regiões** | Réplicas e chamadas entre serviços |
| **NAT gateway / IP público** | Cobrança por hora e por GB |
| **Logs e métricas** | Volume cresce sem controle |
| **Snapshots e backups esquecidos** | Acumulam por anos |
| **Ambientes de teste ligados** | Pagam 24h por dia |
| **Suporte premium** | Percentual sobre a fatura |
| **Licenças** (SO, banco) | Embutidas no preço de algumas VMs |

## 6. Como calcular (sem cravar preço de memória)

Preços de cloud mudam. **Nunca use um número de tabela antiga.** Use a **calculadora oficial** do provedor (AWS Pricing Calculator, Azure Pricing Calculator, Google Cloud Pricing Calculator) e a página de preços atualizada.

Passos:
1. **Liste os componentes:** compute, banco, armazenamento, rede, backup, observabilidade, suporte.
2. **Estime a quantidade** de cada um (horas, GB, GB trafegados).
3. **Insira na calculadora** e anote a data da consulta.
4. **Some 20% de margem** para itens esquecidos.
5. **Projete 12 e 36 meses** com crescimento esperado.
6. **Compare cenários:** sob demanda × reservado × alternativa.

### Planilha-modelo (valores fictícios, só estrutura)

| Item | Quantidade | Preço unitário (R$) | Mensal (R$) |
|---|---|---|---|
| VM aplicação (2 vCPU / 8 GB) | 1 | *consultar calculadora* | |
| Banco gerenciado | 1 | *consultar calculadora* | |
| Armazenamento de objetos | 2.000 GB | *consultar calculadora* | |
| Egress | 500 GB | *consultar calculadora* | |
| Backup | 1.000 GB | *consultar calculadora* | |
| Observabilidade | 1 | *consultar calculadora* | |
| **Subtotal** | | | |
| **Margem 20%** | | | |
| **Total** | | | |

Dica: converta o dólar para real com uma **cotação de referência com folga** e registre a premissa, porque a cobrança costuma ser em USD.

## 7. TCO: cloud × on-prem (comparar de forma honesta)

| Componente | On-prem | Cloud |
|---|---|---|
| Hardware | Compra + reposição a cada 4-5 anos | Embutido |
| Energia, refrigeração, espaço | Sim | Embutido |
| Rede e link | Sim | Parcialmente |
| Licenças | Sim | Embutidas ou separadas |
| **Pessoas (administração, plantão)** | **Frequentemente o maior custo** | Reduzido, mas existe |
| Backup e DR | Você constrói | Serviços prontos |
| Capacidade ociosa | Você paga mesmo parado | Paga pelo uso |
| Custo de errar o tamanho | Alto (hardware já comprado) | Baixo (ajusta) |

**Conclusão típica:** para cargas **pequenas e variáveis**, cloud costuma vencer. Para cargas **grandes, estáveis e previsíveis** por muitos anos, on-prem ou colocation pode vencer. Sempre inclua **pessoas** na conta e o custo de **indisponibilidade**.

## 8. Soberania de dados e LGPD

- A LGPD não proíbe usar cloud no exterior, mas exige **base legal e salvaguardas** para transferência internacional.
- **Dados sensíveis** (saúde, biometria) pedem cuidado extra: criptografia, controle de acesso, registro de operações.
- Contratos com clientes podem exigir **dados no Brasil**.
- Escolha de região deve constar no **ADR** e ser **validada com jurídico/DPO**.

> Esta seção é informação geral. Questões jurídicas e de conformidade devem ser validadas com o setor responsável.

## 9. Processo de escolha (matriz ponderada + ADR)

1. Defina as **características prioritárias** (SIS-01).
2. Escolha 6 a 8 **critérios** e dê um **peso** (1 a 5).
3. Dê **nota** (1 a 5) a cada opção por critério.
4. Calcule: soma(peso × nota).
5. Faça um **spike** com a opção líder (SIS-11) para validar os pontos de risco.
6. Registre em **ADR** (SIS-03), com custos estimados, alternativas rejeitadas e gatilho de revisão.

### Exemplo (fictício)

| Critério | Peso | Provedor A | Provedor B | VPS próprio |
|---|---|---|---|---|
| Conhecimento do time | 5 | 3 | 2 | 4 |
| Serviços gerenciados | 4 | 5 | 5 | 2 |
| Custo previsível | 4 | 3 | 3 | 5 |
| Região no Brasil | 4 | 5 | 4 | 5 |
| Facilidade de saída | 3 | 3 | 3 | 5 |
| Suporte | 3 | 4 | 4 | 2 |
| **Total** | | **85** | **76** | **84** |

A diferença entre 85 e 84 é **empate técnico**. Nesse caso, decida pelo critério mais crítico ou faça o spike.

## Erros comuns

| Erro | Efeito |
|---|---|
| Escolher o provedor "mais famoso" | Pagar por serviços que não usa |
| Não colocar tags nem orçamento | Fatura-surpresa e ninguém sabe de quem é |
| Ignorar egress | Custo explode com arquivos grandes |
| Deixar ambientes de teste ligados | 30% de desperdício |
| Evitar qualquer lock-in | Reinventar tudo e perder tempo |
| Comparar só preço de VM | TCO real fica distorcido |
| Região escolhida sem olhar LGPD/contrato | Retrabalho e risco |

## Exercícios

1. Monte a planilha da seção 6 para um sistema de engenharia com 2 TB de arquivos CAD e 30 usuários baixando arquivos. Identifique onde o egress pode pesar.
2. Aplique a matriz ponderada da seção 9 para a sua realidade e escolha entre duas opções. O que mudaria o resultado?
3. Liste 5 recursos que você marcaria com tag e quais tags usaria.
4. Quais serviços de um desenho de arquitetura têm **alto lock-in**? Vale o benefício?
5. Escreva um ADR de 8 linhas: "Hospedar o sistema comercial na região do Brasil".

## Para memorizar

- Região e zonas definem disponibilidade, latência e **onde os dados ficam**.
- Responsabilidade compartilhada: **os dados e acessos são sempre seus**.
- Compare por **critérios**, não por marca.
- Lock-in tem preço: **estime e registre**.
- FinOps começa no dia 1: tags, orçamento, alertas, revisão mensal.
- Preço: **calculadora oficial**, nunca de memória.

Próximo: OPS-03 · CI/CD, ambientes e IaC
