Instructions for manual steps to configure services

## AWS Account

Good practices for all AWS accounts.

* Go to AWS console
* My Account
  * Set "Alternate Contacts" to be used for various notifications
* My Billing
  * Create "Budgets" to limit total spend
  * In "Preferences" turn on "Receive PDF Invoice By Email"
* Trusted Advisor (security suggestions)
  * Fix any issues it finds
  * In "Preferences" turn on email notifications
* IAM (Identity and Access Management)
  * Fix any bad security status

## Heroku Addon PostgreSQL

To create regular database backups

```
heroku pg:backups:schedule --at '02:00 UTC' --app company-cms-production
```

## Heroku Addon Rollbar

Rollbar provides error notifications.

1. Open addon from Heroku app
1. In Settings
    * In General select a Timezone
    * In Project Access Tokens copy post_client_item token and run:\
      `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
    * In Source control enable Github

## Heroku Addon Scheduler

Heroku Scheduler adds the ability to run regular jobs.

1. Open addon from Heroku app
1. Add new job
1. Set command to `./bin/rails runner 'DailyJob.perform_now'`
1. Set frequency to daily

## Heroku Addon Scout

Scout provides application monitoring and alerting.

1. Open addon from Heroku app
1. Go to Alerts
    1. In Alert conditions set up some conditions
    1. In Notification Groups add some channels
1. Go to app Settings
    1. Set up Github integration