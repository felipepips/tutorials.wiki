### 04_Preparando_TFS

Nesta etapa, você configurará o The Forgotten Server (TFS) em seu servidor. O TFS é o software central para o funcionamento do seu servidor OT.

**Passo 1: Instalando Bibliotecas Necessárias**

Antes de começar a compilar o TFS, instale as bibliotecas e pacotes necessários com o seguinte comando:
A princípio essas são as necessárias para o TFS1.4+, caso vá utilizar outra distro, normalmente é informado no repositório quais libs são necessárias.

```bash
sudo apt-get install git cmake build-essential liblua5.2-dev libgmp3-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libboost-filesystem-dev libpugixml-dev libcrypto++-dev libfmt-dev libgmp-dev libboost-date-time-dev libluajit-5.1-dev gdb -y
```

**Passo 2: Escolhendo uma Distro e Clonando**

1. Escolha a versão do TFS que deseja usar. Você pode optar pelo TFS original ou pelas versões com downgrades, dependendo de suas preferências de jogo. Para este tutorial, usaremos o repositório ORTS do @EPuncker como exemplo: [https://github.com/EPuncker/orts2](https://github.com/EPuncker/orts2)

2. Navegue até o diretório de sua escolha no servidor (por exemplo, `/home/nome_de_usuario`) e clone o repositório TFS desejado. Substitua `URL_DO_REPO` pelo URL correto para o repositório TFS que você escolheu:

```bash
git clone --recursive URL_DO_REPO
```

**Passo 3: Acessando a Pasta da Distro e Criando Diretório Build**

1. Navegue para a pasta da distro que você clonou anteriormente:

```bash
cd NOME_DA_DISTRO
```

2. Dentro da pasta da distro, crie um diretório "build":

```bash
mkdir build && cd build
```

**Passo 4: Configurando o CMake**

Agora você deve configurar o CMake. Escolha uma das opções abaixo:

- **Opção 1: Buildar com GDB (depuração):**
  - Esta opção permite depurar em caso de crashes do servidor. Primeiro, instale a biblioteca GDB com o seguinte comando:

    ```bash
    sudo apt-get install gdb
    ```

  - Em seguida, configure o CMake:

    ```bash
    cmake -D CMAKE_BUILD_TYPE=RelWithDebInfo ..
    ```

- **Opção 2: Buildar sem depuração:**
  - Se você deseja uma compilação rápida sem depuração, utilize o seguinte comando:

    ```bash
    cmake ..
    ```

**Passo 5: Compilação do TFS**

Com o CMake configurado, é hora de compilar o TFS. Use o seguinte comando:

```bash
make
```

**Passo 6: Iniciando o TFS**
