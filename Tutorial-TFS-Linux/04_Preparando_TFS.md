### 04_Preparando_TFS

Nesta etapa, você configurará o The Forgotten Server (TFS) em seu servidor. O TFS é o software central para o funcionamento do seu servidor OT.

**Passo 1: Instalando Bibliotecas Necessárias**

Antes de começar a compilar o TFS, você deve instalar algumas bibliotecas e pacotes. Use o seguinte comando:

```bash
sudo apt-get install git cmake build-essential liblua5.2-dev libgmp3-dev libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libboost-filesystem-dev libpugixml-dev libcrypto++-dev libfmt-dev libgmp-dev libboost-date-time-dev libluajit-5.1-dev gdb -y
```

**Passo 2: Escolhendo uma Distro e Clonando**

1. Escolha a versão do TFS que deseja usar. Você pode optar pelo TFS original ou pelas versões com downgrades, dependendo de suas preferências de jogo.

2. Navegue até o diretório de sua escolha no servidor (por exemplo, `/home/nome_de_usuario`) e clone o repositório do TFS desejado. Substitua `URL_DO_REPO` pelo URL correto para o repositório TFS que você escolheu:

```bash
git clone --recursive URL_DO_REPO
```

**Passo 3: Preparando o GDB (opcional)**

Se você deseja usar o GDB para depuração, instale-o:

```bash
sudo apt-get install gdb
```

Em seguida, prepare o CMake:

```bash
cmake -D CMAKE_BUILD_TYPE=RelWithDebInfo ..
```

**Passo 4: Acessando a Pasta da Distro e Criando Diretório Build**

1. Navegue para a pasta da distro que você clonou anteriormente:

```bash
cd NOME_DA_DISTRO
```

2. Dentro da pasta da distro, crie um diretório "build":

```bash
mkdir build && cd build
```

**Passo 5: Configurando o CMake**

Agora você deve configurar o CMake. Dependendo das suas preferências, você pode escolher configurar o TFS com ou sem o sistema anti-rollback:

- Para buildar com o sistema anti-rollback:

```bash
cmake -D CMAKE_BUILD_TYPE=RelWithDebInfo ..
```

- Para buildar sem o sistema anti-rollback:

```bash
cmake ..
```

**Passo 6: Compilação do TFS**

Com o CMake configurado, é hora de compilar o TFS. Use o seguinte comando:

```bash
make
```

**Passo 7: Iniciando o TFS**

Agora que o TFS foi compilado, você pode iniciar o servidor:

- Para um processo de compilação rápido (incluindo o sistema anti-rollback), use o seguinte comando:

```bash
cd build && make && cd .. && mv build/tfs tfs && screen ./start.sh
```

- Para um processo de compilação rápido (sem anti-rollback):

```bash
mkdir build && cd build && cmake .. && make && cd .. && mv build/tfs tfs && ./tfs
```

- Para um processo de compilação normal:

```bash
cd build && make && cd .. && mv build/tfs tfs && ./tfs
```

Seu servidor TFS agora deve estar em funcionamento. Lembre-se de monitorar o servidor para garantir que ele esteja operando corretamente.