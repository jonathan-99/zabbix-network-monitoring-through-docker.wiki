`# docker run --name zabbix-web-apache-mysql -t \
    -e ZBX_SERVER_HOST="zabbix-server-mysql" \
    -e DB_SERVER_HOST="mysql-server" \
    -e MYSQL_DATABASE="zabbix" \
    -e MYSQL_USER="zabbix" \
    -e MYSQL_PASSWORD="zabbix_pwd" \
    -e MYSQL_ROOT_PASSWORD="zabbix_root_pwd" \
    --network=zabbix-net \
    -p 100:8080 \
    --restart unless-stopped \
    -d zabbix/zabbix-web-apache-mysql:alpine-4.0-latest`

Note. 
1. The "-p" means Publish on ports ... 100 for host (raspberry pi) and 8080 on the docker container network.