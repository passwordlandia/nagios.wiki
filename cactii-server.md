```
    
#!/bin/bash
    1  yum -y install cacti
    2  yum -y install mariadb-server
    3  yum install -y php-process php-gd php
    4  systemctl enable mariadb
    5  systemctl enable httpd
    6  systemctl enable snmpd
    7  systemctl start mariadb
    8  systemctl start httpd
    9  systemctl start snmpd
   10  mysqladmin -u root password
   11  mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql
   12  echo "create database cacti;
GRANT ALL ON cacti.* TO cacti@localhost IDENTIFIED BY 'cactipass';  # Set this to somthing better than 'cactipass'
FLUSH privileges;
GRANT SELECT ON mysql.time_zone_name TO cacti@localhost;            # Added to fix a timezone issue
flush privileges;" > stuff.sql
   13  cat stuff.sql
   14  cat stuff.sql
   15  mysql -u cacti -p cacti < /usr/share/doc/cacti-1.0.4/cacti.sql
   16  mysql -u root  -p < stuff.sql 
   17  rpm -ql cacti|grep cacti.sql
   18  mysql cacti < /usr/share/doc/cacti-1.1.37/cacti.sql -u cacti -p  
   19  vim /etc/cacti/db.php
   20  vim /etc/httpd/conf.d/cacti.conf 
   21  systemctl restart httpd.service
   22  sed -i 's/#//g' /etc/cron.d/cacti
   23  vim /etc/php.ini
   24  setenforce 0
```