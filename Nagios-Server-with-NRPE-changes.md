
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
  
    /usr/sbin/nagios -v /etc/nagios/nagios.cfg
   
    systemctl restart nagios
    
    setenforce 0
