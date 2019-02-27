Heroku Scheduler adds the ability to run regular jobs.

1. Open addon from Heroku app
1. Add new job
1. Set command to `./bin/rails runner 'DailyJob.perform_now'`
1. Set frequency to daily