Papertrail provides logging storage and search.

* Website: https://papertrailapp.com/
* Heroku add-on: https://elements.heroku.com/addons/papertrail
## Instructions

* Run `heroku addons:create papertrail` to add
* Run `heroku addons:open papertrail` to open in browser
* Go to Settings
  * In Profile set Time Zone
  * In Archives
    * Set S3 bucket
    * Set bucket name to logs bucket
    * Set path to "papertrail"
* Go to Events
  * Select platform errors
  * Create alert
  * Select Email
  * Select 10 minutes
  * Add email address
  * Create