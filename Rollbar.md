Rollbar provides error notifications.

* Website: https://rollbar.com/
* Heroku add-on: https://elements.heroku.com/addons/rollbar

## Instructions

* Run `heroku addons:create rollbar` to add
* Run `heroku addons:open rollbar` to open in browser
* Go to Settings
  * Go to Project Access Tokens
    * Add new Access Token
      * Set name and permission to post_client_item
      * Copy token and run `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
    * Add rate limits to all tokens (e.g. 10 per hour for free plan)
  * Source control > Enable Github