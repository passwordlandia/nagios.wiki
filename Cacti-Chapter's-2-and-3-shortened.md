#!/bin/bash

$apt-get install apache2
$ apt-get install php5 libapache2-mod-php5
$/etc/init.d/apache2 restart

$vim /var/www/info.php

# and once in the folder, type i for insert mode, and paste the following code into it:
<?php
       phpinfo() ;
?>

$ apt-get install mysql-server-5.0 php5-mysql

$ /etc/init.d/apache2 restart

$ apt-get install snmp php5-snmp

$ /etc/init.d/apache2 restart

$ apt-get install rrdtool

$apt-get install cact1

$ dpkg-reconfigure cacti

#go to http://localhost/cacti

The path settings page is autofilled, if empty, select a new version, adjust as needed. Your page should look like the following:

# RRDTool Binary Path: since we used apt, the default path is /usr/bin/rrdtool. 
# PHP Binary Path PHP's default binary path is /usr/bin/php. 
# snmpwalk Binary Path /usr/bin/snmpwalk 
# snmpget Binary Path /usr/bin/snmpget 
# snmpbulkwalk Binary Path /usr/bin/snmpbulkwalk 
# snmpgetnext Binary Path /usr/bin/snmpgetnext 
# Cacti Log File Path is /usr/share/cacti/site/log/cacti.log.  The best part here is that you can change it to anywhere you want to, however, the www-data user will need write permissions for that directory. 
# SNMP Utility Version You will get the SNMP utility version on the output of phpinfo. Select NET-SNMP 5.x, NOT the Net-SNMP5.2.3 option.

$ apt-cache policy rrdtool
