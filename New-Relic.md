New Relic provides application monitoring and alerting.

* Website: https://newrelic.com/
* Heroku add-on: https://elements.heroku.com/addons/newrelic

## Instructions

1. Run `heroku addons:create newrelic` to add
1. Run `heroku addons:open newrelic` to open in browser
1. Alerts
    1. Go to Alert Policies
    1. Add new
    1. Set name as app name
    1. Create condition
    1. Select APM
    1. Select application
    1. Define threshold: Apdex < 0.9 for at least 5mins 
1. Go to Synthetics
    1. Add new
    1. Select ping
    1. Set name as hostname
    1. Set url as https://www.example.com/system/health.txt
    1. Set validation string as "ok"
    1. In advanced
        1. Select Verify SSL
        1. Select redirect is failure
    1. Select location
    1. Add to existing alert policy