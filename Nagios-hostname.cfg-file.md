```
### the following is my hostname.cfg manually created file in the folder- /etc/nagios/conf.d/hostname.cfg#####


# Host Definition
define host {
    use          linux-server       ; Inherit default values from a template
    host_name    client-a           ; The name we're giving to this host
    alias        client-a server    ; A longer name of associated with the host
    address      10.142.0.4         ; IP address of the host -internal-
}
# Service Definition
define service {
    use                             generic-service
    host_name                       client-a
    service_description             load
    check_command                   check_nrpe!check_load
}
define service {
    use                             generic-service
    host_name                       client-a
    service_description             users
    check_command                   check_nrpe!check_users
}
define service {
    use                             generic-service
    host_name                       client-a
    service_description             disk
    check_command                   check_nrpe!check_disk
}
define service {
    use                             generic-service
    host_name                       client-a
    service_description             totalprocs
    check_command                   check_nrpe!check_total_procs
}
define service {
    use                             generic-service
    host_name                       client-a
    service_description             memory
    check_command                   check_nrpe!check_mem
}



#####to fix my 5 errors after entering /usr/sbin/nagios -v /etc/nagios/nagios.cfg. We need to run the following line of code#####



echo "########### NRPE CONFIG LINE #######################
define command{
command_name check_nrpe
command_line $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
}" >> /etc/nagios/objects/commands.cfg


##### you must then restart nagios using systemctl restart nagios####

###check your nagios to see if your client shows up. pending is still okay.######
```