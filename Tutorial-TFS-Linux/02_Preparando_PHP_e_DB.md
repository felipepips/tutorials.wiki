## 2. Configurando o Mysql, NGINX e PHP

Nesta etapa, você configurará o servidor web NGINX e o PHP-FPM para processar páginas PHP no seu servidor. Além disso, você fará ajustes no NGINX para servir páginas da web.

### Instalação do NGINX e MariaDB

Para começar, instale o NGINX, PHP-FPM e MariaDB com os seguintes comandos:

```shell
sudo apt install nginx php-fpm mariadb-server -y
```

### Instalação do phpMyAdmin

Instale o phpMyAdmin com o seguinte comando. Ele pode fazer algumas perguntas, como se você deseja usar a configuração padrão do Apache (responda "não" / ESC) e se deseja usar as "common configs" (responda "sim"):

```shell
sudo apt install phpmyadmin -y
```

### Verificando a Versão do PHP-FPM

Você precisará da versão do PHP-FPM mais tarde, então verifique-a com este comando:

```shell
sudo php -v
```

Anote a versão do PHP-FPM para uso posterior.

### Instalação do VIM

O VIM é um editor de texto útil para fazer edições de configuração. Instale-o com o seguinte comando:

```shell
sudo apt install vim -y
```

### Editando a Configuração do NGINX

Agora, edite o arquivo de configuração do NGINX com o seguinte comando:

```shell
sudo vim /etc/nginx/sites-available/default
```

Cole a seguinte configuração no arquivo e faça as alterações necessárias para a versão do PHP-FPM que você verificou anteriormente:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    client_max_body_size 64M;

    # Adicione index.php à lista se estiver usando PHP
    index index.php index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        # Primeira tentativa de atender à solicitação como arquivo, em seguida,
        # como diretório, depois voltar para exibir um 404.
        try_files $uri $uri/ =404;
    }

    # Passando scripts PHP para o servidor FastCGI
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock; #corrija aqui a versao do PHP, caso seja diferente
    }
}
```

Após fazer as edições necessárias, salve e feche o arquivo (no VIM, você pode fazer isso pressionando `ESC` para sair do modo de edição e, em seguida, digitando `:wq` e pressionando `ENTER` para salvar e sair).

### Reiniciando o NGINX e PHP

Reinicie o NGINX com o seguinte comando:

```shell
sudo systemctl restart nginx
```

Reinicie o serviço PHP (corrija a versão se estiver errada)

```shell
sudo systemctl restart php7.4-fpm
```

### Verificando o Status do NGINX

Verifique o status do NGINX com o seguinte comando:

```shell
sudo systemctl status nginx
```

### Acessando o MariaDB

Acesse o MariaDB com o seguinte comando:

```shell
sudo mariadb
```

Em seguida, crie um usuário e senha, conceda privilégios e saia do MariaDB:
Certifique-se de substituir "SUA_SENHA" pelo valor real da senha que você deseja configurar para o usuário do MariaDB.
```sql
create user 'otadmin'@'localhost' identified by 'SUA_SENHA';
grant all privileges on *.* to 'otadmin'@'localhost';
flush privileges;
use mysql;
exit;
```

### Criando um Arquivo de Configuração para o phpMyAdmin

Crie um arquivo de configuração para o phpMyAdmin com o seguinte comando:

```shell
sudo vim /etc/nginx/sites-available/phpmyadmin
```

Cole o seguinte conteúdo no arquivo, ajustando a versão do PHP-FPM de acordo com a que você anotou anteriormente:

```nginx
server {
    listen 2344; #porta que vai ser usada para o php-myadmin
    server_name _;
    root /usr/share/phpmyadmin;

    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";

    client_max_body_size 256M;
    error_page 404 @notfound;

    location / {
        index index.html index.php;
        try_files $uri $uri/ /index.php?$args;
    }

    location ~* \.(gif|jpg|jpeg|png|bmp|js|css)$ {
        expires max;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock; #corrija aqui a versao do PHP, caso seja diferente
    }

    location @notfound {
        return 404 "You're not browsing correctly.";
        add_header Content-Type text/plain always;
    }
}
```

Salve e feche o arquivo da mesma maneira que fez com o arquivo de configuração do NGINX.

### Adicionando o Arquivo de Configuração do phpMyAdmin ao NGINX

Crie um link simbólico para o arquivo de configuração do phpMyAdmin com o seguinte comando:

```shell
sudo ln -s /etc/nginx/sites-available/phpmyadmin /etc/nginx/sites-enabled/phpmyadmin
```

### Reiniciando o NGINX

Finalmente, reinicie o NGINX com o seguinte comando:

```shell
sudo systemctl restart nginx
```

### Verificando o phpMyAdmin

Você pode verificar se o phpMyAdmin está funcionando corretamente acessando:

```
http://SEUIPouDOMINIO:2344/
```

Se precisar aumentar o tamanho máximo de importação de arquivos para o seu banco de dados, pesquise no arquivo de configuração do phpMyAdmin a linha "upload_max_filesize" e configure-a para o tamanho desejado.

Por fim, reinicie o PHP com o seguinte comando:

```shell
sudo systemctl restart php7.4-fpm
```

## Informações Adicionais

**Trocar a Senha do MySQL**

Se você precisar trocar a senha do usuário root do MySQL, siga estas etapas:

1. Acesse o MySQL como root:

   ```shell
   sudo mysql -u root
   ```

2. Dentro do MySQL, acesse o banco de dados 'mysql':

   ```sql
   use mysql;
   ```

3. Atualize a senha (substitua 'SUASENHAAQUI' pela senha desejada):

   ```sql
   -- ARRUME O PASSWORD ABAIXO!!!
   UPDATE mysql.user SET plugin = 'mysql_native_password', Password = PASSWORD('SUASENHAAQUI') WHERE User = 'root';
   ```

4. Atualize as permissões:

   ```sql
   FLUSH PRIVILEGES;
   ```

5. Saia do MySQL:

   ```sql
   exit;
   ```

**Reinstalar o MariaDB**

Se você precisar reinstalar o MariaDB, siga estas etapas:

1. Remova o MariaDB e seus pacotes relacionados:

   ```shell
   sudo apt-get purge mariadb-server
   sudo dpkg -l | grep mariadb
   sudo apt-get remove --purge maria*
   ```

2. Remova os arquivos e diretórios residuais:

   ```shell
   rm -f /var/log/mariadb
   rm -f /var/log/mariadb/mariadb.log
   rm -rf /var/lib/mysql
   rm -rf /usr/lib64/mysql
   rm -rf /usr/share/mysql
   ```

3. Reinicie o sistema:

   ```shell
   sudo reboot
   ```

4. Reinstale o MariaDB:

   ```shell
   apt-get install mariadb-server -y
   ```

Lembre-se de tomar cuidado ao executar essas operações, pois elas afetam a configuração do banco de dados MySQL/MariaDB no seu servidor. Garanta que você tenha backups adequados e compreenda as consequências de suas ações.