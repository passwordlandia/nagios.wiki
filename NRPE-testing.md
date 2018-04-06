# NRPE testing


This wiki page shows you how to test connectivity between an Nagios server and an NRPE client.

to test that the nrpe is accessible on a client to the server '/usr/lib64/nagios/plugins/check_nrpe -H 10.124.0.4' where 10.124.0.4 is the internal ip of your client. You should see text back looks like this: 'NRPE v2.15'