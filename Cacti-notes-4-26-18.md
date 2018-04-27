on the cacti server installation page: the dependencies are what first shows. They want us to upgrade and such under recommended settings, don't worry for now, click next.

Under installation type: select new primary server, 
New Primary Server - Choose this for the Primary site.
New Remote Poller - Remote Pollers are used to access networks that are not readily accessible to the Primary site.

We just click through the next page, spine is a faster poller than the default but the install will work without spine install, so click next.

under permission checks: change the permissions with chmod to make the files that are unwritable to writable. 
cd /usr/share/cacti/resource
775 s*- do it to everything in the directory that begins with s 
or you can issue chmod +w s*
you must setenforce 0 the page in order to get it to work.

on template page, select all of them

then on the next page the username is admin, the password is admin.
Change the password I used P@ssw0rd1!

then click on graphs tab, then click on default tree and local linux tree.

if you go to devices and click on local linix machine you can add a graph template as an option.
you can add a template by selecting the template and click next, then click create graphs, and select the checkbox and click okay.

there's two main types, we are using snmp 1 in order to simplify everything. the way snmp works is you do an snmp query to a specific void, and based on that query you can find out how much disk space is there, how many users etc. I'ts dependent on the info. being shared by the server that has snmp installed and if the firewall has it blocked we won't be able to get past it.

find a likely candidate to install the snmp on. spin up a brand new server or select a server to install snmp in your server.
ssh into your server and issue the following commands.
yum -y install net-snmp
systemctl enable snmpd
systemctl start snmpd


to test:
yum -y install net-snmp-utils
snmpwalk -v 1 -c public -O e 127.0.0.1
this does an snmpwalk on ourselves
This is done on our server we just installed snmpd on. if you look at the information it is giving us a separate piece of information on the server.

You can do snmp walks and go through manually

Now you can add a device to the network
Do this by going to management-devices, and clicking the plus symbol in the top right corner, then name your server description, and add your hostname, this is your ip address.
then change it to generic snmp device click and change it from version 1 to version 2.

you would use your ip address for your hostname vs your hostname bc if dns goes down, you would be screwed. 
At the top of the page you get a description of your snmp information of uptime, hostname etc.
then hit save at the top, and add graphs that look interesting to you in netsnmp under graphs.
after that scroll to the top to create graphs as a list on the top right. select all the graphs you want to create and click create.

If it doesn't create a template, you need to keep working at it. The problem you face is you have to make sure that the graphs are in graphing now status.

If you want to look at things you can go to logs tab. In a code based world this is under vim, or cat, or tail /var/log/cacti/cacti.log

CACTII is typically used for your own monitoring needs. You would need to typically limit this to people with administrative privileges because this typically isn't an end user environment, but rather an administrative environment.

The log file for your database server is /var/log/mariadb/mariadb.log

Get your yum install directions and take a stab at the snmpd directions to automate your install.

cat /etc/redhat-release or /etc/os-relese if it exists then you are on a redhat server and the quick and easy way is run both commands, and if it works you know what server you are on.

For the chapter 6 sections look at the rpm-package management system for centos and redhat, debian and ubuntu use .deb files. Just look at the rpn and debs sections.

She wants to know that snmp is up and running, use snmp walk, so automate the install, test it, and do an snmp walk to make sure that it's running. 

to test:
yum -y install net-snmp-utils
snmpwalk -v 1 -c public -O e 127.0.0.1
this does an snmpwalk on ourselves
This is done on our server we just installed snmpd on. if you look at the information it is giving us a separate piece of information on the server.

