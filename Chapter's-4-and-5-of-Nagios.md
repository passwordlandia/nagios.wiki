1) What does the 'parent' specification allow you to do in the nagios config?

It allows the administrator to provide Nagios with information on the network topology. It esentially
functions as a tree of information about the server, and its direct neighbor computer.

2) What are the four different host states in nagios?

OK, Warning, Critical and Unknown.

3) What does check by ssh do?

It establishes a Secure Shell connection to a remote computer so that it can perform local tests on it. 
It also  sends a complete command line to the remote computer and then waits for a plugin-compatible response, as well as a one-line text information for the administrator.

4) What does NRPE do?

It helps execute programs on a remote host, and runs testing on a corresponding computer locally first. It also isn't restricted to local plugins. Any plugins can be executed with NRPE which help it indirectly test computers that aren't reachable from the Nagios server.

5) What does monitoring by snmp do?

it monitors devices, services and applications run on the nagios server using snmp. Snmp in turn monitors all network devices and servers and helps deliver information on health of the server and usage, service state etc. It's a way to collect the data of the computer and find patterns of behavior that keep the server from maximum optimization. 

6) When should you use NRPE?  When should you use Secure Shell?  When should you use Nagios Service Check Acceptor?  When should you use SNMP?

You should use NRPE on file systems that need to do just basic back and forth communication among Linux based boxes. 

You would use Secure Shell when you need to communicate across different server systems like windows and mac based versus Linux to Linux. 

You would use nagios service check acceptor when you want distributed monitoring. Also when you have a server somewhere not connected directly to the nagios instance, like in another part of the company, and you need to check and monitor activity on the nagios server. It doesn't check the decentralized networks actively, and instead processes the info. sent to branches in a purely passive manner.

You would use snmp whenever you need hardware based monitoring or internal monitoring of how the network functions across the board, not leaving any server out, including the ones that aren't directly connected. If you need to see if something is running, or if there is an outage along the network SNMP helps you to share that information across all platforms from one to another. If you use the tool available from the vendor for its network components, SNMP will basically remain hidden to the user, which is good because SNMP helps you collect metric data that's critical to the functionality of a business like hostname, status etc.