#This is part 2 of our install process. It details how to distribute our code and automate it and some notes along the way.#

##If you want to read the manual you can issue the command from cd .. to the root with no user just root@(instance name) sudo su, and do the command man wget or man (whatever the manual of the text you want to read is.)##

##In order to begin we need to be in our root directory on our build server with sudo su. We can see the outputs with ls-l / there should be about 16 total from bin -> usr/bin to var directories.##

#We would use a repo server to allow us to use our own repositories, spin up a new repo server in gcloud with centos7, 50 instead of 10 in the gig and allow http and https.##

## now issue the following commands##

yum -y install createrepo                                 ##this creates our repository client##

mkdir -p /repos/centos/7/extras/x86_64/Packages/          ##this is the base of our repository.##

####################################Downloading Steps##############################################
#We need to download our file in order to put it on our repo server by doing several steps.
issue the following commands from root on our build server, substituting username with your own## 

cp helloworld-0.1-1.el7.centos.x86_64.rpm /
cd ..
cd /home/paulierev1775/

cp /helloworld-0.1-1.el7.centos.x86_64.rpm .

echo $PWD/helloworld-0.1-1.el7.centos.x86_64.rpm 
/home/paulierev1775/helloworld-0.1-1.el7.centos.x86_64.rpm


##Then we can go to the gear in the top right, and download the file using the path /home/paulierev1775/helloworld-0.1-1.el7.centos.x86_64.rpm##     ##Again your path is different based on your username##

####################################Downloading Steps################################################

##Then go over to our repo server and download our file using downloads tab and finding our rpm file.##


ls-l root/rpmbuild/RPMS/x86_64     ##on our repo server to make sure that the files downloaded properly##

##then we can move on##

mv helloworld-0.1-1.el7.centos.x86_64.rpm  /repos/centos/7/extras/x86_64/Packages/

createrepo --update /repos/centos/7/extras/x86_64/Packages/ 

##Every time we update the rpm, we would need to issue the command above.##


##now we can move on again, issue the following commands and that should do it###

yum -y install httpd
setenforce 0
systemctl enable httpd
systemctl start httpd
ln -s  /repos/centos /var/www/html/centos 
cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
sed -i '144i     Options All' /etc/httpd/conf/httpd.conf  
sed -i '145i    # Disable directory index so that it will index our repos' /etc/httpd/conf/httpd.conf
sed -i '146i     DirectoryIndex disabled' /etc/httpd/conf/httpd.conf
sed -i 's/^/#/' /etc/httpd/conf.d/welcome.conf   
chown -R apache:apache /repos/
systemctl restart httpd

##you can test this by selecting your IP address from your gcloud and deleting the s in https and then hit enter. It should be a working client install. Congratulations. If this doesn't work, I'm sorry for your loss. Spin up a new one and try again, it should work. And if it doesn't work after that, run far away, and never look back because it just doesn't give up. Just kidding. Try to test each line of code and seek some google help.##


###Here is a cleaned up version of what our client should look like, code and all without the uploaded file.###

#!/bin/bash
yum -y install createrepo
mkdir -p /repos/centos/7/extras/x86_64/Packages/

#######################Follow The Downloading Steps from above in order to fill this line########################

mv helloworld-0.1-1.el7.centos.x86_64.rpm  /repos/centos/7/extras/x86_64/Packages/
createrepo --update /repos/centos/7/extras/x86_64/Packages/ 

yum -y install httpd 

setenforce 0

systemctl enable httpd
systemctl start httpd

ln -s  /repos/centos /var/www/html/centos 

cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak

sed -i '144i     Options All' /etc/httpd/conf/httpd.conf
sed -i '145i    # Disable directory index so that it will index our repos' /etc/httpd/conf/httpd.conf
sed -i '146i     DirectoryIndex disabled' /etc/httpd/conf/httpd.conf
sed -i 's/^/#/' /etc/httpd/conf.d/welcome.conf 

chown -R apache:apache /repos/

systemctl restart httpd