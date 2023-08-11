`# docker network create --subnet X.X.X.X/16 \
    --ip-range  Y.Y.Y.Y.Y/20 \
    zabbix-net`

Note.
1. The "zabbiz-net" is the name of the network which all containers (below) will utilise.
2. Subnet means .... and that's why it has a "/16".
3. IP range is the [host aka raspberry pi ?] ip range to use.

`# docker run --name mysql-server -t \
    -e MYSQL_DATABASE="zabbix" \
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

`# docker run --name zabbix-server-mysql`