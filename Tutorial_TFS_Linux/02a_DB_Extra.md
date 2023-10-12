## Informações Adicionais sobre DB

### Aumentar tamanho máximo de upload no phpMyAdmin
Caso esteja, por exemplo, migrando seu servidor de uma VM para a outra, ou, se por qualquer outro motivo, você precise importar arquivos maiores de 2MB para seu banco de dados, realize os seguintes procedimentos:
- Execute:
    ```bash
    sudo vim /etc/php/7.4/fpm/php.ini #corrija aqui a versão do PHP, se for diferente
    ```
- Aperte `/` para pesquisar no arquivo, digite ou cole: `upload_max_filesize`
- Aperte enter e depois qualquer letra no teclado, para entrar no modo de edição
- Altere a chave:
    - De: `upload_max_filesize = 2M`
    - Para: `upload_max_filesize = 20M` (ou o tamanho que precisar...)
- Aperte Esc ou Ctrl+C
- Digite `:wq` e Enter

### Trocar a Senha do MySQL
Se você precisar trocar a senha de algum usuário do MySQL, siga estas etapas:

Substitua `NOVA_SENHA` pela senha desejada e substitua `SEU_USUARIO` pelo usuário que deseja alterar a senha.
- Acesse o MySQL como root:
   ```shell
   sudo mysql -u root
   ```
- Dentro do MySQL, acesse o banco de dados 'mysql':
   ```sql
   use mysql;
   ```
- Atualize a senha:
   ```sql
   UPDATE mysql.user SET plugin = 'mysql_native_password', Password = PASSWORD('NOVA_SENHA') WHERE User = 'SEU_USUARIO';
   ```
- Atualize as permissões:
   ```sql
   grant all privileges on *.* to 'SEU_USUARIO'@'localhost';
   flush privileges;
   ```
- Saia do MySQL:
   ```sql
   exit;
   ```
- Reinicie o PHP:
   ```shell
   sudo systemctl restart php7.4-fpm
   ```   

### Reinstalar o MariaDB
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

Lembre-se de tomar cuidado ao executar essas operações, pois elas afetam a configuração do banco de dados MySQL/MariaDB no seu servidor.

Se necessário (e possível) faça backups dos seus arquivos do banco de dados.

Você precisará repetir os passos de `Acessando e Configurando o MariaDB`


### [03_Preparando_Web_MyAac](https://github.com/felipepips/tutorials/wiki/03_Preparando_Web_MyAac)
## Próxima Etapa: [03_Preparando_Web_MyAac](https://github.com/felipepips/tutorials/wiki/03_Preparando_Web_MyAac)
Voltar: [02_Preparando_PHP_e_DB](https://github.com/felipepips/tutorials/wiki/02_Preparando_PHP_e_DB)