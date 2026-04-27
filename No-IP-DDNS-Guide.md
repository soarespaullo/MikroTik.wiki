🌐 Guia: DNS Dinâmico com No-IP (Acesso Remoto)
===============================================

Este guia descreve como configurar o serviço de `DNS Dinâmico` do **No-IP** no MikroTik, permitindo o acesso remoto à rede (`Winbox`, `VPN`, `Servidores`) mesmo quando o endereço **IP fornecido pela operadora é dinâmico**.

🛠️ 1. Preparação no Portal No-IP
---------------------------------

Antes de configurar o roteador, você deve criar a identidade do seu host.

1.  Acesse o site [**No-IP**](https://www.noip.com) e crie sua conta.

2.  Vá em **DDNS e Acesso Remoto/ou Gerenciar DNS** → **DNS Records**.

3.  Clique em **Criar Hostname**.

4.  Defina o nome (ex: `mikrotik-net`) e escolha um domínio (ex: `ddns.net`).

5.  Guarde seu **E-mail**, **Senha** e o **Hostname** criado.

> [!TIP]
>
> O uso de `DNS` é ideal para quem possui `IP Público Dinâmico`. Caso seu **IP esteja sob CGNAT**, o acesso externo não funcionará a menos que a operadora realize o "*rollback*" ou forneça um `IP público`.

* * * * *

📜 2. Script de Atualização Automática
--------------------------------------

Como o `MikroTik` não possui um menu nativo para o `No-IP`, utilizamos um `script` para informar ao servidor qual é o seu `IP` atual toda vez que ele mudar.

Acesse **System → Scripts**, clique no `+` e nomeie como `atualizar-noip`. No campo **Source**, cole o código abaixo:

Fragmento do código

```
# Configurações do Usuário
:local noipuser "SEU_EMAIL_AQUI"
:local noippass "SUA_SENHA_AQUI"
:local noiphost "SEU_HOSTNAME.ddns.net"
:local inetinterface "pppoe-cliente-proxxima"

# Pega o IP atual da interface de internet
:local currentIP [/ip address get [/ip address find interface=$inetinterface] address];
:set currentIP [:pick $currentIP 0 [:find $currentIP "/"]];

# Envia a atualização para o servidor No-IP
/tool fetch url="http://dynupdate.no-ip.com/nic/update?hostname=$noiphost&myip=$currentIP"\
    user=$noipuser password=$noippass mode=http keep-result=no;

:log info "No-IP: Script de atualizacao rodado para o host $noiphost com o IP $currentIP";

```

> **Important** No campo `inetinterface`, certifique-se de digitar o nome exato da sua interface de internet (ex: `pppoe-cliente-proxxima`).

* * * * *

⏰ 3. Agendamento da Verificação (Scheduler)
-------------------------------------------

Para que o MikroTik verifique e atualize o IP automaticamente, precisamos criar um agendamento.

1.  Acesse **System → Scheduler** e clique no **+**.

2.  **Name:** `Check-NoIP`.

3.  **Interval:** `00:05:00` (Verifica a cada 5 minutos).

4.  **On Event:** Digite o nome exato do script criado anteriormente: `atualizar-noip`.

5.  Clique em **Apply** e **OK**.

🛡️ 4. Liberação de Acesso (Firewall NAT)
-----------------------------------------

Para que o tráfego externo chegue ao serviço desejado (como o RustDesk ou Web), você deve redirecionar as portas. Acesse **IP → Firewall → Aba NAT** e clique no **+**.

-   **Aba General:**

    -   **Chain:** `dstnat`

    -   **Protocol:** `6 (tcp)`

    -   **Dst. Port:** Porta que você quer abrir (ex: `80` para o MarkUp ou `21115-21119` para RustDesk).

    -   **In. Interface:** `pppoe-cliente-proxxima`.

-   **Aba Action:**

    -   **Action:** `dst-nat`

    -   **To Addresses:** IP interno do seu servidor/PC.

    -   **To Ports:** Porta interna do serviço.

🔍 Como testar?
---------------

1.  No MikroTik, vá em **System → Scripts** e clique em **Run Script** manualmente.

2.  Verifique o menu **Log**. Deve aparecer a mensagem: *"No-IP: Script de atualizacao rodado..."*.

3.  No seu navegador (fora da rede local), tente acessar o seu Hostname (ex: `http://papelart-net.ddns.net`).

> **Tip** **Atenção ao CGNAT!** Se o IP da sua interface PPPoE começar com `100.64.x.x`, o acesso remoto via DDNS comum não funcionará, pois você não possui um IP público real. Nesse caso, será necessário utilizar um serviço de Tunneling (como ZeroTier ou Tailscale) ou solicitar um IP público à operadora.

* * * * *