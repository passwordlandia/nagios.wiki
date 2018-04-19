I was unable to edit my history too easily because I am still trying to make sense of it. I will have an updated version soon. 

   #!/bin/bash

   apt-get install nagios-nrpe-server

   cp /etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg.bak
   sed -i 's/allowed_hosts=127.0.0.1/allowed_hosts=127.0.0.1, 10.142.0.15/g' /etc/nagios/nrpe.cfg

   systemctl restart nagios-nrpe-server

   yum -y install nagios

   systemctl enable nagios
   systemctl start nagios
   
   setenforce 0

   yum install -y httpd
   systemctl enable httpd
   systemctl start httpd

   yum install -y nrpe
   yum -y enable nrpe
   yum enable nrpe
   yum start nrpe

   yum install nagios-plugins-all
   yum install -y nagios-plugins-nrpe

   vhtpasswd -c /etc/nagios/passwd nagiosadmin

###Then type in your password###

   cd /usr/lib64/nagios
   cd plugins

   ./check_nrpe -H 10.142.0.4
   
   systemctl restart nagios 
   
   /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   
   systemctl restart nagios 
   
   cp /etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg.bak
   systemctl restart nagios-nrpe-server
   
   apt -get install nagios-plugins

   systemctl restart nagios-nrpe-server

   dpkg -l | grep NRPE
 
   cd home
   cd paulierev1775
   cd /usr/lib/nagios/plugins
   cd ..
   
   /etc/init.d/nagios-nrpe-server restart
   
   echo "command[check_mem]=/usr/lib/nagios/plugins/check_mem.sh -w 80 -c 90" >> /etc/nagios/nrpe.cfg
   
   /etc/init.d/nagios-nrpe-server restart

   /usr/lib/nagios/plugins

   chmod +x check_mem.sh
   ls -l |grep mem
  
 