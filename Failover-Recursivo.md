🔄 Guia: Failover Recursivo (Troca Automática de Link)
======================================================

O Failover Recursivo resolve o problema do "link zumbi": quando o modem da operadora continua ligado (luzinha acesa), mas a internet parou de navegar.

* * * * *

🧭 1. O Conceito
----------------

Em vez de apontar a sua rota padrão para o modem, nós a apontamos para um IP de confiança na internet (ex: `8.8.8.8`). Se o MikroTik parar de alcançar esse IP pelo Link 1, ele entende que a internet caiu e muda para o Link 2.

* * * * *

🛠️ 2. Passo a Passo (Via Winbox)
---------------------------------

Para este exemplo, vamos considerar:

-   **Link 1 (Principal):** PPPoE ou IP Fixo.

-   **Link 2 (Reserva):** DHCP Client ou outra interface.

### **Passo 1: Criar a "Rota de Checagem" (Host Alvo)**

Esta rota diz ao MikroTik: "Para chegar no IP 8.8.8.8, use obrigatoriamente o Gateway do Link 1".

1.  Vá em **IP > Routes** e clique em **+**.

2.  **Dst. Address:** `8.8.8.8` (DNS do Google).

3.  **Gateway:** Digite o IP do gateway da sua operadora ou selecione a interface do Link 1 (ex: `pppoe-out1`).

4.  **Check Gateway:** `ping` (Isso é o que faz a mágica acontecer).

5.  **Distance:** `1`.

6.  Clique em **OK**.

### **Passo 2: Criar a Rota Padrão Recursiva**

Agora, em vez de apontar a internet para a operadora, apontamos para o IP que acabamos de criar.

1.  Clique em **+** novamente.

2.  **Dst. Address:** `0.0.0.0/0`.

3.  **Gateway:** `8.8.8.8` (Sim, você aponta para o IP do Google).

4.  **Target Scope:** `30` (Obrigatório para o MikroTik "procurar" o gateway da rota anterior).

5.  **Distance:** `1`.

6.  Clique em **OK**.

### **Passo 3: Criar a Rota do Link Reserva**

Agora criamos a rota para o Link 2, que assumirá se o Link 1 falhar.

1.  Clique em **+** novamente.

2.  **Dst. Address:** `0.0.0.0/0`.

3.  **Gateway:** Digite o IP do gateway do Link 2 ou selecione a interface.

4.  **Distance:** `2` (O número maior garante que esta rota só funcione se a de distância 1 cair).

5.  Clique em **OK**.

* * * * *

🧐 3. Como testar?
------------------

1.  Vá na janela **IP > Routes**.

2.  Você verá a rota `0.0.0.0/0` via `8.8.8.8` como **Active (AS)**.

3.  Se você desconectar o cabo do Link 1 (ou a internet dele cair), a rota do Google (`8.8.8.8`) ficará azul/inválida porque o ping falhou.

4.  Automaticamente, a rota de **Distance 2** ficará preta (Ativa), e sua rede voltará a navegar pelo Link reserva em poucos segundos.

* * * * *

⚠️ Observações Importantes
--------------------------

-   **DNS:** Certifique-se de que o MikroTik tenha DNS configurado (**IP > DNS**) para que ele continue resolvendo nomes após a troca.

-   **Scope e Target Scope:** A regra básica é: a rota padrão deve ter o **Target Scope** igual ou maior que o **Scope** da rota de checagem. No RouterOS v7, o padrão `30` costuma funcionar bem.

-   **IP de Checagem:** Use IPs confiáveis que respondam a ping (8.8.8.8, 8.8.4.4, 1.1.1.1).

* * * * *

> [!TIP] 
>
>**Dica:** Se o seu Link 1 for **PPPoE**, desmarque a opção **Add Default Route** nas configurações da interface PPPoE, caso contrário ela criará uma rota automática que pode atrapalhar o seu Failover manual.