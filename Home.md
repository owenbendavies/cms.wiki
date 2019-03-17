Instructions for manual steps to configure services

## AWS Account

* Go to AWS console
* Go to Billing
  * Create budgets to limit total spend
  * In preferences turn on "Receive PDF Invoice By Email"
* Go to Trusted Advisor and fix any issues it finds
* Go to IAM and fix any bad security status

## Heroku Addon PostgreSQL

```
heroku pg:backups:schedule --at '02:00 UTC' --app obduk-cms-production
```

## Heroku Addon Rollbar

1. Open Rollbar from Heroku app
1. Go to Settings
1. In General select a Timezone
1. In Project Access Tokens copy post_client_item token and run:\
   `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
1. In Source control enable Github

## Heroku Addon Scheduler

1. Open Heroku Scheduler from Heroku app
1. Add new job
1. Set command to `./bin/rails runner 'DailyJob.perform_now'`
1. Set frequency to daily

## Heroku Addon Scout

1. Open Scout from Heroku app
1. Go to Alerts
    * Add alert conditions set up some conditions
    * Add notification groups add some channels
1. Go to app settings and set up Github integration