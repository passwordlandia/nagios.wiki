* How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?

I organized them based on what we did in class. they are located in (/etc/nagios). They are organized into four files, cgi.cfg, conf.d, nagios.cfg, and nrpe.cfg. The book recommends you to create a directory called /etc/nagios/mysite  then remove all cfg_file directives in nagios.cfg (or comment them out with a # at the beginning of the line) and replace them with cfg_dir=/etc/nagios/mysite. My choice is better for my organization because if we use the way the book asks, we end up added a bunch of extra config files that are in a separate directory below our main config files so they may not be accessible to whomever needs them. And another this is that if they are important directory files, we need to add them to our nagios directory because config files have to generate from the main directory in order to run properly. Hosts.cfg is saved below the htpasswd directory in the mysite folder and this shouldn't be there b/c someone without the proper security clearance can access that easier now without a passwd or with improper credentials putting your environment at risk. Ours is easier because all of my config files are stored in the same directory path, which keeps it short and simple which is best for organizing the structure of a business.

* Which file(s) control who gets paged or emailed if a service goes down?

Contact definition files. Specifically the email and pager lines. I think they're called object files or lines.

* What is the name of the object file that places monitoring on your client machine?

host_name   -     (clients hostname)    or you can use hostgroup_name if you are wanting to monitor multiple client machines.

* What is NRPE?  What is it used for?

NRPE stands for Nagios Remote Plugin Executor. It's an alternative method for running executable plugins on a Nagios server via a secure shell. It allows you to run a remote secure connectinon to your computer without having to do any major changes, or if you are offsite, it allows you to make changes without being present.

* What is a dependency?

Dependency definitions between services are particularly useful if a great deal depends on a single service, so that the actual problem is in danger of disappearing under a flood of error messages. Basically dependency is what is sounds like, when one service is literally dependent on the functionality of a server in order for it to be executable and running properly.

A dependency is a server or service that needs another server or service to function.

* Why would you choose to configure a dependency in Nagios?

So you can detect errors faster. Also you would create a dependency for all the tools that a Nagios server cannot test directly and have to use tools instead to test. Services like NRPE, SRNP and even NSCLIENT.

* Make a quick diagram of dependancies in your network.

To be honest I'm not sure. I would imagine that my dependencies are hosts, usernames etc. But I don't know. I didn't see a section in chapter 2 or 3 that covered depencies, I got it from a much further chapter and even then it was confusing. 

I would imagine my dependencies are something along the lines of NRPE on this server and that's about it. Django is a good example of a dependency

Here is what my diagram looks like.

-------Nagios-server (server in charge/parent)--------





        ||||||||
         |||||
      ||||||||||||
       ||||||||||
        ||||||||
         ||||||
          ||||
           ||
-------NRPE Client (dependent on nagios server/child)----------

In this case, the client is dependent on the server for functionality. NRPE needs the Nagios Server running so that it can work properly.