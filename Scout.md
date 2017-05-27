Scout provides application monitoring and alerting.

* Website: https://scoutapp.com/ 
* Heroku add-on: https://elements.heroku.com/addons/scout

## Instructions

* Run `heroku addons:create scout` to add
* Run `heroku addons:open scout` to open in browser
* Go to Alerts
  * In Alert conditions add the following conditions:
    * apdex <= 0.9 for 5 minutes 
    * response_time_average >= 30 for 5 minutes
    * errors >= 1 for 5 minutes
    * throughput >= xxx for 5 minutes
  * In Notification Groups add some channels
