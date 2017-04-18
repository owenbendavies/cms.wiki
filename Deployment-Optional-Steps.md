The following optional steps can be followed to add extra services for deployment.

## Amazon Web Services

* [AWS Account](https://github.com/obduk/aws/wiki) settings
* SES (Email alternative to sendgrid)
  * Use DKIM

## Heroku Add-ons

* loader.io (load testing)
  * Schedule regular check
* newrelic (system metrics)
  * Add Synthetics
  * Add Alerts
* papertrail (logging)
  * Archive to S3
  * Heroku alerts
  * Profile > Time Zone
* rollbar (error notifications)
  * Settings > Project Access Tokens
    * Add new Access Token
      * Name post_client_item
      * Just post_client_item permission
    * Add rate limits to all tokens
  * Settings > Notifications > Enable Github Issues
  * Settings > Source control > Enable Github
* scheduler (job runner)
  * Add `./bin/rails runner 'DailyJob.perform_now'`

## Services

* CloudFlare (firewall)
  * Enable Full SSL
* DMARC Analyzer (email checker)
  * Add DNS record for each domain with email
  * Send reports
* [[Google Analytics]] (visitor statistics)
* [[Google Login]]