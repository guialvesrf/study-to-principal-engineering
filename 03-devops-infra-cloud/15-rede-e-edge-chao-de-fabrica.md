# OPS-15 · Rede e edge no chão de fábrica

> **Resumo:** em sistemas industriais, o computador raramente é o problema; a **rede e o ambiente** são. Internet instável, equipamentos antigos, impressoras de etiqueta, coletores de dados e vendedores em campo sem sinal. Este estudo dá a base de rede que um arquiteto precisa e mostra como desenhar para **continuar funcionando quando a conexão falha**.

**Tempo estimado:** 2h · **Pré-requisito:** nenhum (ajuda ter lido OPS-01).

## Glossário

| Termo | Em português claro |
|---|---|
| **IP** | Endereço de uma máquina na rede |
| **DNS** | "Lista telefônica" que converte nome (`pcp.empresa.com`) em IP |
| **Porta** | "Número da janela" de um serviço na máquina (HTTPS = 443) |
| **TLS/HTTPS** | Criptografia da comunicação |
| **Firewall** | Filtro que permite ou bloqueia tráfego |
| **VPN** | Túnel criptografado entre redes/dispositivos |
| **Proxy reverso** | Porteiro que recebe as requisições e repassa ao sistema certo |
| **Latência** | Tempo de ida e volta de um pacote |
| **Largura de banda** | Quantidade de dados por segundo que o link suporta |
| **VLAN** | Rede virtual separada dentro da mesma infraestrutura física |
| **Edge** | Processamento perto de onde o dado nasce (na fábrica) |
| **Offline-first** | Aplicação que funciona sem internet e sincroniza depois |
| **MQTT / OPC UA** | Protocolos de comunicação industrial/IoT |
| **CLP (PLC)** | Controlador lógico programável que comanda máquinas |

## 1. Fundamentos de rede para arquitetos

**Analogia do prédio:** o IP é o endereço do prédio; a porta é o número do apartamento; o DNS é o porteiro que sabe onde mora o "Fulano"; o firewall é a portaria que decide quem entra; o TLS é a conversa em código para que ninguém escute no corredor.

| Conceito | O que o arquiteto precisa saber | Cuidado típico |
|---|---|---|
| **IP/sub-redes** | Redes separadas (ex.: escritório, fábrica, servidores) | Conflito de faixas de IP ao conectar redes |
| **DNS** | Nomes estáveis em vez de IPs soltos | TTL alto atrasa o failover; DNS fora = "tudo fora" |
| **TLS** | Certificado válido e renovado automaticamente | **Certificado vencido derruba sistemas** |
| **Portas** | Exponha o mínimo (443); banco nunca na internet | Banco aberto na internet é incidente garantido |
| **Firewall** | Regras de entrada e saída, "negar por padrão" | Regras acumuladas sem dono |
| **Proxy reverso** | TLS, roteamento, limites, logs em um ponto | Ponto único: precisa de HA |
| **VPN** | Acesso seguro a redes internas | VPN com acesso total à rede é risco |
| **Latência** | Tempo de ida e volta; afeta chamadas em série | Muitas chamadas pequenas pela WAN ficam lentas |
| **Largura de banda** | Arquivos grandes (CAD) pedem planejamento | Link da fábrica saturado por downloads |

### Latência × banda (a confusão mais comum)
- **Banda** é o tamanho do cano; **latência** é a distância.
- Baixar 1 GB depende da **banda**. Fazer 200 chamadas pequenas em sequência depende da **latência**: com 100 ms cada, são 20 s.
- Solução comum: **agrupar chamadas** (batch), cache local, ou aproximar o servidor de quem usa.

## 2. Segmentação de rede

Separar a rede em **zonas** limita o estrago de um problema.

```
Internet
   │
[Firewall]──── DMZ (proxy reverso, VPN)
   │
   ├── Rede corporativa (escritório, ERP, comercial)
   ├── Rede de servidores (aplicações, bancos)
   └── Rede industrial / chão de fábrica (máquinas, CLPs, coletores, impressoras)
```

Princípios:
- **Rede industrial isolada** da corporativa e da internet; passagem só por pontos controlados (gateway).
- **Mínimo necessário** entre zonas (ex.: o servidor edge fala com os CLPs na porta X e nada mais).
- Máquinas antigas e **sem atualização** ficam em segmento próprio, sem acesso à internet.
- Wi-Fi de visitantes **nunca** na mesma rede dos sistemas.

## 3. Acesso remoto seguro

| Prática | Por quê |
|---|---|
| **VPN ou acesso zero trust** com MFA | Sem expor serviços na internet |
| **Acesso por perfil** (privilégio mínimo) | Fornecedor vê só o equipamento dele |
| **Contas nominais**, nunca compartilhadas | Rastreabilidade |
| **Acesso temporário** para terceiros e registro de sessão | Auditoria |
| **Bastion/jump host** para administrar servidores | Um ponto controlado de entrada |
| **Sem RDP/SSH/banco abertos na internet** | Alvo principal de ataques |

## 4. O problema do chão de fábrica

Realidade comum:
- Link de internet **cai** ou oscila.
- Sinal de Wi-Fi com **zonas mortas** entre máquinas e galpões.
- Equipamentos **antigos** (sem TLS, sem atualização).
- Operadores precisam **continuar produzindo** se a internet cair.
- Quem para a linha por causa de um sistema na nuvem paga caro.

Pergunta de desenho: **"se a internet cair por 4 horas, o que precisa continuar funcionando?"**

| Função | Pode parar? | Precisa de |
|---|---|---|
| Apontamento de produção no posto | **Não** | Edge local / offline-first |
| Impressão de etiqueta de expedição | **Não** | Servidor local de impressão |
| Visualizar desenho de engenharia | Idealmente não | Cache local dos arquivos do dia |
| Planejamento do PCP para a semana | Pode esperar | Nuvem |
| Relatório gerencial | Pode esperar | Nuvem |

## 5. Edge (servidor local) + nuvem

```
┌──────────── FÁBRICA ───────────────┐          ┌────── NUVEM ───────┐
│ Postos / coletores / impressoras   │          │ Sistemas centrais  │
│        │                           │          │ (comercial, PCP,   │
│   [Servidor edge]  ◀───── sincroniza ───────▶ │  engenharia, BI)   │
│  (fila local + banco local)        │ (quando  │                    │
│        │                           │  há link)│                    │
│   Máquinas / CLPs                  │          └────────────────────┘
└────────────────────────────────────┘
```

O edge:
- Recebe apontamentos, imprime etiquetas, guarda tudo em **fila/banco local**.
- **Sincroniza** com a nuvem quando a conexão existe (e **reenvia** se falhar).
- Mantém uma **cópia local** do que o chão precisa (ordens do dia, desenhos liberados).
- É **pequeno e simples**: não replique a nuvem inteira na fábrica.

Trade-offs:
- (+) Operação resiliente, baixa latência para equipamentos.
- (−) Mais um ambiente para atualizar, monitorar e fazer backup.
- (−) Dados em dois lugares: surgem **conflitos** e é preciso regra de **fonte da verdade** (veja seção 7).

Decisão relacionada: se a ordem de produção "nasce" na nuvem, o **edge consome** cópias de leitura; se o apontamento "nasce" no chão, a **nuvem recebe** os eventos. Definir **quem é dono de cada dado** evita a maior parte dos conflitos.

## 6. Integração com máquinas, CLPs e IoT (conceitos)

| Protocolo/padrão | O que é | Uso típico |
|---|---|---|
| **OPC UA** | Padrão industrial para ler/escrever dados de máquinas e CLPs, com segurança e modelo de dados | Ler contador de peças, estado, alarmes |
| **MQTT** | Mensageria leve **publish/subscribe** | Sensores e telemetria, links instáveis |
| **Modbus** | Protocolo industrial antigo e simples | Equipamentos legados |
| **REST/HTTP** | APIs comuns | Sistemas modernos |
| **Arquivo/serial** | Máquinas legadas que geram arquivo ou usam porta serial | Conversores (gateways) |

Arquitetura típica:

```
Máquina/CLP ──(OPC UA / Modbus)──▶ Gateway/edge ──(MQTT/HTTP)──▶ Fila ──▶ Sistema PCP
```

Cuidados:
- **Somente leitura** por padrão. Escrever em CLP é decisão de engenharia e segurança, não de TI.
- **Segurança industrial:** equipamentos antigos têm pouca ou nenhuma autenticação: **isole** a rede.
- **Qualidade de dados:** relógios dessincronizados, leituras repetidas e ruído. Use **NTP** (sincronização de hora) e trate duplicatas.
- **Identificadores estáveis** de máquina/posto/ordem.
- Valide com a **engenharia de automação** antes de qualquer conexão a CLP.

## 7. App mobile para vendedores em campo (offline, sync, conflito)

Cenário: vendedor visita cliente em área rural sem sinal, registra pedido e cadastro.

### Princípios offline-first
1. **Banco local** no aparelho (SQLite).
2. **Gravar localmente primeiro**, enviar depois (fila de operações pendentes).
3. **Mostrar o estado** ("pendente de envio", "sincronizado").
4. **Reenvio com idempotência**: o mesmo pedido enviado duas vezes não pode virar dois pedidos.
5. **Sincronização incremental**: baixa só o que mudou (catálogo, preços, clientes do vendedor).

### Idempotência na prática

```ts
// O app gera o ID do pedido NO APARELHO (UUID) antes de enviar.
// Se o envio repetir (rede caiu depois de enviar), o servidor reconhece e ignora a duplicata.
type PedidoOffline = {
  idLocal: string;          // UUID gerado no aparelho: chave de idempotência
  clienteId: string;
  itens: { produtoId: string; quantidade: number }[];
  criadoEm: string;         // ISO 8601
};

// Servidor (esboço): INSERT ... ON CONFLICT (id_local) DO NOTHING
// Consulta parametrizada: nunca concatenar valores no SQL.
const sql = `
  INSERT INTO pedidos (id_local, cliente_id, criado_em)
  VALUES ($1, $2, $3)
  ON CONFLICT (id_local) DO NOTHING
`;
```

### Conflitos de sincronização

| Situação | Estratégia | Exemplo |
|---|---|---|
| Dado que só uma pessoa altera | **Última escrita vence** | Anotações do vendedor |
| Dado crítico alterado em dois lugares | **Regra de negócio** ou **revisão manual** | Preço mudou no servidor enquanto o vendedor estava offline |
| Dado com dono claro | **Fonte da verdade no servidor** | Tabela de preços, estoque |
| Registros somente de acréscimo | **Sem conflito** (eventos) | Visitas, pedidos novos |

Exemplo: vendedor fechou pedido com **preço antigo** em campo. A regra deve estar **decidida com o negócio**: honrar o preço do momento do pedido (se o app gravou a versão da tabela), ou revalidar e pedir aprovação. Registre isso como regra, não como detalhe técnico.

### Outros cuidados
- **Aparelho perdido:** dados criptografados no aparelho, bloqueio e **limpeza remota** (MDM).
- **Dados sensíveis** de clientes: guarde só o necessário (LGPD).
- **Versões antigas do app** convivendo com o servidor novo: **API versionada** (OPS-03).
- **Prazo de validade** de dados offline (preços e estoque do dia).

## 8. Impressoras de etiqueta, coletores e leitores de código de barras

| Equipamento | Como integra | Cuidado |
|---|---|---|
| **Leitor de código de barras (USB/bluetooth)** | Age como teclado: digita o código | Foco do campo de entrada; ruído |
| **Coletor de dados (Android industrial)** | App nativo/PWA com leitor integrado e Wi-Fi | **Wi-Fi com cobertura**; app offline-first |
| **Impressora de etiquetas (Zebra, TSC etc.)** | Comandos ZPL/TSPL por rede (porta 9100), USB ou driver | Impressão **pelo servidor local**; fila e reimpressão; template versionado |
| **Balança** | Serial/rede | Conversor e calibração |

Boas práticas:
- Impressão por **serviço local** (edge) que recebe jobs, guarda em fila e **reimprime** se falhar.
- **Template de etiqueta versionado** (como código).
- **Registro** de quem imprimiu o quê e quando (rastreabilidade).
- **IP fixo ou reserva DHCP** para impressoras e equipamentos.
- Códigos com **dígito verificador** e padrão (Code 128, GS1-128, QR) acordado com logística e clientes.

## 9. Cenários de falha e planos B

| Falha | Impacto | Plano B |
|---|---|---|
| **Link de internet cai** | Sem nuvem | Edge opera; sincroniza depois; **link redundante** (4G/segundo provedor) |
| **Servidor edge cai** | Apontamento e etiquetas param | **Segundo edge/cópia pronta**, procedimento em papel, restauração documentada |
| **Wi-Fi com falha em uma área** | Coletores sem conexão | Modo offline no coletor; revisão de cobertura |
| **Impressora para** | Expedição trava | Impressora reserva; reimpressão por outro posto |
| **DNS ou certificado com problema** | Sistemas "fora" | Monitorar vencimento; renovação automática; DNS secundário |
| **Queda de energia** | Tudo para | **Nobreak** com autonomia para desligamento seguro; geradores para o crítico |
| **Ransomware na rede corporativa** | Risco de propagação | Segmentação; backup imutável (OPS-14) |
| **Sincronização gera conflito** | Dados divergentes | Regras de fonte da verdade; fila de revisão; alerta |
| **Máquina envia leitura errada** | Dado ruim no PCP | Validações e limites; alerta de anomalia |

Teste periodicamente: **desligue o link de teste** e observe o que continua funcionando (conceito de teste de caos, OPS-10).

## 10. Checklist de arquitetura para uma unidade industrial

- [ ] Rede industrial segmentada da corporativa.
- [ ] Acesso remoto por VPN/zero trust, com MFA e contas nominais.
- [ ] Link redundante para as funções críticas.
- [ ] Servidor edge com fila local, banco local, backup e monitoramento.
- [ ] Nobreak dimensionado.
- [ ] Impressão e apontamento funcionando **sem internet**.
- [ ] Cobertura de Wi-Fi testada nos pontos de coleta.
- [ ] Certificados com renovação automática e alerta.
- [ ] Regra de **fonte da verdade** de cada dado definida.
- [ ] Plano de contingência em papel e treinamento do turno.

## Erros comuns

| Erro | Efeito |
|---|---|
| Sistema de apontamento 100% dependente da internet | Linha para quando o link cai |
| Máquinas na mesma rede dos computadores do escritório | Um vírus chega às máquinas |
| Banco ou RDP exposto à internet | Invasão |
| Certificado vencido sem alerta | Todos os sistemas "caem" |
| Offline sem idempotência | Pedido duplicado ao reenviar |
| Sem regra de conflito | Dados divergentes silenciosos |
| Escrever em CLP sem a engenharia | Risco físico e de segurança |
| Impressão direta da nuvem para a impressora | Falha a cada queda de link |

## Exercícios

1. Desenhe o diagrama de rede de uma fábrica com escritório, servidores e chão de fábrica, indicando onde ficam o firewall, o edge e a VPN.
2. Para o fluxo "pedido aprovado → ordem de produção → apontamento → expedição", marque o que precisa funcionar **sem internet** e o que pode esperar.
3. Projete a sincronização do app dos vendedores: quais tabelas descem (catálogo, preços, clientes), quais sobem (pedidos, visitas) e qual a regra para preço alterado durante o offline.
4. Calcule: 150 chamadas sequenciais com 120 ms de latência cada levam quanto tempo? Como reduziria?
5. Liste 6 perguntas que você faria à engenharia de automação antes de integrar a leitura de uma máquina.

## Para memorizar

- **Latência** ≠ **banda**; chamadas em série sofrem com latência.
- Segmente a rede; **isole o chão de fábrica**.
- Pergunta-guia: **"e se a internet cair 4 horas?"**
- **Edge** mantém a operação; defina **fonte da verdade** de cada dado.
- Offline-first = gravar local, **idempotência**, sincronização incremental.
- Máquinas: **somente leitura** até a engenharia aprovar; protocolos como OPC UA e MQTT.
- Impressão e apontamento passam por **serviço local**.

Próximo: OPS-16 · Supply chain de software e SBOM
