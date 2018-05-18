You should be able to go to a redundant data center and pick up last nights database dump and transfer it over and spin up a new server. 

first up: backing up postgres in the hello-nti-320-wiki: https://github.com/nic-instruction/hello-nti-320/wiki/Backups

click on the sql dump to get here https://www.postgresql.org/docs/9.1/static/backup-dump.html

there are three ways to backup a postgres sql server, one is a sql dump, a file system backup, and continuous archiving.

a sql dump: use the command pg_dump dbname > outfile which will dump the output to an offsite database, to restore the dump use the command psql dbname < infile

It will be a problem on a really big database b/c it will take forever so you might want to do this in increments.

psql --set ON_ERROR_STOP=on dbname < infile if there's a collision of some sorts it'll stop

24.1.2. Using pg_dumpall- does the same thing, .gz does matter. follow the commands on the page, Use split. The split command allows you to split the output into smaller files that are acceptable in size to the underlying file system. For example, to make chunks of 1 megabyte:
pg_dump dbname | split -b 1m - filename

and you have to use pg restore before you can spin it back up.
you can get it to send you an email for when it's done. You just pipe to mail@......subject...databasebackup 


FILE SYSTEM BACKUP: https://www.postgresql.org/docs/9.1/static/backup-file.html


tar -cf backup.tar /usr/local/pgsql/data

/var/lib/pgsql/data-where data is stored on the file system. The database is holding a ton of stuff in each directory 

There are two restrictions, however, which make this method impractical, or at least inferior to the pg_dump method:

1.The database server must be shut down in order to get a usable backup. Half-way measures such as disallowing all connections will not work (in part because tar and similar tools do not take an atomic snapshot of the state of the file system, but also because of internal buffering within the server). Information about stopping the server can be found in Section 17.5. Needless to say, you also need to shut down the server before restoring the data.

2.If you have dug into the details of the file system layout of the database, you might be tempted to try to back up or restore only certain individual tables or databases from their respective files or directories. This will not work because the information contained in these files is not usable without the commit log files, pg_clog/*, which contain the commit status of all transactions. A table file is only usable with this information. Of course it is also impossible to restore only a table and the associated pg_clog data because that would render all other tables in the database cluster useless. So file system backups only work for complete backup and restoration of an entire database cluster.


24.3. Continuous Archiving and Point-in-Time Recovery (PITR) 

Logs record every change made to every database. You can replay the logs to get the db config back to the way it was.
It is a combined file system backup and a replay from the logs to bring it up and running.

#####MULTIPLE BACKUPS IS A REALLY GOOD IDEA, THERE IS NO ONE WAY TO DO THIS AND BEST PRACTICES IS TO DO THIS MULTIPLE WAYS BECAUSE #####
