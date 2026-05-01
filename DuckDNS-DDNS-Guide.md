🦆 Guia: DNS Dinâmico com DuckDNS
=================================

O **DuckDNS** é um serviço gratuito que permite associar um nome fixo ao seu IP dinâmico. Este script é robusto pois salva o status em um arquivo dentro da memória do MikroTik.

🛠️ 1. Preparação no Portal DuckDNS
-----------------------------------

1. Acesse o site oficial: [**duckdns.org**](https://www.duckdns.org/).

2. Realize o Login: No topo da página, escolha o provedor de sua preferência para acessar o painel (você pode utilizar sua conta `Google`, `GitHub`, `Twitter/X`, `Reddit` ou `Persona`).

3. No campo `sub domain`, escolha um nome para identificar sua rede (ex: minha-empresa) e clique em `add domain`.

4. Localize e copie o seu Token (*um código alfanumérico único que aparece no topo da página*). ATENÇÃO: **Não compartilhe este código**, pois ele é a "*chave*" que permite ao `MikroTik` atualizar seu `IP`.

> [!NOTE]
>
> O `DuckDNS` não utiliza usuário e senha comuns; ele usa o sistema de `OAuth`. Isso significa que você sempre entrará clicando no ícone da rede social que escolheu no primeiro acesso.

* * * * *

📜 2. Script de Atualização
---------------------------

Este script monitora o `IP` e atualiza o servidor apenas se houver mudança, registrando o sucesso ou erro no log.

**Passo a passo:**

1.  Vá em **System → Scripts** e crie um novo chamado `atualizar-duckdns`.

2.  Em **Policies**, marque: `read, write, test, policy`.

3.  No campo **Source**, cole o código abaixo (ajuste as variáveis no início):

```
# --- Configurações do Usuário ---
:local duckdomain "rb-mikrotik"
:local ducktoken "c68lkmnj-29ae-4082-bfed-e7klkqusdfa"
:local inetinterface "pppoe-cliente-proxxima"

# --- Captura do IP Atual ---
:global actualIP [/ip address get [find where interface=$inetinterface] address];
:set actualIP [:pick $actualIP 0 [:find $actualIP "/"]];

# --- Criação do arquivo de backup (se não existir) ---
:if ([:len [/file find where name=ipstore.txt]] < 1 ) do={
 /file print file=ipstore.txt where name=ipstore.txt;
 /delay delay-time=2;
 /file set ipstore.txt contents="0.0.0.0";
};

# --- Comparação e Atualização ---
:local previousIP [/file get [find where name=ipstore.txt] contents];

:if ($previousIP != $actualIP) do={
 :log info ("DuckDNS: Tentando atualizar... Novo IP: " . $actualIP . " - Anterior: " . $previousIP);

 /tool fetch mode=https keep-result=yes dst-path=duckdns-result.txt address=[:resolve www.duckdns.org] port=443 host=www.duckdns.org src-path=("/update?domains=$duckdomain&token=$ducktoken&ip=".$actualIP);

 /delay delay-time=5;
 :local lastChange [/file get [find where name=duckdns-result.txt] contents];

 :if ($lastChange = "OK") do={
    /file set ipstore.txt contents=$actualIP;
    :log warning ("DuckDNS: Atualizado com sucesso! IP: " . $actualIP);
 } else={
    :log error ("DuckDNS: Falha na atualizacao com o IP " . $actualIP);
 };
};

```

* * * * *

⏰ 3. Agendamento (Scheduler)
----------------------------

Para automação total, crie o agendamento:

1.  Acesse **System → Scheduler** e clique no `+`.

2.  **Name:** `Check-DuckDNS`.

3.  **Interval:** `00:05:00` (5 minutos).

4.  **On Event:** `atualizar-duckdns`.

> [!IMPORTANT]
>
> Na aba **Policy**, certifique-se de marcar **read, write, test e policy**. Sem isso, o agendador não terá permissão para ler o arquivo `ipstore.txt` ou usar o comando `fetch`.

* * * * *

🔍 Como testar?
---------------

Para garantir que o script está rodando e se comunicando com o `DuckDNS`, siga esta ordem:

1.  **Execute o Script:** Vá em **System → Scripts**, selecione o `atualizar-duckdns` e clique no botão **Run Script**.
    
2.  **Verifique os Logs:** Acesse o menu **Log** na lateral esquerda.
    
    -   Se o IP for novo, você verá: `DuckDNS: Tentando atualizar...` seguido de `DuckDNS: Atualizado com sucesso!`.
        
3.  **Confira os Arquivos:** Vá no menu **Files**. Você deverá ver dois novos arquivos na lista:
    
    -   `ipstore.txt`: Contém o IP que o script salvou para comparação futura.
        
    -   `duckdns-result.txt`: Contém a resposta do site DuckDNS (deve estar escrito **OK** dentro dele).
        
4.  **Teste Externo:** Desconecte seu celular do Wi-Fi e tente acessar seu domínio (ex: `seu-subdominio.duckdns.org`) pelo navegador ou Winbox.

* * * * *

### 💡 Por que este script é diferenciado?

-   **Persistência:** Ao contrário de variáveis globais que somem ao reiniciar, este script usa o arquivo `ipstore.txt`. Se a energia cair, ao voltar, ele ainda saberá qual era o IP antigo.

-   **Feedback Real:** Ele lê o conteúdo retornado pelo site (`OK` ou `KO`) e avisa exatamente se a atualização funcionou no seu Log.