# install snmp

`yum install -y net-snmp-utils net-snmp`


# change config file as following and add lines

`sudo nano /etc/snmp/snmptrapd.conf`

`authCommunity execute public`

`disableAuthorization yes`

`traphandle default /usr/bin/bash /usr/bin/snmpparser.sh`


# Enable Zabbix SNMP trapper in Zabbix server configuration.

`nano /etc/zabbix/zabbix_server.conf`

`StartSNMPTrapper=1`

`SNMPTrapperFile=/tmp/zabbix_traps.tmp `



# Setting snmptrapd to start on reboot.

`chkconfig snmptrapd on`

`service snmptrapd restart`




# make the snmpparser.sh executable 

`chmod +x /usr/bin/snmpparser.sh`

set correct line-ending

`sudo vi /usr/bin/snmpparser.sh`

`:set ff=unix`

`:wq`




# restart everything

`systemctl restart zabbix-server.service snmptrapd.service`



# test snmptraps

`snmptrap -v 1 -c public 127.0.0.1 '.1.3.6.1.6.3.1.1.5.4' '0.0.0.0' 6 33 '55'  .1.3.6.1.6.3.1.1.5.4 s "eth0"`


# check if correct

`systemctl status snmptrapd`
