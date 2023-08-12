Welcome to the zabbix-network-monitoring-through-docker wiki!

There are six stages to creating and deploying a docker network of container for zabbix.
1. [Create docker network](https://github.com/jonathan-99/zabbix-network-monitoring-through-docker/wiki/Create-Docker-Network).
2. Create and run a (zabbix) [mysql-server](https://github.com/jonathan-99/zabbix-network-monitoring-through-docker/wiki/Docker-mysql%E2%80%90server) instance on the server.
3. Create and run a [zabbix-server-mysql](https://github.com/jonathan-99/zabbix-network-monitoring-through-docker/wiki/zabbix%E2%80%90server%E2%80%90mysql) instance on the server.
4. Create and run a [zabbix-web-apache-mysql](https://github.com/jonathan-99/zabbix-network-monitoring-through-docker/wiki/zabbix%E2%80%90web%E2%80%90apache%E2%80%90mysql) instance on the server.
5. Create and run a zabbix-snmptrap container on the server.
6. Create and run a zabbix agent on a raspberry pi.

Fault finding commands.
 - `docker container ls -a` # note the `docker container list` can hide containers.
 - docker image list
 - docker ps

Knowledge
 - `-p X:Y` means "publish Guest (docker) port X on host Y port". As I have multiple web-based applications running on one host (zabbix is just one). I will specify which host port I want to expose for the web-based GUI.
 - zabbix needs ports 10051 (communication between agent and server), 161 (snmp) and a web page (usually 80 but you can change this.

References - useful site and documents which fed into this.
1. Install docker on a raspberry pi (`sudo apt-get install docker` doesn't work) - 
`sudo apt-get install uidmap -y | sudo dockerd-rootless-setuptool.sh install`