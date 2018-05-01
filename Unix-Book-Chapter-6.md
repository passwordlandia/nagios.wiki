1) list at least one major difference between an RPM and .Deb package?

RPM is typically found on Linux systems, Red Hat, CentOS, SUSE, Amazon, and Linux as well as several other systems. However .Deb is typically used on Debian and Ubuntu.

RPM won't install updates without the other dependencies being installed on the machine first otherwise you get errors and problems.

.Deb will uninstall the previous package using dpkg.


2) What's the difference between a package manager like yum or apt and an rpm or .deb?

Apt and yum serve to simplify location techniques for packages, they automate the process of updating or upgrading systems, and they facilitate management of inter-package dependencies, while .rpm and .deb only query, install and uninstall packages. In other words rpm and .deb are used to look for, install, and uninstall packages, while yum and apt serve to automate the downloaded packages that are dependent on different environments, and help make sure they work with one another properly. Apt and yum are the Ops part, and rpm and .deb are the Dev's part of it.

3) Why do we use packages?

Because it simplifies and groups together all the files needed to run a piece of software, it also allows for customization and add on's without complications. They help automate software processes as well.

4) How do you list installed packages on both Ubuntu (uses .deb) and Centos (uses rpm)

By using the command in Ubuntu- $dpkg -la or if you are on a nonadministrative level you would use $sudo dpkg -la
or simply $ls -la or if you are on a nonadministrative level and need administrative privileges you would use $sudo ls -la
and by using the command in Centos- $rpm-qa if you are on a nonadministrative level you would use $sudo rpm -qa.

5) What is a package repository and who is allowed to create one?



6) What file do you edit to add a repository on Centos?  On Ubuntu?

