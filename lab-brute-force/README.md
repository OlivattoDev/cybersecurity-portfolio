# 🛡️ Home SOC Lab — Detecção de Brute-Force (SSH & RDP) e Resposta Automática com Wazuh

Laboratório doméstico de segurança, isolado em rede virtual, construído para simular um cenário real de ataque, detecção e resposta automatizada, usando Wazuh como plataforma de SIEM/XDR open-source.

## 📌 Sobre o projeto

Este projeto implementa um laboratório de Segurança da Informação utilizando **Wazuh SIEM/XDR**, com o objetivo de:

- Detectar tentativas de força bruta (brute-force) contra autenticação **SSH** e **RDP**
- Correlacionar múltiplas falhas de autenticação através de uma regra customizada
- Executar uma **resposta automática** (Active Response) que desabilita temporariamente a conta local atacada
- Reativar a conta automaticamente após um período de timeout, sem intervenção manual

O ambiente foi construído com três máquinas virtuais isoladas numa rede privada (sem exposição à rede doméstica real), demonstrando na prática um fluxo completo de **monitoramento → detecção → resposta → recuperação** diante de um incidente de segurança.

Este projeto faz parte da minha transição de carreira de Analista de Suporte de TI (Infraestrutura & Cloud) para Cibersegurança, servindo como evidência prática de habilidades de SOC, hardening, detection engineering e resposta a incidentes.

## 🎯 Objetivos

- Implementar um ambiente de monitoramento com Wazuh (SIEM/XDR)
- Integrar um agente Windows ao Wazuh Manager
- Monitorar eventos de segurança relacionados à autenticação SSH e RDP
- Identificar múltiplas falhas de autenticação em um intervalo de tempo
- Criar uma regra personalizada para detecção de força bruta
- Utilizar o MITRE ATT&CK para classificar a técnica identificada
- Desenvolver uma resposta ativa (Active Response) personalizada em PowerShell
- Desabilitar automaticamente uma conta local após a detecção do ataque
- Implementar a reativação automática da conta após o timeout configurado
- Validar o funcionamento utilizando Hydra e ncrack a partir do Kali Linux

## 🏗️ Arquitetura

```
┌────────────────────────────────────────────────────────────────┐
│              VirtualBox - Internal Network                     │
│                    "labsec" (192.168.56.0/24)                  │
│                                                                │
│   ┌──────────────┐       ┌───────────────┐      ┌─────────────┐│
│   │ Kali Linux   │─────▶  Wazuh Manager  ◀──── │   Windows   ││
│   │ (Atacante)   │ ssh/  │   + Dashboard │wazuh │    Alvo     ││
│   │ 192.168.56.20│ rdp   │ 192.168.56.10 │agent │192.168.56.30││
│   │              │ brute │               │      │             ││
│   └──────────────┘       └───────────────┘      └─────────────┘│
│         │                                            │         │
└─────────┼────────────────────────────────────────────┼─────────┘
          │ (NAT - saída p/ internet, updates)         │
          ▼                                            ▼
      Internet                          (Isolado - sem NAT durante o ataque)
```

**Tipo de rede:** VirtualBox Internal Network — escolhida deliberadamente por não criar nenhuma interface no host nem permitir roteamento externo, garantindo isolamento total entre o laboratório e a rede doméstica real.

### Fluxo de funcionamento (detecção → resposta → recuperação)

```
KALI LINUX (atacante)
      │  Hydra / ncrack — tentativas SSH/RDP
      ▼
WINDOWS 11 (alvo)
      │  Evento de segurança (Event ID 4625 - logon falhou)
      │  Wazuh Agent (Agent ID: 001)
      ▼
UBUNTU SERVER — Wazuh Manager
      │  Wazuh Analysis Engine
      │  Regra 100100 — Brute Force (MITRE T1110)
      ▼
ACTIVE RESPONSE
      │  lock-account.cmd → lock-account.ps1
      ▼
WINDOWS 11
      │  Desabilita a conta local atacada
      │  Timeout: 600 segundos (10 minutos)
      ▼
Reativação automática da conta (comando DELETE)
```

## 🧰 Stack e ferramentas utilizadas

| Tecnologia | Função |
| --- | --- |
| Wazuh 4.14.7 (all-in-one) | SIEM/XDR — manager, indexer, dashboard, análise e Active Response |
| Ubuntu Server | Hospedagem do Wazuh Manager — `192.168.56.10` |
| Windows 11 Home → Pro | Máquina-alvo: agente Wazuh, servidor OpenSSH e RDP — `192.168.56.30` |
| Kali Linux 2026.1 | Máquina atacante: reconhecimento e simulação de força bruta |
| Hydra 9.7 | Simulação de força bruta contra SSH |
| ncrack | Simulação de força bruta contra RDP |
| PowerShell 5.1 | Desenvolvimento da resposta automatizada (Active Response) |
| Windows Event Viewer | Registro dos eventos de segurança (Event ID 4625) |
| XML | Configuração de regras, decoders e active-response do Wazuh |
| MITRE ATT&CK | Classificação da técnica identificada (T1110 — Brute Force) |

> O host alvo começou na edição **Home** (usada no primeiro ataque, via SSH) e recebeu upgrade para **Pro** posteriormente, para viabilizar o servidor RDP usado no segundo ataque.
> 

## ⚙️ 1. Preparação do ambiente

### 1.1 Rede

- Criada uma **Internal Network** dedicada no VirtualBox (`labsec`), isolando as três VMs entre si e do restante da rede doméstica
- IPs estáticos definidos manualmente (sem DHCP) em cada VM:
    - Kali: `nmtui` → `192.168.56.20/24`
    - Wazuh manager (Ubuntu Server): `netplan` → `192.168.56.10/24`
    - Windows alvo: `New-NetIPAddress` (PowerShell) → `192.168.56.30/24`
- Um segundo adaptador NAT foi usado **temporariamente** em cada VM sempre que era necessário baixar pacotes/atualizações, sendo removido em seguida para preservar o isolamento do ambiente

### 1.2 Wazuh Manager — Ubuntu Server

Instalado via script oficial all-in-one:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Comandos úteis de administração:

```bash
sudo /var/ossec/bin/wazuh-control status      # status de todos os componentes
sudo /var/ossec/bin/wazuh-control stop/start  # preferível ao systemctl em VMs com poucos recursos
sudo /var/ossec/bin/agent_control -l          # listar agentes conectados
```

Dashboard acessado remotamente através de **túnel SSH** a partir do Kali (já que a porta 443 do manager não é exposta fora da rede isolada):

```bash
ssh -L 8443:localhost:443 ubuntu@192.168.56.10
# Acesso via navegador do Kali: https://localhost:8443
```

### 1.3 Agente no host Windows

```
Sistema: Windows 11 Pro | Nome do agente: AlvoWindows | Agent ID: 001 | IP: 192.168.56.30
```

1. Habilitado o **OpenSSH Server** nativo do Windows:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

Configurações de autenticação verificadas com `sshd -T` (`passwordauthentication yes`, `pubkeyauthentication yes`), e conectividade validada a partir do Kali com `nc -vz 192.168.56.30 22`.

1. Agente Wazuh instalado via comando gerado pelo próprio dashboard (**Agents → Deploy new agent**)
2. Configuração customizada em `ossec.conf` para monitorar o canal de eventos do OpenSSH, que **não é monitorado por padrão** pelo agente:

```xml
<localfile>
  <location>OpenSSH/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

1. Coleta do log de execução das respostas ativas, para auditoria:

```xml
<localfile>
  <location>active-response\active-responses.log</location>
  <log_format>syslog</log_format>
</localfile>
```

## 🎯 2. Ataque 1 — Brute-force via SSH

**Reconhecimento:**

```bash
nmap -sV -O 192.168.56.30          # varredura inicial de serviços/SO
nmap -sS -p- 192.168.56.30         # varredura completa das 65535 portas
nmap -sV -p 22 192.168.56.30       # confirmação do serviço SSH
```

**Ataque de força bruta:**

```bash
hydra -l wazuh_teste -P ~/laboratorio-wazuh/senhas.txt -t 1 -V -f ssh://192.168.56.30
```

| Parâmetro | Descrição |
| --- | --- |
| `-l` | Define o usuário utilizado no teste |
| `-P` | Arquivo com a lista de senhas |
| `-t 1` | Executa uma tarefa por vez (evita sobrecarregar o `sshd`) |
| `-V` | Exibe as tentativas realizadas em tempo real |
| `-f` | Interrompe a execução ao encontrar uma credencial válida |

## 🎯 3. Ataque 2 — Brute-force via RDP

Depois de validar o cenário SSH, o host alvo recebeu upgrade para **Windows 11 Pro** especificamente para habilitar o servidor RDP (indisponível na edição Home) e ampliar a cobertura do lab para um segundo protocolo amplamente visado em ambientes corporativos reais (fortemente associado a incidentes de ransomware).

```powershell
Get-NetFirewallRule -DisplayGroup "Área de Trabalho Remota" | Select DisplayName, Enabled, Profile
```

As regras de firewall de RDP já vêm habilitadas por padrão para todos os perfis de rede (`Profile: Any`), diferente do que ocorreu com o OpenSSH no primeiro ataque.

```bash
nmap -sV -p 3389 192.168.56.30     # confirmação do serviço RDP (ms-wbt-server)
ncrack -vv --user windows -P senhas_teste.txt rdp://192.168.56.30
```

## 🧠 4. Detection Engineering — Regra customizada de correlação

Além das regras padrão do Wazuh (que já classificam falhas individuais de login), foi criada uma **regra de correlação própria**, capaz de detectar o *padrão* de um ataque de força bruta — múltiplas falhas em curto espaço de tempo — em vez de depender apenas de eventos isolados.

Arquivo: `/var/ossec/etc/rules/local_rules.xml`

```xml
<group name="local,syslog,sshd,">

  <rule id="100100" level="10" frequency="3" timeframe="120">
    <if_matched_group>authentication_failed</if_matched_group>
    <description>Multiplas falhas de autenticacao - possivel ataque de forca bruta SSH/RDP</description>
    <mitre>
      <id>T1110</id>
    </mitre>
    <group>brute_force,</group>
  </rule>

</group>
```

| Parâmetro | Descrição |
| --- | --- |
| `id="100100"` | Identificador exclusivo da regra personalizada |
| `level="10"` | Nível de severidade do alerta |
| `frequency="3"` | Quantidade de eventos necessária para atingir o limite |
| `timeframe="120"` | Intervalo de análise, em segundos |
| `if_matched_group` | Correlaciona eventos já classificados no grupo `authentication_failed` (cobre SSH e RDP com uma única regra) |
| `T1110` | Técnica MITRE ATT&CK — Brute Force |

**Validação da sintaxe antes de reiniciar o manager:**

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo /var/ossec/bin/wazuh-control stop && sudo /var/ossec/bin/wazuh-control start
```

**Monitoramento em tempo real dos alertas:**

```bash
sudo tail -f /var/ossec/logs/alerts/alerts.json
```

**Consulta filtrada por usuário (via `jq`):**

```bash
sudo tail -n 1000 /var/ossec/logs/alerts/alerts.json | jq -r '
select(.agent.id=="001" and .data.win.eventdata.targetUserName=="wazuh_teste") |
[.timestamp, .rule.id, .rule.description, .data.win.system.eventID, .data.win.eventdata.subStatus] | @tsv
' | tail -n 20
```

### 📊 Evidência real — Dashboard do Wazuh durante o ataque

Dashboard do Wazuh mostrando detecção do ataque de força bruta

>
>
>
> <img width="975" height="433" alt="image" src="https://github.com/user-attachments/assets/f56674a6-090b-4831-8471-902426f0e1e8" />
>

O dashboard confirmou a detecção completa do ataque:

| Métrica | Valor |
| --- | --- |
| Total de eventos no período | 450 |
| Falhas de autenticação | 90 |
| Autenticações bem-sucedidas | 39 |
| Alertas de nível crítico (12+) | 0 |

Regras acionadas incluíram **Logon Failure - Unknown** (múltiplas tentativas falhas) e **Windows Logon Success** (momento da invasão bem-sucedida), com picos claramente visíveis na linha do tempo, coincidindo com a janela de execução do `hydra`.

## 🤖 5. Active Response — Travamento automático da conta atacada

A primeira abordagem testada foi bloquear o IP de origem do atacante via `route-null`, mas se mostrou inviável: o Wazuh não popula o campo dinâmico `srcip` para eventos de autenticação do Windows (nem SSH via OpenSSH, nem RDP via Security Log), e tentativas de extrair esse valor via decoder customizado esbarraram numa limitação real de arquitetura do Wazuh (detalhada no troubleshooting #13).

**Pivô de engenharia:** em vez de bloquear por IP, o Active Response trava a **conta local atacada** (`net user <conta> /active:no`) — resposta tão ou mais realista em ambientes corporativos, já que bloqueio por IP é frequentemente pouco confiável (NAT, VPN, IPs compartilhados), enquanto a conta-alvo está sempre disponível no próprio evento do Windows.

### 5.1 Estrutura dos arquivos

No Windows, armazenados em `C:\Program Files (x86)\ossec-agent\active-response\bin\`:

- `lock-account.cmd` — executa o PowerShell na arquitetura correta
- `lock-account.ps1` — executa a lógica da resposta ativa

Registros auxiliares em `%ProgramData%\Wazuh\`:

- `lock-account.log` — log das operações realizadas
- `lock-account.state` — estado necessário para controlar a reativação (garante que o `DELETE` só reative a conta que o próprio script travou)

### 5.2 Script intermediário (`lock-account.cmd`)

```
@echo off
if defined PROCESSOR_ARCHITEW6432 (
    "%windir%\Sysnative\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -NonInteractive -ExecutionPolicy Bypass -File "%~dp0lock-account.ps1"
) else (
    "%windir%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -NonInteractive -ExecutionPolicy Bypass -File "%~dp0lock-account.ps1"
)
exit /b %errorlevel%
```

**Por que forçar o PowerShell de 64 bits?** O Wazuh Agent no Windows executa scripts de resposta ativa num processo 32 bits por padrão. Nesse contexto, o cmdlet `Get-LocalUser` não é reconhecido (`O termo 'Get-LocalUser' não é reconhecido como nome de cmdlet`). A correção usa o caminho `Sysnative` — um redirecionador especial do WOW64 que aponta para os binários nativos de 64 bits — garantindo que os cmdlets de gerenciamento de contas locais funcionem corretamente.

### 5.3 Lógica do script PowerShell (`lock-account.ps1`)

O script contempla dois fluxos, acionados pelos comandos que o Wazuh envia via stdin em JSON:

**`add` — Desabilitar a conta:**

1. Interpreta a entrada JSON do alerta
2. Identifica o usuário associado ao evento (`targetUserName`)
3. Verifica se o usuário corresponde à conta-alvo configurada
4. Usa o mecanismo `check_keys` da Active Response para validar a autorização
5. Verifica se a conta **não** pertence ao grupo local de administradores (proteção contra lockout acidental de conta privilegiada)
6. Desabilita a conta e registra o estado da operação em `lock-account.state`
7. Registra o resultado em `lock-account.log`

**`delete` — Reativar a conta (ao fim do timeout):**

1. Recebe o comando `delete` do Wazuh
2. Verifica o arquivo de estado e confirma que a conta registrada é a conta-alvo
3. Reativa a conta e confirma que ficou habilitada
4. Remove o arquivo de estado e registra a operação no log

### 5.4 Configuração no Wazuh Manager

Arquivo: `/var/ossec/etc/ossec.conf`

```xml
<command>
  <name>lock-account</name>
  <executable>lock-account.cmd</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <command>lock-account</command>
  <location>defined-agent</location>
  <agent_id>001</agent_id>
  <rules_id>100100</rules_id>
  <timeout>600</timeout>
</active-response>
```

| Parâmetro | Descrição |
| --- | --- |
| `location: defined-agent` | Executa a resposta num agente específico (em vez de “o agente que gerou o alerta”) |
| `agent_id: 001` | Identificador do agente Windows alvo |
| `rules_id: 100100` | Regra que aciona a resposta |
| `timeout: 600` | Duração do bloqueio, em segundos (10 minutos) |

Associação do comando ao timeout, em `/var/ossec/etc/shared/ar.conf`:

```
lock-account600 - lock-account.cmd - 600
```

### 5.5 Validação — evidências do ciclo completo

**Linha do tempo do teste:**

| Horário | Evento | Resultado |
| --- | --- | --- |
| 22:57:24 | Início da execução do Hydra (3 tentativas) | 3 falhas de autenticação |
| 22:57:26 | Regra 100100 dispara → Active Response | Conta desabilitada |
| 23:07:27 | Timeout de 600s concluído → comando `delete` | Conta reativada |

**Evidência — desabilitação (`lock-account.log`):**

```
2026/12/08 22:57:26 lock-account: SUCESSO: conta wazuh_teste desabilitada.
```

**Validação via PowerShell durante o bloqueio:**

```powershell
Get-LocalUser -Name "wazuh_teste" | Select-Object Name, Enabled
# Name          Enabled
# wazuh_teste   False
```

**Evidência — reativação automática:**

```
2026/12/08 23:07:27 lock-account: SUCESSO: conta wazuh_teste reativada pelo DELETE.
```

```powershell
# Name          Enabled
# wazuh_teste   True
```

> ⚠️ **Limitação conhecida e documentada:** em testes anteriores com um script mais simples (sem `check_keys`/arquivo de estado), o disparo da Active Response se mostrou **intermitente** em algumas sessões — a regra de detecção continuou disparando de forma consistente, mas o comando nem sempre chegava a ser executado no agente (ver troubleshooting #14). A versão atual do script, mais robusta, foi validada com sucesso no ciclo completo (`add` → `delete`), mas a confiabilidade de entrega de Active Response sob restrição de recursos de VM é um ponto que seguimos monitorando — e é, inclusive, uma limitação conhecida de active response em SOCs reais.
> 

## 🔧 6. Troubleshooting — Problemas reais enfrentados e resolvidos

Esta seção documenta os obstáculos técnicos reais do processo — considerado o conteúdo mais valioso do laboratório, pois demonstra capacidade de diagnóstico, não apenas execução de tutorial.

### 1. Erro de sincronização de tempo no Kali

**Sintoma:** `ping` retornava avisos de `time of day goes back`, com respostas duplicadas e corrompidas.
**Causa:** relógio interno da VM dessincronizado após pausa/retomada.
**Solução:**

```bash
sudo timedatectl set-ntp true
sudo hwclock --systohc
sudo reboot
```

### 2. Interface de rede sem IP (DHCP inexistente)

**Sintoma:** `eth0` do Kali ficava “tentando conexão” indefinidamente.
**Causa:** redes do tipo Internal Network não possuem servidor DHCP.
**Solução:** IP estático configurado via `nmtui`.

### 3. Firewall do Windows bloqueando ping de entrada

**Sintoma:** Windows conseguia pingar o Wazuh manager, mas o inverso falhava.
**Causa:** comportamento assimétrico padrão do Windows Firewall (bloqueia ICMP de entrada por padrão).
**Solução:** regra específica de ICMP, em vez de desativar o firewall inteiro:

```powershell
netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:8,any dir=in action=allow
```

### 4. RDP indisponível na edição Windows Home

**Causa:** Área de Trabalho Remota como servidor só existe em edições Pro/Enterprise/Education.
**Solução:** pivô para OpenSSH Server, nativo em qualquer edição do Windows, mantendo validade equivalente do caso de uso.

### 5. Porta 22 aparecendo como “filtered” mesmo com o serviço ativo

**Sintoma:** `netstat` confirmava o SSH escutando localmente, mas o nmap externo via a porta como filtrada.
**Causa raiz:** o Windows classifica redes desconhecidas automaticamente como perfil **“Public”**, e a regra de firewall criada pelo instalador do OpenSSH só liberava o perfil **“Private”**.
**Solução:**

```powershell
Get-NetFirewallRule -DisplayName "OpenSSH SSH Server (sshd)" | Set-NetFirewallRule -Profile Any
```

> Esse comportamento é, na verdade, um exemplo de *hardening* funcionando como esperado — o Windows por padrão restringe mais em redes não confiáveis.
> 

### 6. Hydra falhando com “too many connection errors”

**Sintoma:** ataques de força bruta paralelos (`-t 14` padrão) falhavam completamente.
**Causa:** o serviço `sshd` ficou num estado instável acumulando conexões não finalizadas das tentativas anteriores.
**Solução:** redução de paralelismo (`-t 1`), intervalo entre tentativas e reinício do serviço:

```powershell
Restart-Service sshd
```

### 7. Agente Wazuh não reportava eventos de autenticação SSH

**Sintoma:** mesmo com o ataque ocorrendo normalmente, o dashboard mostrava `Authentication failure: 0`.
**Causa raiz:** o agente Wazuh no Windows, por padrão, monitora apenas os canais `Application`, `Security` e `System` do Visualizador de Eventos — o OpenSSH grava seus logs em um canal separado (`OpenSSH/Operational`), não incluído por padrão.
**Solução:** adição manual do canal customizado no `ossec.conf`, seguida de reinício do serviço.
> Reforça a importância de entender exatamente **quais fontes de log** um SIEM está (ou não está) ingerindo, em vez de assumir cobertura total por padrão.

### 8-9. Ncrack travando contra RDP (NLA e negociação TLS)

**Sintoma:** `ncrack` rodando por mais de 1 hora sem completar poucas senhas.
**Causa raiz:** a versão do `ncrack` no Kali (0.7, de 2016) tem incompatibilidade conhecida com **NLA** e com a negociação TLS/SSL moderna do RDP.
**Solução:** desabilitação do NLA e, em seguida, forçar a camada de segurança para `RDP` puro via Diretiva de Grupo Local (`gpedit.msc`), reduzindo o tempo por tentativa de minutos para segundos.

### 10. Conta bloqueada automaticamente durante o ataque (account lockout nativo)

**Sintoma:** após o `ncrack` rodar rápido o suficiente, a conta ficou bloqueada com *“A conta referenciada está bloqueada no momento”*.
**Observação:** não foi tratado como erro — é a política de **lockout de conta** nativa do Windows 11 funcionando exatamente como projetado, sem nenhuma configuração extra de hardening.

### 11. Timeout do systemd ao reiniciar o Wazuh manager

**Sintoma:** `systemctl restart wazuh-manager` retornava `Active: failed (Result: timeout)`, mesmo com todos os processos ainda visivelmente ativos.
**Causa raiz:** VM com recursos limitados fazendo o encerramento da stack completa demorar mais que o tempo limite padrão do systemd.
**Solução:** uso do controlador nativo do Wazuh em vez do systemd:

```bash
sudo /var/ossec/bin/wazuh-control stop
sudo /var/ossec/bin/wazuh-control start
```

> Nem todo “failed” do systemd significa erro de configuração — checar os processos reais (`ps aux`) antes de assumir falha.
> 

### 12. Dashboard retornando “server is not ready yet”

**Causa raiz:** o `wazuh-indexer` havia caído e não foi reiniciado junto, deixando o dashboard sem conseguir consultar os dados.
**Solução:** reinício da stack completa, na ordem correta de dependência (indexer → manager → dashboard).

### 13. Extração de `srcip` via decoder customizado impossível para eventos Windows

**Sintoma:** mesmo com decoders sintaticamente corretos (validados com `wazuh-analysisd -t`), o campo `srcip` nunca aparecia nos alertas de autenticação do Windows.
**Investigação:** usando `wazuh-logtest` (ferramenta oficial para testar decoders/regras isoladamente), foi possível confirmar que eventos do Windows Event Log passam por um mecanismo de decodificação genérico (`json`), e que o nome exibido nos alertas (`windows_eventchannel`) é atribuído internamente pelo Wazuh — decoders filhos customizados nunca chegam a ser avaliados para esse tipo específico de log.
**Causa raiz:** limitação arquitetural do pipeline de decodificação do Wazuh (confirmada na versão 4.14.7) para logs coletados via `log_format: eventchannel`.
**Solução/pivô:** abandonar a extração de `srcip` por decoder e usar o **próprio Active Response** para extrair o dado necessário (o usuário atacado) diretamente do JSON do alerta.
> Esse foi o troubleshooting mais profundo do projeto — leitura de logs em modo debug, testes isolados via `wazuh-logtest`, identificação de uma limitação de arquitetura real (não um erro de configuração).

### 14. Disparo intermitente do Active Response após múltiplos restarts do manager

**Sintoma:** a regra de correlação disparava de forma consistente, mas o Active Response só executava no agente em parte das vezes.
**Investigação:** logs em modo debug (`analysisd.debug=2`, `execd.debug=2`) revelaram, em um dos testes, **dois processos `wazuh-analysisd` rodando simultaneamente** — o mesmo padrão de “processo zumbi” do item 11, dessa vez afetando a entrega do Active Response.
**Mitigação:** rotina de restart mais rigorosa (`stop` → confirmação via `ps aux` → `start`, nunca `restart` direto).
> Decisão consciente de projeto: a entrega **best-effort** de Active Response é uma limitação conhecida em implementações reais de SIEM sob restrição de recursos. Documentar o comportamento observado — em vez de perseguir 100% de reprodutibilidade num lab — reflete uma escolha real de engenharia.

### 15. `Get-LocalUser` não reconhecido no script de Active Response

**Sintoma:** `O termo 'Get-LocalUser' não é reconhecido como nome de cmdlet.`**Causa raiz:** o Wazuh Agent executa scripts de active-response num processo PowerShell de **32 bits**, onde esse cmdlet de gerenciamento de contas locais não está disponível da forma esperada.
**Solução:** o script `.cmd` intermediário detecta a arquitetura (`PROCESSOR_ARCHITEW6432`) e invoca o PowerShell de 64 bits via caminho `Sysnative` quando necessário.
> Detalhe sutil de arquitetura Windows (WOW64) que só aparece na prática ao rodar scripts via um serviço que roda em 32 bits — bom exemplo de troubleshooting que exige entendimento de sistema operacional, não só de SIEM.

## ✅ Resultados e aprendizados

- Montagem completa de uma rede isolada do zero, sem exposição a produção
- Deploy funcional de um SIEM open-source (Wazuh) em arquitetura all-in-one
- Simulação de **dois ataques reais distintos** (brute-force via SSH e via RDP), com validação completa da cadeia de detecção
- Troubleshooting de **15 problemas técnicos reais**, envolvendo rede, firewall, sincronização de tempo, SIEM, protocolos de autenticação (NLA/TLS), políticas nativas do Windows, administração dos serviços do Wazuh, limitações arquiteturais do motor de decodificação e arquitetura WOW64 do PowerShell
- Criação de uma **regra de correlação própria (detection engineering)**, mapeada ao MITRE ATT&CK (T1110 — Brute Force)
- Implementação de um **Active Response customizado** em PowerShell, com controle de estado (`check_keys`, arquivo de state) e logging próprio — fechando o ciclo completo de SOC: detectar → correlacionar → responder → recuperar
- Validação de ponta a ponta do ciclo `add`/`delete`, com evidências de log e `Get-LocalUser` nos dois estados (desabilitada/reativada)
- Uso do `wazuh-logtest` para debugging orientado a evidências, em vez de tentativa-e-erro

### Checklist de validação

| Etapa | Status |
| --- | --- |
| Instalação e configuração do Wazuh Manager | ✅ |
| Integração do agente Windows | ✅ |
| Configuração do SSH e RDP no Windows | ✅ |
| Monitoramento dos eventos de autenticação (Event ID 4625) | ✅ |
| Criação da regra personalizada 100100 | ✅ |
| Classificação MITRE ATT&CK T1110 | ✅ |
| Configuração da Active Response | ✅ |
| Desenvolvimento do script PowerShell (com state/check_keys) | ✅ |
| Simulação de força bruta com Hydra (SSH) e ncrack (RDP) | ✅ |
| Detecção das tentativas pelo Wazuh | ✅ |
| Desabilitação automática da conta | ✅ |
| Reativação automática após timeout | ✅ |

## 🔒 Segurança e limitações do laboratório

Este projeto foi desenvolvido em um ambiente controlado de máquinas virtuais, com finalidade educacional e de portfólio:

- Os testes foram direcionados exclusivamente a máquinas virtuais próprias, isoladas em rede privada
- As contas e senhas utilizadas foram criadas especificamente para o laboratório
- O script de Active Response restringe a operação à conta-alvo configurada e evita atingir contas administrativas locais
- A implementação demonstra um conceito funcional de resposta automatizada, mas **não deve ser considerada uma solução pronta para produção** sem testes adicionais, revisão de segurança e adaptação às políticas da organização
- Em ambientes corporativos reais, também é necessário considerar falsos positivos, disponibilidade de contas, políticas de acesso, auditoria e procedimentos de recuperação

## 📂 Estrutura do repositório

```
home-soc-lab-wazuh/
│
├── README.md
│
├── config/
│   ├── local_rules.xml
│   ├── local_decoder.xml
│   ├── active-response-manager.xml
│   └── ar.conf.example
│
├── scripts/
│   ├── lock-account.cmd
│   └── lock-account.ps1
│
├── screenshots/
│   ├── 01-laboratory-architecture.png
│   ├── 02-wazuh-agent-connected.png
│   ├── 03-wazuh-custom-rule.png
│   ├── 04-hydra-rdp-attack.png
│   ├── 05-wazuh-brute-force-alert.png
│   ├── 06-account-disabled.png
│   ├── 07-active-response-log.png
│   └── 08-account-reactivated.png
│
└── docs/
    ├── architecture.md
    ├── configuration.md
    └── troubleshooting.md
```

> 
> 

## 📚 Referências oficiais

- Wazuh Documentation
- Wazuh Active Response
- Wazuh Ruleset
- MITRE ATT&CK — Brute Force (T1110)
- Microsoft — Get-LocalUser
- Microsoft — Windows Security Auditing
- THC Hydra

---

*Laboratório construído e documentado como parte da minha preparação para atuação em Cibersegurança/SOC (Blue Team), complementando os estudos da certificação Cisco Junior Cybersecurity Analyst. Áreas de interesse: SIEM, Threat Detection, Incident Response, Network Security.*
