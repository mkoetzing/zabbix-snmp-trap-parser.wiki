install snmp

`yum install -y net-snmp-utils net-snmp`


change config file as following and add lines

`sudo nano /etc/snmp/snmptrapd.conf`

`authCommunity execute public`

`disableAuthorization yes`

`traphandle default /usr/bin/bash /usr/bin/snmpparser.sh`

make the snmpparser.sh executable 

`chmod +x /usr/bin/snmpparser.sh`

set correct line-ending

`sudo vi /usr/bin/snmpparser.sh`

`:set ff=unix`

`:wq`