The following optional steps can be followed to add extra services for deployment.

## Amazon Web Services

* [AWS Account](https://github.com/obduk/aws/wiki) settings
* SES (Email alternative to sendgrid)
  * Use DKIM

## Heroku Add-ons

* loader.io (load testing)
  * Target host - add domain for the site
  * Tests - new test
    * Schedule regular check
* newrelic (system metrics)
  * Synthetics
    * Add ping check for each domain
    * In advanced, verify SSL
  * Alerts
    * Add Policy for app with conditions
      * APM > "Apdex < 0.9 for at least 5mins"
      * Synthetics for each domain
* papertrail (logging)
  * Settngs
    * Archives > set bucket name to backups bucket
    * Profile > Time Zone
  * Alerts
    * Add email for Heroku
* rollbar (error notifications)
  * Settings
    * Project Access Tokens
      * Add new Access Token - Set name and permission to post_client_item
      * Add rate limits to all tokens
    * Notifications > Enable Github Issues
    * Source control > Enable Github
* scheduler (job runner)
  * Add `./bin/rails runner 'DailyJob.perform_now'`
* [[scout]] for system metrics

## Services

* CloudFlare (firewall)
  * Enable Full SSL
* DMARC Analyzer (email checker)
  * Add DNS record for each domain with email
  * Send reports
* [[Google Analytics]] (visitor statistics)
* [[Google Login]]