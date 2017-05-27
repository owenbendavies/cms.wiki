New Relic provides application monitoring and alerting.

* Website: https://newrelic.com/
* Heroku add-on: https://elements.heroku.com/addons/newrelic

## Instructions

* Run `heroku addons:create newrelic` to add
* Run `heroku addons:open newrelic` to open in browser
* Alerts
  * Go to Alert Policies
  * Add new
  * Set name as app name
  * Create condition
  * Select APM
  * Select application
  * Define threshold: Apdex < 0.9 for at least 5mins 
* Go to Synthetics
  * Add new
  * Select ping
  * Set name as hostname
  * Set url as https://www.example.com/system/health.txt
  * Set validation string as "ok"
  * In advanced
    * Select Verify SSL
    * Select redirect is failure
  * Select location
  * Add to existing alert policy