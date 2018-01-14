Heroku Scheduler adds the ability to run regular jobs.

* Heroku add-on: https://elements.heroku.com/addons/scheduler

## Instructions

1. Run `heroku addons:create scheduler` to add
1. Run `heroku addons:open scheduler` to open in browser
1. Add new job
    1. Set command to `./bin/rails runner 'DailyJob.perform_now'`
    1. Set frequency to daily