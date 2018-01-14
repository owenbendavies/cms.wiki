Papertrail provides logging storage and search.

* Website: https://papertrailapp.com/
* Heroku add-on: https://elements.heroku.com/addons/papertrail
## Instructions

1. Run `heroku addons:create papertrail` to add
1. Run `heroku addons:open papertrail` to open in browser
1. Go to Settings
    1. In Profile set Time Zone
    1. In Archives
        1. Set S3 bucket
        1. Set bucket name to logs bucket
        1. Set path to "papertrail"
1. Go to Events
    1. Select platform errors
    1. Create alert
    1. Select Email
    1. Select 10 minutes
    1. Add email address
    1. Create