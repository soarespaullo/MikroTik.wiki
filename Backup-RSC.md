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

O arquivo aparecerá na lista `Files` pronto para download.

* * * * * 

🤖 4. Automação: Backup por E-mail (Script v7)
-----------------------------------------------

Este script gera o arquivo de texto e envia para o seu e-mail com os dados da conexão (IP PPPoE e Versão).

O Script:

Vá em **System → Scripts**, cile em `+`, nomeie como backup_email e cole:

```
/log warning "Iniciando Script de Backup."
/log info "Criando o Arquivo de Backup."

# --- VARIÁVEIS ---
:local sysName [/system identity get name]
:local fileName ($sysName . ".rsc")
:local sysVer [/system resource get version]
:local sysDate [/system clock get date]
:local mailTo [/tool e-mail get user]

# Busca o IP dinamicamente em interfaces PPPoE ou Rotas
:local sysAddr
:do {
    :local rawAddr [/ip address get [find interface~"pppoe"] address]
    :set sysAddr [:pick $rawAddr 0 [:find $rawAddr "/"]]
} on-error={ 
    :do {
        :set sysAddr [/ip address get [find interface=[/ip route get [find dst-address=0.0.0.0/0] gateway-interface]] address]
        :set sysAddr [:pick $sysAddr 0 [:find $sysAddr "/"]]
    } on-error={ :set sysAddr "IP nao identificado" }
}

# --- EXECUÇÃO ---
/export terse file=$fileName
/delay 5

/log info "Arquivo de Backup Criado: $fileName"
/log info "Enviando e-mail com arquivo em anexo."

# Envio do e-mail
/tool e-mail send file=$fileName to=$mailTo body=("E-mail para simples conferencia \n\n Nome: $sysName \n Endereco: $sysAddr \n Versao: $sysVer") subject=($sysName . " - " . $sysDate . " By: @soarespaullo")

/delay 5
/log info "E-mail com arquivo enviado."
```
* * * * * 

📅 5. Agendando o Envio Automático
-----------------------------------

Para que o script acima rode sozinho (ex: toda madrugada):

1. Vá em **System → Scheduler**.

2. Clique em `+`.

3. **Name**: `Agendamento_Backup`.

4. **Start Time**: `03:00:00`.

5. **Interval**: `1d 00:00:00`.

6. **On Event**: `Digite o nome do script: backup_email`.

* * * * *

>[!CAUTION]
>
> Sempre verifique na aba **Log** se o envio foi bem-sucedido. Se aparecer "Error sending e-mail", verifique suas credenciais em **Tools → Email**.