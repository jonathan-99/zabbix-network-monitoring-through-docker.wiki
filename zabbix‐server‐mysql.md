`# docker run --name zabbix-server-mysql -t \
    -e DB_SERVER_HOST="mysql-server" \
    -e MYSQL_DATABASE="zabbix" \
    -e MYSQL_USER="zabbix" \
    -e MYSQL_PASSWORD="zabbix_pwd" \
    --network=zabbix-net \
    -p 2000:10051 \
    --restart unless-stopped \
    -d zabbix/zabbix-server-mysql:alpine-4.0:latest`

Note.
1. "-p" means Publish on port ... 2000 is the host (raspberry pi) and 10051 is the internal docker container port.
2. Ensure you have opened up UFW (unit fire wall) to port 2000 for above.
3. The "--network" name is the unifying network for all the containers to join and communicate with.
4. "-t" means start the docker container but enable you the operator to continue to type in the command line. (interactive 'tty')