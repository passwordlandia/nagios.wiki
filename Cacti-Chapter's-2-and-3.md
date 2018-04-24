'''
#make sure your script begins with the following line so that it is a bash script.

#!/bin/bash

#the first item of business when installing a cacti server is that you install five important packages prior to installing cacti. They are RRDTool1.0.49 or higher, NET-SNMP, MySQL4.1.x or higher, PHP 4.3.6 or higher, and Apache /IIS(2S) or any other web server.

#first install apache using sudo su command, then the following command:

$apt-get install apache2

#you can check to see that apache is running by opening http://localhost in any web browser. It should run with no errors, and if it doesn't run, there are many reasons why, but google the error message for good troubleshooting techniques.

#Then install php using the following:

$ apt-get install php5 libapache2-mod-php5
$/etc/init.d/apache2 restart

#Then in order to test php we need to create the following folder using vim:
$vim /var/www/info.php
# and once in the folder, type i for insert mode, and paste the following code into it:
<?php
       phpinfo() ;
?>

#this time open up http://localhost/info.php in any web browser. The same no error/error situation applies here. You'll know what to do if it runs or fails. If not, here's a reminder, if it runs, then awesome, if it doesn't, then google the error.

#the next install is MySQL. To begin type in the following code:

$ apt-get install mysql-server-5.0 php5-mysql

#Following the command you will recieve a password prompt to enter in a password. You can make it whatever password you wnat, but remember it for later. If it is a test environment, mysqlserver acts as a basic default password, but never use this password for a live install, only a virtual environment.

#Once you've selected the password and the wizard is done, restart apache with the following line of code:
$ /etc/init.d/apache2 restart

# Reload the http://localhost/info.php to check to see if your MySQL module is loaded. Again follow the recommended yes/no troubleshooting mentioned above if the results are as expected.

#Your machine is considered a LAMP: (Linux,Apache,MySQL, PHP) configured system. Next is the Net-SNMP. You can install it by typing in the following line of code:

$ apt-get install snmp php5-snmp

# now restart apache with:

$ /etc/init.d/apache2 restart

#Reload http://localhost/info.php to see if PHP loaded the SNMP module.

#Finally, prior to installing Cacti, install the RRDTool with the following line:

$ apt-get install rrdtool

#At this point, stop and rest your head as to how easy this was, maybe grab an ice cold glass of water or eat a bowl of hot food, take a mini-break because the legwork ahead is similar but still necessary to rest your mind from repetition so that you can stay sharp and focused because you are now ready to install Cacti.

#Since Cacti can be installed 2 ways, APT or Manually, I have decided to use the APT method b/c it is easier and it's transparent with the way we have done it so far. For manual directions you can google how to manually install a cacti server, but APT is the easiest way in my opinion.

#Start with entering the following line of code:

$apt-get install cact1

#Ignore the first line that says  that says libphp-adodb moved to  new location, just press enter for okay and don't worry abut it.

# You get the option after this to get help with configuring debconfig database for Cacti. I usually choose no, but if you want to try out the features and get a good handle on it select yes. 

#After you have made your choice enter a MySQL root password. Again, as said before above, you can enter mysqlserver, but do not do this in a live environment as best practices help you to understand that a commonly recommended password like that is easily accessed, and prone to security flaws. But select what you want, based on what you feel you should put, not what I recommend. The best password to put in here is the same one you used for the pre-installation, as that was your root password and this helps to create a user and database on MySQL so that it is fairly transparent.

#The next prompt is to give an input for the Cacti user's password for the MySQL database. This can be different from your root password since it is your user password. The book recommends using cactiuser, I recommend whatever you can remember, that is alphanumeric and at least 8 long with at least 2 of those 8 being numbers. Press enter, then retype your password for confirmation and press enter again.

#This is an important note to remember***If you make a mistake, or something goes wrong, you can restart again by typing the command:

$ dpkg-reconfigure cacti

#The final portion of the selection has you choose your type of server, since we installed Apache2 select that and press enter.

#You can test configuration and complete everything by going to 
http://localhost/cacti in any web browser.

#CONGRATULATIONS!!! You just installed a Cacti Server, at least the basics anyways. Unless you got an error. In which case, if you have been paying attention to my method, you know what to do. Oh and good troubleshooting recommends you ensure all the previous steps were completed, that the web server has been restarted, that your apache2 log file is searched so that you can fin any errors, and if all else fails uninstall the APT(binary) package of Cacti and manually install everything.

#BUT WAIT!!! THERE'S MORE!!!!!!!

#Once again, take a break, get up, stretch your legs etc. Eat a snack or just get the blood flowing because its hard to imagine it's almost over, but a break is needed at this point. If you haven't eaten, please have a small snack or some hot food, or even if you are a coffee person, grab a new cup of coffee, you've earned it. Get the blood flowing, but also treat yourself for your hard work because this document is long and you deserve a reading break. Thanks for bearing with me :) 

#This is the last stretch of the install, it is the wizard for installation. I will simplify this section and just give you whatever I can in a quick way, otherwise if it's more complicated I will have to go technical.

#Alright, let's do this! here is the order you choose: Select New Install, click Next; The path settings page is autofilled, if empty, select a new version, adjust as needed. Your page should look like the following:

# RRDTool Binary Path: since we used apt, the default path is /usr/bin/rrdtool. 

# PHP Binary Path PHP's default binary path is /usr/bin/php. 

# snmpwalk Binary Path /usr/bin/snmpwalk 

# snmpget Binary Path /usr/bin/snmpget 

# snmpbulkwalk Binary Path /usr/bin/snmpbulkwalk 

# snmpgetnext Binary Path /usr/bin/snmpgetnext 

# Cacti Log File Path is /usr/share/cacti/site/log/cacti.log.  The best part here is that you can change it to anywhere you want to, however, the www-data user will need write permissions for that directory. 

# SNMP Utility Version You will get the SNMP utility version on the output of phpinfo. Select NET-SNMP 5.x, NOT the Net-SNMP5.2.3 option.

#Next get the version of RRDTool using the command:

$ apt-cache policy rrdtool

#You will be prompted to the Cacti's login screen. Type in admin for the username, and admin for the default password and hit enter. The final step is to change the password when prompted.

#YAYYYYYY!!! It's finally over. You have a fully working Cacti server. Go ahead, try it out. You should already be logged in to the website, but if not go to http://localhost/cacti. 
#AND REMEMBER KIDS! SHARING IS CARING AND IT CAN BE FUN!!! ESPECIALLY IF THE CODE IS EXHAUSTING.

'''