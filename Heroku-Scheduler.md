Heroku Scheduler adds the ability to run regular jobs.

* Heroku add-on: https://elements.heroku.com/addons/scheduler

## Instructions

* Run `heroku addons:create scheduler` to add
* Run `heroku addons:open scheduler` to open in browser
* Add new job
  * Set command to `./bin/rails runner 'DailyJob.perform_now'`
  * Set frequency to daily