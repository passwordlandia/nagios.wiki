NTI sanity.sh has to live in usr/lib/64 nagios plugins, the nti-320 config lives in etc/nrpe.d This builds out the directory structure in the build directory. Then we do an install and install to the build root, then we list all of our files, which we're saying by default it's owned by root, and it ends up in etc/nrpe.d Lines 29 and 31. The last part %files lists the files and permissions, and you can give it the mode it you want. The full path is in there. The post install script we fill out. This compiles the bash script into an rpm package, so you can yum install and get a similar outcome to how the bash script does it with a single line and how and where it installs it. You can take each of the startup scripts you wrote and place them into an rpm and yum install (the name of the script. I.E. startupscript.sh) it's an easy way to get your packaged scripts. We will do steps through and start assigning package scripts to people and write out the post install, and then compile it. 

Ted is our manager, we will branch off and then submit our changes. Each person needs to get access from Ted.

we can telnet to a port, or we can write a script to do a query and returns a ? and echo status etc. So we can call bash scripts from the test statement and call back other scripts from this statement, that returns good when it's good, bad when it's bad and other when it's other. Nagios parses only to 3. The only part you are changing is the test. 

To modify our code, get rid of status=0, and get rid of everything that's in brackets that say status ='s. 

To modify the script, we will use CPU as a test. We issue lscpu on a build server, and then type in uptime. To build this we have to create a script that measures our uptime. Type in uptime | awk '{print $10 }' This will give us our first load average. It shouldn't return 0. So we can check it using cycle=$( uptime | awk '{print $10 )' -F "," (print $0}') which is a fancy way of saying get rid of the comma in the 0,00 variable in uptime. 

SO we take the full thing, and say cycle=$( uptime | awk '{ print$10 }' | awk -F "," '{print $1}')

and we can type if [ $cycle =<"0,50" ]; then
                    echo "STATUS:OK"
                    exit 0;

To test what we did we make a command and test it within our build server. First we gitclone our script, and we do git clone (https://.......)(our clone path) then cd into our file, and then we do bash nti-320-check.sh

to test it we can do 
yum -y install stress

then do stress -c8
and then we watch the number climb as it goes all around.
we can quit when we are ready. What the stress -c8 does is put a stress on the environment and test our system so that we can get it done.

For say checking a service like apache we could issue a command that tests to see if the service is running within our server. For instance command, you can type the status command, for instance in apache it is systemctl status httpd, then you would | it and grep, and then what you are searching for. Be specific. for instance active (running) so now we need to create a set variable to monitor if apache is running. We need to grep it because if we don't the variable would contain all the results of our command, v/s the full line of what we need. So if we do systemctl status httpd | grep "active (running)" we will get the line we want but if we just issue the command we will get the full status and what it runs on etc.

**! -z stands for only if it exists as a service as true -z alone is if it's untrue .**
**Then GITCLONE and TEST ON YOUR LDAP SERVER.**


yum list installed >> yum_installed shows you what was installed, how it was installed and the date. And if you want to install this on a minimalist build you could install it to yum_installed. The nice thing about this is that if it's already installed it will move on to the next install.

Prepping your package for install: You'll want to make a directory with the packagename-version. When you're done, move your files into that dir and tar them up.

mkdir startup-0.1
mv nti-sanity.sh startup-0.1/
sudo tar cvzf startup-0.1.tar.gz startup-0.1/

it's -0.1 b/c that's my build number. 
Tar is the process of guing files together in one file in a tarball. tar.gz is a gui, so you You'll upload your tar.gz file to your repository and then git clone it down to your Build server. Copy the .tar.gz into SOURCES and your .spec fine into SPECS. Then, from the rpmbuild directory, issue the command rpmbuild -v -bb --clean SPECS/startup.spec.

So the steps: start by gitcloning the repository then cd into temp, then git clone the repository, then cd into hello-nti-320, then copy the startup to our sources in cp startup-0.1.tar.gz /root/rpmbuild/SOURCES
then cp startup.spec /root/rpmbuild/SPECS 
then cd /root/rpmbuild/ and issue the command rpmbuild -v -bb --clean SPECS/startup.spec.
then test it with yum install -y RPMS/x86_64/startup-0.1.1.e17.centos.x86_64.rpm

We need to make sure we get everything script wise that we need in the post script. SO we need to add in our section of our post. 