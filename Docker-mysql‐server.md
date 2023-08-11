`# docker run --name mysql-server -t \ <br /> 
    -e MYSQL_DATABASE="zabbix" \ <br>
    -e MYSQL_USER="zabbix" \
    -e MYSQL_PASSWORD="zabbix_pwd" \
    -e MYSQL_ROOT_PASSWORD="root_pwd" \
    --network=zabbix-net \
    -d biarms/mysql:5 \
    --character-set-server=utf8 \
    --collation-server=utf8_bin \
    -- default-authentication-plugin=mysql_native_password`
 
Note.
1. For raspberry pi biarms/mysql:5 worked for me (11/08/23)
2. The `--network` switch is the link between all the containers to be able to talk to each other.

`# docker run --name zabbix-server-mysql