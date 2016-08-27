crontab
```apache
# Edit this file to introduce tasks to be run by cron.
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/le-renew.log
0 0 4 1 * for i in /etc/webalizer/*.conf; do webalizer -c $i; done;

#Run tracker updater every 6 hours
0 */4 * * * sh /var/www/trackr.moe/dev/public_html/_scripts/update.sh

#Run site tests
0 22 * * * bash /var/www/trackr.moe/dev/public_html/_scripts/test_sites.sh

```