🌐 Guia: Failover com Netwatch (Redundância de Links)
=====================================================

Este guia descreve como configurar a redundância de links na **RB750Gr3**, priorizando o link **Proxxima (PPPoE)** e assumindo o link **Unitell (DHCP)** automaticamente em caso de falha.

🛠️ 1. Estrutura de Rotas (Distância Administrativa)
----------------------------------------------------

O Failover baseia-se na **Distância**. O link com a menor distância é o preferencial.

-   **Link Principal (Proxxima):** Definido com `Distance: 1`.

-   **Link de Backup (Unitell):** Definido com `Distance: 2`.

* * * * *

🛤️ 2. Desativando a Rota Padrão Dinâmica
-----------------------------------------

Para que o Failover funcione, o MikroTik não pode gerenciar as rotas sozinho. Precisamos transformar as rotas dinâmicas em rotas manuais para que o Netwatch tenha controle sobre elas.

### Passo 1: Tornar a Rota Manual (Copy)

1.  Acesse **IP → Routes**.

2.  Localize a rota default do **Link 1** (aquela com `Dst. Address: 0.0.0.0/0` e que tem um **D** de dinâmica ao lado).

3.  Clique duas vezes nela e clique no botão **Copy**.

4.  Na nova janela que abriu, clique em **Apply** e depois em **OK**.

    -   *Isso criará uma cópia estática (manual) da rota atual.*

5.  **Repita o mesmo procedimento** para o **Link 2** (`Unitell`).

### Passo 2: Desativar a Rota Automática na Interface

Agora precisamos dizer ao MikroTik para não criar mais as rotas dinâmicas:

1.  Vá em **PPP → Interfaces** (para o link Proxxima) ou **IP → DHCP Client** (para o link Unitell).

2.  Dê dois cliques na interface (ex: `pppoe-cliente-proxxima`).

3.  Altere o campo **Add Default Route** para **no**.

4.  Clique em **Apply** e **OK**.

5.  **Repita o mesmo procedimento** para o segundo link (`ether2-link-unitell-dhcp`).

> [!IMPORTANT] 
>
> **Não esquecer de comentar as rotas!**
>
> Após criar as cópias manuais no Passo 1, clique com o botão direito sobre elas e use a opção **Comment**. Nomeie-as exatamente como: `LINK PROXXIMA` e `LINK UNITELL BKP`.

* * * * *

🛰️ 3. Criando a Rota para Monitoramento (Check Host)
-----------------------------------------------------

Esta rota força o MikroTik a testar o IP de destino exclusivamente através do link principal, evitando falsos positivos.

1.  Acesse o menu **IP → Routes** e clique no botão `+`.

2.  Na aba **General**, preencha:

    -   **Dst. Address:** `202.12.27.33`

    -   **Gateway:** `pppoe-cliente-proxxima`

    -   **Check Gateway:** `ping`

3.  Clique em **Comment** e digite: `ROTA PARA MONITORAMENTO PROXXIMA`.

4.  Clique em **Apply** e **OK**.

* * * * *

👁️ 4. Monitoramento Ativo com Netwatch
---------------------------------------

O Netwatch monitora o `IP` externo e desativa a rota principal se o ping falhar.

Para um monitoramento preciso, recomendamos utilizar os `IPs` dos **Root Servers** (`servidores raiz da internet`), que garantem alta disponibilidade para o teste de conectividade.

> [!TIP]
>
> Você pode consultar a lista completa de `IPs` dos **Root Servers** (de A a M) no site oficial da *IANA*: **[iana.org/domains/root/servers](https://www.iana.org/domains/root/servers)**.


1.  Acesse **Tools → Netwatch** e clique no botão `+`.

2.  Na aba **Host**:

    -   **Host:** `202.12.27.33` 

    -   **Type:** `icmp`

    -   **Interval:** `00:00:15`

    -   **Packet Count:** `20`

    -   **Thr. Loss Count:** `5`

3.  Na aba **Down** (Quando a internet cair):

    -   Digite: `/ip route disable [find comment="LINK PROXXIMA"]`

4.  Na aba **Up** (Quando a internet voltar):

    -   Digite: `/ip route enable [find comment="LINK PROXXIMA"]`

* * * * *

🛡️ 5. Configuração de NAT (Masquerade)
---------------------------------------

1.  Acesse **IP → Firewall > Aba NAT**.

2.  Certifique-se de que existem as duas regras de saída para a **PAPELART**:

    -   **Regra 1:** Chain: `srcnat` | Out. Interface: `pppoe-cliente-proxxima` | Action: `masquerade`.

    -   **Regra 2:** Chain: `srcnat` | Out. Interface: `ether2-link-unitell-dhcp` | Action: `masquerade`.

* * * * *

🔍 Como testar?
---------------

1.  No Winbox, abra a janela **IP → Routes**.

2.  Simule uma falha desconectando o cabo da **ether1-link-proxxima**.

3.  **O que deve acontecer:**

    -   O Netwatch detectará a falha.

    -   A rota com o comentário `LINK PROXXIMA` ficará desativada (itálico/cinza).

    -   A rota `LINK UNITELL BKP` (Distância 2) assumirá o status **AS** (Active Static) imediatamente.

> [!TIP] 
>
> **Por que usar Comentários?** 
>
> O `Netwatch` utiliza o comentário `LINK PROXXIMA` para identificar qual rota ele deve ligar ou desligar. O nome no comentário deve ser idêntico ao comando inserido no Netwatch.
