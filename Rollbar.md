Rollbar provides error notifications.

* Website: https://rollbar.com/
* Heroku add-on: https://elements.heroku.com/addons/rollbar

## Instructions

1. Run `heroku addons:create rollbar` to add
1. Run `heroku addons:open rollbar` to open in browser
1. Go to Settings
    1. Go to Project Access Tokens
        1. Add new Access Token
            1. Set name and permission to post_client_item
            1. Copy token and run `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
        1. Add rate limits to all tokens (e.g. 10 per hour for free plan)
    1. Source control > Enable Github