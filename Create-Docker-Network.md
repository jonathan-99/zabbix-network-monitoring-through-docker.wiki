`# docker network create zabbix-net`

Note.
1. The "zabbiz-net" is the name of the network which all containers (below) will utilise.
2. You can add a defined subnet and ip address with the switches:
  --subnet X.X.X.X/16
  --ip-range  Y.Y.Y.Y.Y/32
  The Subnet means what range the docker of ip address will use. I believe they default to 172.x.x.x on a /16 CIDR. Docker runs its own DHCP, thereby assigning an --ip-range will narrow down what you want it to be. However you can 'cheat' the docker DHCP by using the /32 CIDR to assign it a specific ip address. For this network system I have left it on defaults.