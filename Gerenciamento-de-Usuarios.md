👤 Guia: Gerenciamento de Usuários e Acessos
============================================

O controle de usuários permite definir quem pode configurar o roteador e quais alterações cada pessoa pode realizar, além de proteger o equipamento contra acessos não autorizados.

🪜 1. Criando um Novo Usuário
-----------------------------

1.  Vá em **System > Users**.

2.  Na aba **Users**, clique no botão `+`.

3.  Preencha os campos conforme abaixo:

    -   **Name:** Digite o nome de login (ex: `suporte`).

    -   **Group:** Escolha o nível de permissão (veja a tabela no Passo 2).

    -   **Password:** Defina uma senha forte.

4.  Clique em **OK**.

* * * * *

🛡️ 2. Entendendo os Grupos (Permissões)
----------------------------------------

O MikroTik traz três grupos padrão. É fundamental escolher o correto para cada situação:

| **Grupo** | **Nível de Acesso** | **Descrição** |
| --- | --- | --- |
| **Full** | **Total** | Pode alterar tudo, inclusive criar/deletar outros usuários e ver senhas. |
| **Write** | **Configuração** | Pode alterar quase tudo, mas **não** tem acesso ao menu de usuários. |
| **Read** | **Leitura** | Pode apenas visualizar as configurações e gráficos. Não pode alterar nada. |

* * * * *

🚫 3. Desativando o Usuário Admin (Essencial)
---------------------------------------------

O usuário `admin` é o alvo número 1 de ataques de força bruta. O ideal é nunca utilizá-lo.

1.  **Primeiro:** Logue no Winbox com o **novo usuário** que você criou (garanta que ele seja do grupo `full`).

2.  Vá em **System > Users**.

3.  Clique uma vez sobre o usuário `admin`.

4.  Clique no botão **"X" (Disable)** no topo da janela.

> [!IMPORTANT]
>
> **Regra de Ouro:** Nunca exclua ou desative o `admin` antes de testar se o seu novo usuário está funcionando perfeitamente. Caso contrário, você poderá perder o acesso ao roteador!

* * * * *

🔐 4. Restrição por IP (Allowed Address)
----------------------------------------

Para segurança máxima, você pode configurar o MikroTik para aceitar o login de um usuário apenas se ele estiver em um computador específico da rede.

1.  Dentro do cadastro do usuário, localize o campo **Allowed Address**.

2.  Digite o IP do seu computador (ex: `10.220.0.50`) ou o range da sua rede local (ex: `10.220.0.0/24`).

3.  Clique em **Apply**.

> [!NOTE]
>
> Se você preencher esse campo, mesmo que alguém descubra sua senha, não conseguirá logar se estiver fora dos IPs permitidos.

* * * * *

❓ Por que usar usuários diferentes?
-----------------------------------

-   **Logs de Auditoria:** No menu **System > Logs**, você verá exatamente qual usuário fez cada alteração.

-   **Segurança Terceirizada:** Se precisar que alguém apenas monitore a rede, dê um acesso `read`. Se for um técnico externo, dê um acesso `write`.