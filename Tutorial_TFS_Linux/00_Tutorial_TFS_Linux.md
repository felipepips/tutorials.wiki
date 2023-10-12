# Tutorial: Configurando Seu Primeiro Servidor TFS em Linux
Este tutorial é um guia passo a passo para configurar seu primeiro servidor The Forgotten Server (TFS) em um ambiente Linux.

Este tutorial foi feito usando como base a Google Cloud Platform (GCP), pois ela oferece 300 dólares em créditos para usar em até 3 meses, mas você pode utilizar qualquer outro serviço de hospedagem que ofereça VM's Linux/Ubuntu. Caso você esteja utilizando outra plataforma, apenas algumas coisas serão diferentes (basicamente o local de alguma configuração pode mudar, mas tudo que deve ser feito na GCP deve ser feito em qualquer outra plataforma).


## Parte 1: Preparando a Máquina Virtual (VM / Virtual Machine)
- Criando sua Máquina Virtual (VM / Virtual Machine)
- Configurando IP Fixo e regras de Firewall (portas de acesso)
- Criando chaves SSH e configurando acesso remoto usando Bitvise SSH Client.

**[>> Acesse aqui a Parte 1](https://github.com/felipepips/tutorials/wiki/01_Preparando_VM)**


## Parte 2: Preparando o Ambiente PHP e Banco de Dados (MySql)
- Preparando sua VM para receber seu banco de dados e também seu site.
- Instalação e Configuração dos seguintes serviços: 
  - Nginx
  - PHP
  - MariaDB
  - phpMyAdmin

**[>> Acesse aqui a Parte 2](https://github.com/felipepips/tutorials/wiki/02_Preparando_PHP_e_DB)**


### Parte 2a: Informações Adicionais sobre DB
- Aumentar o tamanho máximo de upload no phpMyAdmin;
- Trocar a senha do MySql;
- Reinstalar MariaDB;

**[>> Acesse aqui a Parte 2a](https://github.com/felipepips/tutorials/wiki/02a_DB_Extra)**


## Parte 3: Instalando MyAac
- Baixe os arquivos necessários do repositório oficial MyAac.
- Faça as configurações necessárias para o seu site, como a conexão com o banco de dados.

**[>> Acesse aqui a Parte 3](https://github.com/felipepips/tutorials/wiki/03_Preparando_Web_MyAac)**


## Parte 4: Instalando TFS
- Instale as bibliotecas necessárias para compilar o TFS.
- Clone o repositório do TFS no GitHub.
- Compile o TFS com as configurações desejadas.
- Inicie o servidor TFS e teste sua configuração.

**[>> Acesse aqui a Parte 4](https://github.com/felipepips/tutorials/wiki/04_Preparando_TFS)**

**Vamos começar? Acesse: [01_Preparando_VM](https://github.com/felipepips/tutorials/wiki/01_Preparando_VM)**