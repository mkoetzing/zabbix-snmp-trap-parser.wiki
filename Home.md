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

```
:set ff=unix
:wq
```




# restart everything

`systemctl restart zabbix-server.service snmptrapd.service`



# test snmptraps

`snmptrap -v 1 -c public 127.0.0.1 '.1.3.6.1.6.3.1.1.5.4' '0.0.0.0' 6 33 '55'  .1.3.6.1.6.3.1.1.5.4 s "eth0"`


# check if correct

`systemctl status snmptrapd`












# SNMP trap transmission file rotation (optional)
Create a directory to store the data.

```
mkdir -p /var/log/zabbix_traps_archive
chmod 777 /var/log/zabbix_traps_archive
```

Add below contents to /etc/logrotate.d/zabbix_traps.

```
/tmp/zabbix_traps.tmp {
    weekly
    size 10M
    compress
    compresscmd /usr/bin/bzip2
    compressoptions -9
    notifempty
    dateext
    dateformat -%Y%m%d
    missingok
    olddir /var/log/zabbix_traps_archive
    maxage 365
    rotate 10
}
```





For zabbix to read the snmp message correctly it has to start with this line (given that the server listens on this interface):

`13:11:17 2020/11/17 ZBXTRAP 127.0.0.1`