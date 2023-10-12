### 03_Preparando_Web_MyAac

Nesta etapa, você configurará o site MyAAC para complementar seu servidor TFS. O MyAAC é uma das interfaces de usuário mais populares para servidores TFS.

**Passo 1: Download e Preparação do MyAAC**

1. Acesse a página do MyAAC no GitHub: [https://github.com/slawkens/myaac](https://github.com/slawkens/myaac).

2. Na página de releases, procure a versão do MyAAC que seja compatível com a versão do TFS que você está usando. Geralmente, a versão mais recente do MyAAC deve funcionar bem com a última versão do TFS. Selecione o arquivo apropriado (normalmente um arquivo .zip).

3. Copie o link para download do arquivo. Deve se parecer com isso: [https://github.com/slawkens/myaac/releases/download/v0.8.13/myaac-0.8.13.zip](https://github.com/slawkens/myaac/releases/download/v0.8.13/myaac-0.8.13.zip).

4. Agora, em seu servidor Linux, acesse a pasta onde você deseja instalar o MyAAC.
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

3. Agora, você pode acessar o MyAAC em seu navegador para realizar a instalação do MyAac:
   http://SEUIPouDOMINIO/install/