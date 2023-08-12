version: '3'
services:
  mysql:
    container_name: 'mysql-server'
    image: 'biarms/mysql:5'
    environment:
      MYSQL_DATABASE: 'zabbix'
      MYSQL_USER: 'zabbix_user'
      MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
      MYSQL_PASSWORD: 'zabbix_pwd'
    volumes:
      - './mysql:/mnt/zabbix'
    ports:
      - '3306:3306'
      restart: 'on-failure'
  zabbix-server:
    container_name: 'Zabbix-server-mysql'
      image: 'zabbix/zabbix-server-mysql'
    environment:
      ZBX_DBTLSCONNECT: 'required'
      DB_SERVER_HOST: 'mysql-server'
      DB_SERVER_PORT: '3306'
      MYSQL_USER: 'zabbix_user'
      MYSQL_PASSWORD: 'zabbix_pwdd'
      MYSQL_DATABASE: 'zabbix'
    ports:
      - '10051:10051'
      restart: 'on-failure'
    depends_on:
      - 'mysql-server'
 zabbix-web-apache-mysql:
    container_name: 'zabbix-web-apache-mysql'
    image: 'zabbix/zabbix-web-apache-mysql'
    environment:
      ZBX_SERVER_HOST: 'zabbix-server-mysql'
      ZBX_SERVER_PORT: '10051'
      DB_SERVER_HOST: 'mysql-server'
      DB_SERVER_PORT: '3306'
      MYSQL_DATABASE: 'zabbix'
      MYSQL_USER: 'zabbix_user'
      MYSQL_PASSWORD: 'zabbix_pwd'
    depends_on:
      - 'mysql-server'
      - 'zabbix-server-mysql'
    ports:
      - '2000:80'