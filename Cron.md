crontab
```cron
# m h  dom mon dow   command
30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/le-renew.log
0 0 4 1 * for i in /etc/webalizer/*.conf; do webalizer -c $i; done;

#Run tracker updater every 4 hours
15 */4 * * * perl /var/www/trackr.moe/trackr/public_html/_scripts/update_series.pl > /var/log/cron.log

#Run custom tracker updater every hour (Following Pages etc.)
0 * * * * perl /var/www/trackr.moe/trackr/public_html/_scripts/update_series_custom.pl > /var/log/cron.log

#Run title updater once a month.
45 12 1 * * perl /var/www/trackr.moe/trackr/public_html/_scripts/update_titles.pl > /var/log/cron.log

#Run site tests
35 22 * * * perl /var/www/trackr.moe/trackr/public_html/_scripts/test_sites.pl > /var/log/cron.log

#Email error logs
40 22 * * * perl /var/www/trackr.moe/trackr/public_html/_scripts/email_logs.pl > /var/log/cron.log

#Server Backup
0 23 * * * perl /var/www/trackr.moe/trackr/public_html/_scripts/backup_server.pl > /var/log/cron.log
```