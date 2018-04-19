Here is what I have for my Nagios history for my server code.I was unable to complete it on time because I haven't properly tested it, and haven't broken apart my code in the proper order.

Nagios automated server:
   
    #!/bin/bash

    yum -y install nagios
    
    systemctl enable nagios
    systemctl start nagios
    
    setenforce 0
    
    yum install -y httpd
    systemctl enable httpd
    systemctl start httpd
    
    yum install -y nrpe
    yum enable nrpe
    yum start nrpe

    yum install nagios-plugins-all
    yum install -y nagios-plugins-nrpe

    htpasswd -c /etc/nagios/passwd nagiosadmin

    #####enter passwd of choice##
    
    ./check_nrpe -H 10.142.0.4
    
    systemctl /restart nagios
  
    grep nagios /var/log/nagios
    grep nagios /var/log/nagios/nagios.log 
    tail /var/log/nagios/nagios.log
 
    /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   
    systemctl enable nagios
    systemctl start nagios
    setenforce 0
   
    
 

    
