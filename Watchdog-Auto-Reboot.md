🐕 Guia: Watchdog (Auto-Reboot)
===============================

O **Watchdog** é um recurso de segurança que força a reinicialização do `MikroTik` se o processador travar ou se a RB perder a conexão com a internet. Ele garante que o dispositivo não fique "`congelado`" ou `inacessível`, sendo essencial para manter a disponibilidade da rede.

* * * * * 

**Passo a Passo da Configuração:**

1.  **Acesse o Menu:**

    -   No Winbox, vá em **System** → **Watchdog**.

2.  **Configurar o Monitoramento de IP (Watch Address):**

    -   Insira um IP externo estável, como o DNS do Google: `8.8.8.8`.

    -   **Funcionamento:** Se a RB parar de receber resposta de ping deste IP, ela entenderá que o link caiu ou o sistema travou e reiniciará automaticamente.

3.  **Habilitar o Temporizador (Watchdog Timer):**

    -   Certifique-se de que esta opção esteja **marcada**.

    -   **Importância:** Ela monitora o "batimento" do processador para detectar travamentos de software.

4.  **Atraso após o Boot (Ping Start After Boot):**

    -   Define quanto tempo a RB espera após ligar para começar a monitorar o IP.

    -   **Configuração sugerida:** `00:05:00` (5 minutos), para garantir que os links de internet subam completamente antes do primeiro teste.

5.  **Envio de Supout (Auto Send Supout):**

    -   Recomendado deixar **desmarcado** para evitar o preenchimento desnecessário do armazenamento da RB, a menos que esteja diagnosticando erros críticos.