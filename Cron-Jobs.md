There are two types of cron jobs:
* system cron jobs (crontab, /etc/cron*/* files), and
* database pg_cron jobs, handled via the pg_cron extension in the database

## System cron jobs

There are many system cron jobs in the [Database server](Servers), this only covers those that relate specifically to database-related processes or database adminn/maintenance.

* [backup_and_rsync.sh](backup_and_rsync-script): performs a weekly full backup of the production database to the archival server
  * `sh ~/backup_and_rsync.sh`
  * runs at midnight every 7 days based on the day of the month (e.g., 1st, 8th, 15th, 22nd, 29th), not strictly once a week.
  * logs its output to the console (output is received by root user via email)
  * empties the `/root/property/backup_data` folder, and then dumps the propertytoolkit database in compressed custom format (pg_dump -F c) to it, with the name `propertytoolkit_backup_$(date +%Y%m%d).dump`
  * copies the dump to the Archival server, to the `/home/property/crawler_db` folder; it does not delete any files from it.
  * at the time of this writing, each dump is 17GB
* [update_listing_scrapper_data](update_listing_scrapper_data) stored procedure: updates UPRN and address fields in `listing_scrapper_data` table, from matches from `price_paid` or `certificates_depc` using a variety of matching strategies.
  * `/root/bin/update_listing_scrapper_data &`
  * runs every two hours
  * executes the stored procedure `update_listing_scrapper_data(1000)`
  * logs its output to `/var/log/cron/update_listing_scrapper_data.log`
* [update_uprn_addresses](update_uprn_addresses) stored procedure: updates table `uprn_addresses` with new values in `certificates_depc`
  * `/root/bin/update_uprn_addresses &`
  * runs at 00:30 every day
  * executes the stored procedure `update_uprn_addresses(false)`
  * logs its output to `/var/log/cron/update_uprn_addresses.log`


## pg_cron jobs

* `CALL update_lease_years();`  -- jobid 3 (listing_update_lease_years)
* * runs at 02:00
* `CALL update_brand_aliases();`  -- jobid 14 (daily_update_brand_aliases)
* * runs at 02:00
* `CALL clean_listing_brandname();`  -- jobid 6 (clean_listing_brandname_daily)
* * runs at 03:00
* `CALL update_brand_names()`  -- jobid 15
* * runs at 03:00
* `CALL update_listing_property_types_daily();`  -- jobid 1 (flats and studios property types)
* * runs at 04:00
* `CALL update_leasehold_tenure()`  -- jobid 5
* * runs at 04:00
* `CALL update_semi_detached_to_house()`  -- jobid 7
* * runs at 04:00
* `CALL update_mobile_property_types()`  -- jobid 8
* * runs at 05:00
* `CALL update_hmo_property_types()`  -- jobid 9
* * runs at 06:00
* `CALL update_house_property_types()`  -- jobid 10
* * runs at 07:00
* `CALL update_flat_property_types()`  -- jobid 11
* * runs at 08:00
* `CALL update_lease_years_remaining()`  -- jobid 12
* * runs at 09:00
* `CALL update_shared_ownership_flag()`  -- jobid 13
* * runs at 10:00
* `CALL update_minsizeft_from_text();`  -- jobid 4 (update_minsizeft_job)
* * runs at 23:00

To regenerate the list above:
```
SELECT string_agg(
    format(E'* `%s`  -- jobid %s%s\n* * runs %s', command, jobid, ' ('||jobname||')',
        CASE WHEN (s[3], s[4], s[5]) = ('*', '*', '*') AND s[1] ~ '^[0-9]+$' AND s[2] ~ '^[0-9]+$'
            THEN format('at %s:%s', trim(to_char(s[2]::int, '00')), trim(to_char(s[1]::int, '00')))
        ELSE 'on '||schedule END)
    , E'\n' ORDER BY
        CASE WHEN s[2] ~ '^[0-9]+$' THEN s[2]::int END,
        CASE WHEN s[1] ~ '^[0-9]+$' THEN s[1]::int END,
        s[2], s[1], jobid)
FROM cron.job
CROSS JOIN LATERAL string_to_array(schedule, ' ') s
```
