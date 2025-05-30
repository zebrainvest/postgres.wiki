## System script `backup_and_rsync.sh`

This is located in the PostgreSQL's server, in `/root/backup_and_rsync.sh`, and was created prior to the implementation of this server.

It runs by a root user's crontab at midnight every 7th day of the month (e.g., 1st, 8th, 15th, 22nd, 29th), i.e. not strictly once a week.

Logs its output to the console, so when ran by the cron job, its output will be sent via email to root's redirect email address.

The script does the following:
- empties the /root/property/backup_data folder
- dumps the [propertytoolkit](DB-propertytoolkit) database in compressed custom format (`pg_dump -F c`) to it, with the name `propertytoolkit_backup_$(date +%Y%m%d).dump`
- copies the dump to the [Archival server](Servers), to the `/home/property/crawler_db` folder
  - note it does not delete any files from it.
- at the time of this writing, each dump is 17GB
