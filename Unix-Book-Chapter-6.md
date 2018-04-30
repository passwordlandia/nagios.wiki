1) list at least one major difference between an RPM and .Deb package?

RPM is typically found on Linux systems, Red Hat, CentOS, SUSE, Amazon, and Linux as well as several other systems. However .Deb is typically used on Debian and Ubuntu.

RPM won't install updates without the other dependencies being installed on the machine first otherwise you get errors and problems.

.Deb will uninstall the previous package using dpkg.


2) What's the difference between a package manager like yum or apt and an rpm or .deb?

Yum or Apt is a command to get a group of packages in one step. rpm or .deb needs each package specifically installed for it to function, yum or apt gets them all in one shot.

3) Why do we use packages?



4) How do you list installed packages on both Ubuntu (uses .deb) and Centos (uses rpm)



5) What is a package repository and who is allowed to create one?



6) What file do you edit to add a repository on Centos?  On Ubuntu?

