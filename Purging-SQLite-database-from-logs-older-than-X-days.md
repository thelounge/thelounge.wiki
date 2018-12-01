For those that want to keep the disk usage low (like me), you'll probably want to purge the sqlite3 database often.

This will help you to keep your sqlite3 database file just with messages **newer** than 7 days.

In your terminal type `crontab -e` and add the following to your crontab file:

`0 0 * * * sqlite3 /home/user/.thelounge/logs/USER.sqlite3 "delete from messages where time < strftime('%s', datetime('now', '-7 day'))*1000;" >/dev/null 2>&1`

After that, hit `CTRL+X`, `Y` and `Enter`

This will run the query every day at midnight and will purge the database from messages older than 7 days.

**NOTE**: Remember to edit the paths to fit your setup