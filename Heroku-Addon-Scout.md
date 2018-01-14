Scout provides application monitoring and alerting.

* Website: https://scoutapp.com/ 
* Heroku add-on: https://elements.heroku.com/addons/scout

## Instructions

1. Run `heroku addons:create scout` to add
1. Run `heroku addons:open scout` to open in browser
1. Go to Alerts
    1. In Alert conditions add the following conditions:
        1. apdex <= 0.9 for 5 minutes 
        1. response_time_average >= 30 for 5 minutes
        1. errors >= 1 for 5 minutes
        1. throughput >= xxx for 5 minutes
    1. In Notification Groups add some channels
