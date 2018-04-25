```    
#!/bin/bash

yum -y install cacti
yum -y install mariadb-server
yum install -y php-process php-gd php

systemctl enable mariadb
systemctl enable httpd
systemctl enable snmpd

systemctl start mariadb
systemctl start httpd
systemctl start snmpd

mysqladmin -u root password
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql

echo "create database cacti;
GRANT ALL ON cacti.* TO cacti@localhost IDENTIFIED BY 'cactipass';  
FLUSH privileges;

GRANT SELECT ON mysql.time_zone_name TO cacti@localhost;           
flush privileges;" > stuff.sql

mysql -u cacti -p cacti < /usr/share/doc/cacti-1.0.4/cacti.sql
mysql -u root  -p < stuff.sql 

rpm -ql cacti|grep cacti.sql

mysql cacti < /usr/share/doc/cacti-1.1.37/cacti.sql -u cacti -p  

systemctl restart httpd.service

sed -i 's/#//g' /etc/cron.d/cacti

sed -i 's`;date.timezone =`date.timezone = America/Regina`g' /etc/conf.d /etc/php.ini

setenforce 0
```