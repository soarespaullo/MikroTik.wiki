# 💾 Guia Definitivo de Backup: MikroTik (RouterOS v7)

Este guia cobre as três formas essenciais de garantir a segurança da sua configuração: Backup Binário, Exportação via Terminal e Automação com envio por E-mail.

📧 1. Configurando o Servidor de E-mail
----------------------------------------

Antes de automatizar, o `MikroTik` precisa ter permissão para enviar e-mails.

1. Vá em **Tools → Email**.

2. Preencha os campos conforme seu provedor (Ex: `Gmail`):

    -    **Server**: `smtp.gmail.com`

    -    **Port**: `587`

    -    **Start TLS**: `yes`

    -    **From**: `seu-email@gmail.com`

    -    **User**: `seu-email@gmail.com`

    -    **Password**: `sua_senha_de_aplicativo` (No Gmail, use "Senhas de App").

* * * * *

🛡️ 2. Backup Binário (.backup) — Manual
----------------------------------------

Uso: Recuperação total em caso de pane no mesmo roteador.

- **Via Winbox**: Vá em Files → Backup. Defina um nome e uma senha.

- **Via Terminal**:

```
/system backup save name=backup_manual password=SUA_SENHA
```

Arraste o arquivo da janela **Files** para seu computador após a criação.

📄 3. Exportação de Texto (.rsc) — Manual
------------------------------------------

Uso: Ler as configurações ou migrar para outro modelo de MikroTik.

**Via Terminal**:

```
/export terse file=config_manual
```

> [!NOTE]
>
> **O que é o `terse`?**
>
> Este parâmetro `remove quebras de linha e formata cada comando em uma única linha contínua`. Isso torna o arquivo de backup mais organizado para buscas e evita erros de sintaxe ao copiar e colar os comandos em outro `MikroTik`.

O arquivo aparecerá na lista `Files` pronto para **DOWNLOAD**.

* * * * * 

🤖 4. Automação: Backup por E-mail (Script v7)
-----------------------------------------------

Este script gera o backup (`.rsc`) e envia por *e-mail* com o status completo: **IP (WAN/PPPoE), Uptime formatado, Modelo da RB e Versão**.

1. Vá em **System → Scripts**, cile em `+`, nomeie como **backup_email**.

> [!IMPORTANT] 
>
> **Configuração de Permissões (Policies):** Antes de salvar, você **deve** marcar as seguintes permissões na aba **Policy**:

-   `read`, `write`, `policy`, `test`, `sensitive`, `password` e `ftp`.

2. No campo **Source**, cole o seguinte script:

```
# ------------------------------------------------------------------------------
# SCRIPT: Bk-Mail
# DESCRIÇÃO: Backup automatizado com envio por e-mail (.rsc)
# VERSÃO: 2.5 (Estável)
# AUTOR: Equipe de Rede - @soarespaullo
# RECURSOS: IP Dinâmico Universal, Uptime formatado e Identidade Automática
# ------------------------------------------------------------------------------
#
# --- CONFIGURAÇÕES DE TEXTO ---
:local sysName [/system identity get name]
:local msgAssunto ("Backup Automatico - " . $sysName)
:local msgCorpo "Relatorio de Backup do Concentrador:\n\n"
:local msgAssinatura "\n\nAtt, \nEquipe de Rede - @soarespaullo"

# --- VARIÁVEIS DO SISTEMA ---
:local sysVer [/system resource get version]
:local sysModel [/system resource get board-name]
:local sysDate [/system clock get date]
:local sysTime [/system clock get time]
:local fileName ($sysName . ".rsc")
:local mailTo [/tool e-mail get user]

# --- TRATAMENTO DO UPTIME (Formato: XXd XX:XX) ---
:local rawUptime [/system resource get uptime]
:local uptimeStr [:tostr $rawUptime]
:local finalUptime ""
:if ([:find $uptimeStr "w"] > 0) do={
    :local weeks [:pick $uptimeStr 0 [:find $uptimeStr "w"]]
    :local days [:pick $uptimeStr ([:find $uptimeStr "w"] + 1) [:find $uptimeStr "d"]]
    :local rest [:pick $uptimeStr ([:find $uptimeStr "d"] + 1) [:len $uptimeStr]]
    :set finalUptime (($weeks * 7 + $days) . "d " . [:pick $rest 0 5])
} else={
    :set finalUptime [:pick $uptimeStr 0 11]
}

# --- LÓGICA DE BUSCA DE IP ---
:local sysAddr "Nao identificado"
:do {
    # Busca o ID da interface que possui a rota default ativa
    :local routeID [/ip route find where dst-address=0.0.0.0/0 and active=yes]
    :local gwInt [/ip route get $routeID gateway]
    
    # Se o gateway for um nome de interface (comum em PPPoE)
    :do {
        :local rawAddr [/ip address get [find interface=$gwInt] address]
        :set sysAddr [:pick $rawAddr 0 [:find $rawAddr "/"]]
    } on-error={
        # Se falhar (link fixo/dedicado), busca o IP de qualquer interface que não seja Bridge/REDE
        :local rawAddr [/ip address get [find interface!~"bridge" and interface!~"REDE" and address!~"^192.168."] address]
        :set sysAddr [:pick ($rawAddr->0) 0 [:find ($rawAddr->0) "/"]]
    }
} on-error={ :set sysAddr "Verificar WAN/Rota Default" }

# --- EXECUÇÃO ---
/log warning "Iniciando Script de Backup."

/export terse file=$fileName
/delay 5

# Montagem do corpo do e-mail
:local corpoFinal ($msgCorpo . "Nome: " . $sysName . "\nModelo: " . $sysModel . "\nEndereco IP: " . $sysAddr . "\nVersao: " . $sysVer . "\nUptime: " . $finalUptime . "\nData: " . $sysDate . " - " . $sysTime . $msgAssinatura)

/log info "Enviando backup por e-mail para: $mailTo"

/tool e-mail send file=$fileName to=$mailTo subject=$msgAssunto body=$corpoFinal

/delay 5
/log info "Script de Backup finalizado com sucesso."
```
* * * * * 

📅 5. Agendando o Envio Automático
----------------------------------

Para que o script rode sozinho (ex: `toda madrugada`), precisamos de um agendamento com permissões administrativas completas.

1.  Vá em **System → Scheduler** e clique em `+`.

2.  **Name:** `Agendamento_Backup`.

3.  **Start Time:** `03:00:00`.

4.  **Interval:** `1d 00:00:00` (Executa uma vez por dia).

5.  **On Event:** Digite o nome exato do script: `backup_email`.

6.  **Permissões (Policies)** Diferente de outros scripts, o de backup exige acesso a dados sensíveis. Na aba **Policy**, você **deve** marcar as seguintes caixas:

    -   `read`, `write`, `policy`, `test`

    -   `sensitive` (Obrigatório para exportar senhas e configurações)

    -   `ftp` e `password`

> [!CAUTION]
>
> As permissões marcadas aqui no **Scheduler** devem ser **exatamente as mesmas** que você marcou dentro do menu **System → Scripts**. Se o agendador tiver menos permissões que o script, o backup retornará o erro "`not enough permissions`".

* * * * *