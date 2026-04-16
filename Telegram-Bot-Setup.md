# 🤖 Guia: Configuração do Bot no Telegram

Este tutorial ensina como criar um bot do Telegram do zero e obter o **TOKEN** e o **CHAT ID** para usar em scripts de backup e notificações no MikroTik.

## 1. Criando o seu Bot (Obtendo o Token)

O **BotFather** é o bot oficial do Telegram que gerencia todos os outros bots.

1. Abra o seu Telegram e pesquise por `@BotFather`.

2. Inicie a conversa clicando em **Começar** (ou envie `/start`).

3. Envie o comando `/newbot`.

4. **Escolha um nome** para o seu bot (Ex: Backup MikroTik Casa).

5. Escolha um username único que termine em bot (Ex: paulo_backup_bot).

6. O BotFather enviará uma mensagem de confirmação com o seu HTTP API Token.

- Exemplo de Token: `8733935690:AAGrDezO9N_RVJ98T8p_ZxMLÇKJHGYTFR_f`

- **Guarde esse código, ele é a senha do seu bot!**

## 2. Obtendo o seu Chat ID

O **Chat ID** é o número de identificação da sua conta para que o `BOT` saiba para quem enviar as mensagens.

1. No Telegram, pesquise por @userinfobot.

2. Inicie o bot clicando em Começar.

3. Ele responderá instantaneamente com o seu Id.

- Exemplo de Id: `556803685`

>[!IMPORTANT]
Antes de rodar qualquer script, você precisa iniciar uma conversa com o seu bot (o que você criou no passo 1) e clicar em Começar. Caso contrário, ele não terá permissão para te enviar mensagens.

## 3. Testando o Bot via Navegador

Antes de colocar o código no MikroTik, você pode testar se o bot está funcionando colando este link no seu navegador (substituindo pelos seus dados):

```
https://api.telegram.org/bot<SEU_TOKEN>/sendMessage?chat_id=<SEU_CHAT_ID>&text=Teste_MikroTik
```

Se você receber uma mensagem no Telegram, as credenciais estão corretas!

## 4. Aplicando no MikroTik

Agora que você tem o **TOKEN** e o **CHAT ID**, basta preencher as variáveis nos seus scripts do RouterOS:

```
:local botToken "8733935690:AAGrDezO9N_RVJ98T8p_ZxMLÇKJHGYTFR_f"
:local chatId "556803685"
```