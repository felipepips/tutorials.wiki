## 01. Criando uma VM Ubuntu na Google Cloud
Nesse tutorial foi utilizado GCP (Google Cloud Platforme), mas, você pode utilizar qualquer outro serviço de hospedagem.

1. Acesse o Console da GCP: [https://console.cloud.google.com/](https://console.cloud.google.com/).
   - GCP = Google Cloud Platform

2. Faça login na sua conta Google, caso ainda não tenha feito.
   - A Google geralmente oferece $300 em créditos para usar em até 3 meses.

3. No painel do Console da GCP, clique no menu de navegação no canto superior esquerdo e selecione "Compute Engine" > "VM instances".

4. Clique no botão "Create" para criar uma nova VM.

5. **Configurações da VM**:
   - **Name**: Escolha um nome para a sua VM.
   - **Region** e **Zone**: Escolha a região e zona onde a VM será implantada.
     - Para hospedar no Brasil, escolha a região "South America (São Paulo)" e a zona recomendada.
   - **Machine type**: Escolha o tipo de máquina, dependendo dos recursos que você precisa.
     - Uma máquina do tipo "e2-standard-2" (2 vCPUs e 12 GB de RAM) dá +- 90usd/mês.
   - **Boot disk**: Escolha "Ubuntu" na seção "Operating system" e selecione a versão do Ubuntu que deseja (por exemplo, "Ubuntu 20.04 LTS").
     - Para TFS1.4+ use a versão mais recente do Ubuntu disponível.
   - **Boot disk size**: Escolha o tamanho do disco de inicialização (50 GB dá 5usd/mês).
   - **Firewall**: Selecione "Allow HTTP traffic" e "Allow HTTPS traffic" para permitir tráfego web.

6. Clique em "Create" para criar a VM. Isso pode levar alguns minutos.

7. Após a criação da VM, é aconselhável configurar um **IP Fixo** para que o endereço IP da sua VM não mude toda vez que você parar e iniciar a VM.

8. **Configurar um IP Fixo**:
   - No painel do Console da GCP, clique em "VPC network" > "External IP addresses".
   - Clique em "Reserve static address" e siga as instruções para criar um IP Fixo.

9. Adicione regras no **firewall** para permitir a entrada e saída nas portas 7171-7172 (portas padrão utilizadas para a conexão do jogo) e a porta 2344 (será utilizada para o PhpMyAdmin) no grupo de instâncias da sua VM. Isso permite que seu servidor de jogo seja acessível pelas portas específicas.

10. Após a configuração do firewall, você pode se conectar à VM por SSH. Acesse a VM diretamente do Console da GCP ou siga as próximas etapas para gerar chaves SSH e acessar localmente.

11. **Gerar Chaves SSH e Configurar Acesso Local**:
    - Abra um terminal local ou o Terminal da VM no Console da GCP.

    - Para gerar um par de chaves SSH, utilize o seguinte comando (substitua `USER_NAME` pelo seu nome de usuário da plataforma):

    ```shell
    ssh-keygen -t rsa -f ~/.ssh/id_rsa -C "USER_NAME"
    ```
    Isso criará um par de chaves SSH público e privado na sua VM.

    - Para copiar a chave pública para a área de transferência, use:

    ```shell
    sudo cat ~/.ssh/id_rsa.pub
    ```
    - Salve a chave pública localmente
    - Cole a chave pública na seção "MetaDados / Chaves SSH" no Console da GCP. Isso permitirá que você faça login na VM com a chave SSH.
    - Salve a chave privada localmente, para uso posterior, com o comando:

    ```shell
    sudo cat ~/.ssh/id_rsa
    ```

12. Agora você pode se conectar via SSH a partir do seu terminal local. No entanto, para uma experiência de SSH mais amigável e segura, você pode configurar o Bitvise SSH Client (ou um cliente SSH de sua escolha) no seu computador local.

13. **Configurando o Bitvise SSH Client**:

    - Baixe e instale o Bitvise SSH Client no seu computador: [Bitvise SSH Client](https://www.bitvise.com/ssh-client-download).
    - Abra o Bitvise SSH Client.
    - Configure uma nova sessão:
        - **Host**: Insira o IP da sua VM.
        - **Port**: Insira a porta SSH (normalmente 22, a menos que você tenha alterado a porta).
        - **Username**: Insira o nome de usuário da sua VM.

    - Agora, é necessário importar a chave privada no Bitvise SSH Client para autenticação. Siga estas etapas para importar sua chave SSH:
        - No Bitvise SSH Client, na seção "Client key manager", clique em "Import".
        - Selecione o arquivo de chave privada que você gerou anteriormente.
        - Volte para a configuração da conexão.

    - Selecione forma de autenticação: Public Key
    - Selecione a chave privada importada na lista.

    - Clique em "Save profile" e dê um nome à sua sessão.
    - Clique em "Login" para se conectar à sua VM via SSH usando o Bitvise SSH Client.

14. **Atualizando o sistema operacional**:
    ```bash
    sudo apt update && sudo apt upgrade -y
    ```
    depois de atualizar, reinicie a máquina:
    ```bash
    sudo reboot
    ```


15. Pronto! Lembre-se de não estourar o orçamento dado pela GCP (se utilizar 100usd/mês como recomendado acima, você pode usar por 3 meses, mas, ao final desses 3 meses, faça backup dos seus arquivos e exclua a VM para evitar cobranças inesperadas)