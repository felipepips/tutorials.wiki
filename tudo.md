


## Parte 3: Preparando o Site MyAAC

Nesta seção, você configurará o site MyAAC para complementar seu servidor TFS.

**Passo 1: Download e Preparação do MyAAC**

1. Acesse a página do MyAAC no GitHub: [https://github.com/slawkens/myaac](https://github.com/slawkens/myaac).

2. Na página de releases, procure a versão do MyAAC que seja compatível com a versão do TFS que você está usando. Geralmente, a versão mais recente

 do MyAAC deve funcionar bem com a última versão do TFS. Selecione o arquivo apropriado (normalmente um arquivo .zip).

3. Copie o link para download do arquivo. Deve se parecer com isso: [https://github.com/slawkens/myaac/releases/download/v0.8.13/myaac-0.8.13.zip](https://github.com/slawkens/myaac/releases/download/v0.8.13/myaac-0.8.13.zip).

4. Agora, em seu servidor Linux, acesse a pasta onde você deseja instalar o MyAAC. Por exemplo:

```bash
cd /var/www
```

5. Baixe o arquivo MyAAC usando o comando `wget`, substituindo `URL_DO_ARQUIVO` pelo link que você copiou anteriormente:

```bash
cd /var/www
wget URL_DO_ARQUIVO
```

6. Descompacte o arquivo MyAAC:

```bash
unzip myaac-0.8.13.zip
```

**Passo 2: Configuração e Permissões do MyAAC**

1. Navegue até a pasta MyAAC:

```bash
cd myaac
```

2. Atribua as permissões corretas para o MyAAC. Isso é importante para garantir que o servidor da web possa acessar e executar os arquivos corretamente:

```bash
sudo chown -R www-data:www-data /var/www/*
sudo chmod -R 760 system/cache
```

3. Agora, você pode acessar o MyAAC em seu navegador para realizar a instalação:

```
http://SEUIPouDOMINIO/install/
```

## Parte 4: Preparando o The Forgotten Server (TFS)

Nesta parte, você configurará o The Forgotten Server (TFS) em seu servidor.

**Passo 1: Instalando Bibliotecas Necessárias**

Antes de compilar o TFS, você precisa instalar as bibliotecas e pacotes necessários. Para o TFS 1.4+, aqui estão as bibliotecas necessárias:

```bash
sudo apt-get install git cmake build-essential liblua5.2-dev libgmp3-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libboost-filesystem-dev libpugixml-dev libcrypto++-dev libfmt-dev libgmp-dev libboost-date-time-dev libluajit-5.1-dev gdb -y
```

**Passo 2: Clonando o Repositório TFS**

1. Escolha a versão do TFS que deseja usar. Você pode optar pelo TFS original ou pelas versões com downgrades, dependendo de suas preferências de jogo. Para este tutorial, usaremos o repositório ORTS do @EPuncker como exemplo: [https://github.com/EPuncker/orts2](https://github.com/EPuncker/orts2)

2. Navegue até o diretório onde você deseja clonar o repositório TFS:

```bash
cd /caminho/do/seu/diretorio
```

3. Clone o repositório TFS de sua escolha, substituindo `URL_DO_REPO` pelo URL correto para o repositório TFS:

```bash
git clone --recursive URL_DO_REPO
```

**Passo 3: Acessando a Pasta da Distro e Criando um Diretório Build**

1. Navegue para a pasta da distro que você clonou anteriormente:

```bash
cd NOME_DA_DISTRO
```

2. Dentro da pasta da distro, crie um diretório chamado "build":

```bash
mkdir build
```

3. Acesse o diretório "build":

```bash
cd build
```

**Passo 4: Configurando o CMake**

Agora você deve configurar o CMake. Escolha uma das opções a seguir:

- **Opção 1: Build com GDB (depuração):**

  Esta opção permite depurar em caso de crashes do servidor. Primeiro, instale a biblioteca GDB com o seguinte comando:

  ```bash
  sudo apt-get install gdb
  ```

  Em seguida, configure o CMake:

  ```bash
  cmake -D CMAKE_BUILD_TYPE=RelWithDebInfo ..
  ```

- **Opção 2: Build sem depuração:**

  Se você deseja uma compilação rápida sem depuração, utilize o seguinte comando:

  ```bash
  cmake ..
  ```

**Passo 5: Compilação do TFS**

Com o CMake configurado, é hora de compilar o TFS. Use o seguinte comando:

```bash
make
```

**Passo 6: Iniciando o TFS**

Inicie o servidor TFS:

```bash
./tfs
```

Agora, você configurou com sucesso seu servidor TFS em um ambiente Linux. Lembre-se de verificar as configurações e personalizações específicas que deseja para seu servidor. Além disso, mantenha seu sistema e software atualizados e faça backups regulares para garantir a segurança e a disponibilidade do servidor. Divirta-se administrando seu servidor TFS!