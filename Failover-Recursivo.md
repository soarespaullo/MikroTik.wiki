🌐 Guia: Failover com Netwatch (Redundância de Links)
===================================================

Este guia descreve como configurar a redundância de links na **RB750Gr3**, priorizando o link **Proxxima (PPPoE)** e assumindo o link **Unitell (DHCP)** automaticamente em caso de falha.

🛠️ 1. Estrutura de Rotas (Distância Administrativa)
----------------------------------------------------

O Failover baseia-se na **Distância**. O link com a menor distância é o preferencial.

-   **Link Principal (Proxxima):** Definido com `Distance: 1`.

-   **Link de Backup (Unitell):** Definido com `Distance: 2`.

### Configuração no Winbox:

1.  Acesse o menu **IP > Routes**.

2.  Clique no botão `+` para o link principal:

    -   **Gateway:** `pppoe-cliente-proxxima`

    -   **Distance:** `1`

    -   **Check Gateway:** `ping` (Isso faz o MikroTik testar o gateway constantemente).

    -   **Comment:** `LINK PROXXIMA`

3.  Clique no botão `+` para o link de backup:

    -   **Gateway:** `192.168.1.1` (IP do modem Unitell).

    -   **Distance:** `2`

    -   **Comment:** `LINK UNITELL BKP`

* * * * *

🛰️ 2. Monitoramento Ativo com Netwatch
---------------------------------------

Para garantir que o Failover ocorra mesmo quando o PPPoE está "conectado" mas sem internet, usamos o **Netwatch**. Ele monitora um IP externo e desativa a rota principal se o ping falhar.

### Configuração no Winbox:

1.  Acesse **Tools > Netwatch**.

2.  Clique no botão `+` e configure na aba **Host**:

    -   **Host Monitorado:** `202.12.27.33` [(**DNS Root Server**)](https://www.iana.org/domains/root/servers).
    
    -   **Type:** `icmp`

    -   **Interval:** `00:00:15` (Testar a cada 15 segundos).

    -   **Packet Count:** `20`

    -   **Thr. Loss Count:** `5` 

3.  Na aba **Down** (O que fazer quando a internet cair):

    -   Digite: `/ip route disable [find comment="LINK PROXXIMA"]`

4.  Na aba **Up** (O que fazer quando a internet voltar):

    -   Digite: `/ip route enable [find comment="LINK PROXXIMA"]`

* * * * *

🛡️ 3. Configuração de NAT (Masquerade)
---------------------------------------

Para que os dispositivos naveguem por qualquer um dos links, é necessário que ambos tenham permissão de saída.

### Configuração no Winbox:

1.  Acesse **IP > Firewall > Aba NAT**.

2.  Verifique se existem as duas regras de **Masquerade**:

    -   **Regra 1:** Chain: `srcnat` | Out. Interface: `pppoe-cliente-proxxima` | Action: `masquerade`.

    -   **Regra 2:** Chain: `srcnat` | Out. Interface: `ether2-link-unitell-dhcp` | Action: `masquerade`.

* * * * *

🔍 Como testar?
---------------

1.  No Winbox, abra a janela **IP > Routes**.

2.  Simule uma falha desconectando o cabo da **ether1**.

3.  **O que deve acontecer:**

    -   O Netwatch detectará a falha do ping.

    -   A rota com o comentário `LINK PROXXIMA` ficará desativada (itálico/cinza).

    -   A rota `LINK UNITELL BKP` assumirá o status **AS** (Active Static) imediatamente.

4.  Ao reconectar o cabo, o Netwatch reativará a rota principal e o tráfego voltará para a Proxxima automaticamente.

> [!TIP]
>
> **Por que usar Comentários?**
>
> O Netwatch utiliza o comentário `LINK PROXXIMA` para identificar qual rota ele deve ligar ou desligar. Certifique-se de que o nome escrito no comentário da rota seja exatamente igual ao escrito no script do Netwatch.



