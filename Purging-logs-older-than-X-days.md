## Attention
The Lounge owns the sqlite DBs. It assumes it is the sole program that writes to the database and may not handle it well if a different process is taking a write lock on the database. Stop The Lounge whenever you mess with the DB.  
You have been warned.

## Cronjob approach to only delete sqlite DBs
For those that want to keep the disk usage low (like me), you'll probably want to purge the sqlite3 database often.

This will help you to keep your sqlite3 database file just with messages **newer** than 7 days.

In your terminal type `crontab -e` and add the following to your crontab file:

`0 0 * * * sqlite3 /home/user/.thelounge/logs/USER.sqlite3 "delete from messages where time < strftime('%s', datetime('now', '-7 day'))*1000; VACUUM;" >/dev/null 2>&1`

This will run the query every day at midnight and will purge the database from messages older than 7 days. Then it will run a _VACUUM_ to compact the sqlite file.

**NOTE**: Remember to edit the paths to fit your setup

## Delete uploaded files, text and sqlite logs 

Alternatively you may also want to clean up user uploaded files and raw logs in addition to the sqlite DBs.
Here is a full bash script to manage that (run it as the same user The Lounge runs as):

```bash
#!/usr/bin/env bash
#### CONFIG

path=/etc/thelounge
max_lines_logs=1000
max_days_log_sqlite=120

# uploaded images
max_days_uploads=90

#### SCRIPT
for filename in $path/logs/*.sqlite3; do
    sqlite3 "$filename" "delete from messages where time < strftime('%s', datetime('now', '-$max_days_log_sqlite day'))*1000; VACUUM;"
done

find $path/uploads -type f -ctime +$max_days_uploads -delete

find $path/logs/ -name "*.log" -print0 | while read -d $'\0' file
do
    tail -n $max_lines_logs $file > /tmp/file.tmp
    mv /tmp/file.tmp $file
done

output=$(service thelounge status | grep -i 'running\|stopped'| awk '{print $3}')
if [ "$output" != "(running)" ]; then
    service thelounge start
fi
```