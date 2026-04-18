🚪 Guia: Port Knocking (Acesso Seguro)
======================================

O Port Knocking funciona como uma "batida secreta" na porta de uma casa. Enquanto você não bater na sequência correta, a porta principal nem sequer é visível para quem está na rua.

* * * * *

🛠️ 1. Como funciona a lógica
-----------------------------

Utilizaremos duas regras de firewall para criar listas de endereços temporárias:

1.  **Batida 1:** Adiciona seu IP em uma lista "estágio 1" por 30 segundos.

2.  **Batida 2:** Se o seu IP já estiver no "estágio 1", ele é movido para a lista "Permitidos" por 1 hora.

* * * * *

🪜 2. Configuração via Winbox
-----------------------------

### **Passo 1: A Primeira Batida (Porta 7788)**

1.  Vá em **IP > Firewall > Filter Rules** e clique em **+**.

2.  Na aba **General**:

    -   **Chain:** `input`

    -   **Protocol:** `6 (tcp)`

    -   **Dst. Port:** `7788`

3.  Na aba **Action**:

    -   **Action:** `add src to address list`

    -   **Address List:** `pre-rede-suporte`

    -   **Timeout:** `00:00:30` (30 segundos).

4.  Clique em **OK**.

### **Passo 2: A Segunda Batida (Porta 4455)**

1.  Clique em **+** para uma nova regra.

2.  Na aba **General**:

    -   **Chain:** `input`

    -   **Protocol:** `6 (tcp)`

    -   **Dst. Port:** `4455`

    -   **Src. Address List:** `pre-rede-suporte`

3.  Na aba **Action**:

    -   **Action:** `add src to address list`

    -   **Address List:** `rede-suporte`

    -   **Timeout:** `01:00:00` (1 hora).

5.  Clique em **OK**.

* * * * *

🔓 3. Liberando o Acesso Real
-----------------------------

> [!NOTE]
> Se você já seguiu o guia de [**Firewall Básico**](https://github.com/soarespaullo/MikroTik/wiki/Firewall-Rules) , você já possui uma regra que aceita a `rede-suporte`. Não é necessário criar uma nova; o `Port Knocking` apenas adicionará o seu IP temporariamente a essa lista que o Firewall já autoriza.

Agora que a lista `rede-suporte` existe, precisamos permitir que ela acesse o roteador.

1.  Clique em **+** para a regra final.

2.  Na aba **General**:

    -   **Chain:** `input`

    -   **Src. Address List:** `rede-suporte`

3.  Na aba **Action**:

    -   **Action:** `accept`

> [!IMPORTANT]
>
> No Winbox, arraste esta regra para o **topo** da lista (acima do seu `Drop Geral`).

* * * * *

🚀 4. Como realizar a batida na prática
---------------------------------------

Quando você estiver fora da sua rede e precisar acessar o Winbox:

1.  **Pelo Navegador:** No celular ou PC, digite na barra de endereços:

    -   `http://dominio.duckdns.org:7788` (Aguarde 2 segundos).

    -   `http://dominio.duckdns.org:4455` (Aguarde 2 segundos).

> [!NOTE]
>
> O navegador dará erro de conexão, isso é normal e significa que a batida funcionou.*

2.  **Pelo Winbox:** Abra o Winbox e conecte normalmente usando seu DDNS e a porta **5050**.

* * * * *

💡 Dica de Ouro
---------------

Você pode automatizar essas batidas criando um arquivo `.bat` no Windows ou um atalho no celular que abre essas duas URLs em sequência. Assim, com um clique, você "**abre o cofre**" do seu MikroTik.

* * * * *

> [!TIP] 
>
> **Segurança:** O `Port Knocking` é excelente porque não consome recursos de CPU processando tentativas de login inválidas; o firewall simplesmente descarta os pacotes de quem não conhece a batida secreta.