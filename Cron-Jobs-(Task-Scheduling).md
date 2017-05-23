Some features of AmSYS are best run periodically. Instead of manually doing this, you can schedule these tasks to run using [cron](https://en.wikipedia.org/wiki/Cron).  If you're unfamiliar with how to use it, follow [this guide](https://www.howtogeek.com/101288/how-to-schedule-tasks-on-linux-an-introduction-to-crontab-files/).


### Auto Update Cache
Add Cron Job to re-pull cached prices every 15 minutes.

1. crontab -e
2. */15 * * * * php /var/www/html/amsys/app/console amsys:cache:update

### Auto Update Contacts
Add Cron Job to check a provided API for new personal/corp/alliance contacts (used for authorization) every 30 minutes

1. crontab -e
2. */30 * * * * /Library/webserver/documents/amsys/app/console amsys:cron:run contacts
