Scout provides application monitoring and alerting.

1. Open addon from Heroku app
1. Go to Alerts
    1. In Alert conditions add the following conditions:
        1. apdex <= 0.9 for 5 minutes 
        1. response_time_average >= 30 for 5 minutes
        1. errors >= 1 for 5 minutes
        1. throughput >= xxx for 5 minutes
    1. In Notification Groups add some channels
1. Go to app Settings
    1. Set up Github integration