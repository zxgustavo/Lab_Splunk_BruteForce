#  Lab: Detecção de Ataques Brute Force com Splunk SIEM

Laboratório prático focado na implementação de detecção de ameaças, monitorando tentativas de intrusão via protocolo RDP. O projeto abrange desde a simulação do ataque de brute force até a auditoria, ingestão e automação de alertas usando o splunk.

---

## 1. Arquitetura do Laboratório

A infraestrutura foi montada em ambiente virtual para simular uma rede isolada. Foquei em garantir que o fluxo de dados entre as instâncias fosse eficiente e monitorado.

### Instâncias Utilizadas:
* **Vítima :** Windows Server 2022 (IP: 10.0.2.5)
* **Atacante :** Kali Linux (IP: 10.0.2.4)
* **SIEM:** Splunk Enterprise (Indexer & Search Head)

### Configuração de Rede e Conectividade
Durante a fase inicial, identifiquei um problema de conectividade onde as VMs recebiam IPs na faixa APIPA (`169.254.x.x`), impedindo a comunicação.

**Solução:** Implementei uma **NAT Network** manual no VirtualBox (Sub-rede: `10.0.2.0/24`). Isso garantiu que o atacante "enxergasse" o alvo e que o tráfego de logs pudesse ser encaminhado corretamente para o SIEM.

---

## 2. Auditoria e Hardening (Windows)

Para que o SIEM possa detectar o ataque, o Sistema Operacional precisa estar configurado para registrar falhas de autenticação.

### Política de Auditoria Local
Utilizei o `secpol.msc` para ativar a telemetria necessária:
* **Caminho:** Políticas Locais > Política de Auditoria > Logon de Auditoria.
* **Configuração:** Ativado para **Falhas (Failure)**.
* **Objetivo:** Gerar o **Event ID 4625** (Falha de Logon), permitindo o rastreamento de tentativas de força bruta.

> [!TIP]
> **Evidência:** > ![Configuração de Auditoria](images/01_auditoria_config.png)
> *Legenda: Janela de Auditoria de Logon configurada para registrar eventos de falha.*

---

## 3. Ingestão de Dados (Splunk)

Com os logs sendo gerados no Windows, o próximo passo foi garantir que eles chegassem ao Splunk para análise em tempo real.

### Splunk Universal Forwarder
Instalei e configurei o **Universal Forwarder** no Windows Server para atuar como o agente de coleta:
* **Configuração de Saída:** Apontei o tráfego para o IP do Indexer (Host) na porta padrão `9997`.
* **Monitoramento de Eventos:** Configurei o agente para monitorar especificamente os logs de **Segurança do Windows**.

### 🗄️ Configuração no Indexer (Splunk)
No servidor Splunk, realizei as seguintes preparações:
* **Habilitação do Receptor (Receiver):** Ativei a escuta na porta `9997`.
* **Criação do Índice:** Criei um índice dedicado chamado `win_log` para segregar os dados do laboratório, facilitando a busca e otimizando a performance das consultas.

> [!TIP]
> **Evidência:** > ![Recebimento de Dados](images/02_splunk_indexing.png)
> *Legenda: Verificação dos primeiros logs chegando ao índice win_log via porta 9997.*

---

## 4. Simulação de Ataque (Red Team)

Com o ambiente de monitoramento operante, utilizei o **Kali Linux** para simular um ataque real de força bruta, visando identificar vulnerabilidades no protocolo RDP.

### Execução com Hydra
A ferramenta escolhida foi o **Hydra**, devido à sua eficiência em ataques de dicionário contra serviços de rede.
* **Alvo:** `10.0.2.5` (Windows Server)
* **Protocolo:** RDP (Porta 3389)
* **Estratégia:** Ataque de dicionário contra a conta `administrador`.

**Comando utilizado:**
`bash
hydra -l administrador -P /usr/share/wordlists/rockyou.txt rdp://10.0.2.5`

> [!CAUTION]
> **Evidência:** > ![Hydra Rodando](images/03_hydra_attack.png)
> *Legenda: Terminal do Kali Linux demonstrando as tentativas sequenciais de logon via Hydra.*

---

## 5. Análise de Dados e Automação de Alertas

Com o ataque em andamento e os logs sendo ingeridos, a fase final consistiu em transformar os dados brutos em alertas acionáveis.

### Consultas em SPL (Splunk Search Processing Language)
Desenvolvi consultas para filtrar especificamente as falhas de logon geradas pelo ataque:
* **Busca:** `index="win_log" EventCode=4625`
* **Foco:** Identificar a origem do ataque e o volume de tentativas.

### Automação de Alerta
Para evitar a fadiga de alertas , implementei uma lógica de limiar e supressão:
1. **Trigger:** Disparar quando o número de resultados for **maior que 10** em um intervalo de **1 minuto**.
2. **Throttling:** Supressão de novos alertas por **5 minutos** após o primeiro disparo, garantindo que o SOC receba notificações consolidadas.
3. **Tipo:** Alerta agendado via Cron (`* * * * *`) para máxima precisão na varredura.

> [!IMPORTANT]
> **Resultado Final:** > ![Alerta Disparado](images/04_alert_splunk.png)
> *Legenda: Painel de Triggered Alerts demonstrando a detecção automática do ataque de força bruta.*

---

## Conclusão

Este laboratório validou o ciclo completo de monitoramento de segurança:
* **Visibilidade:** Através da auditoria correta do OS.
* **Centralização:** Usando agentes de transporte de logs.
* **Detecção:** Criando inteligência sobre dados brutos para identificar ameaças em tempo real.
