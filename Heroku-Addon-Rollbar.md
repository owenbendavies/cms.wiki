Rollbar provides error notifications.

1. Open addon from Heroku app
1. In Settings
    1. In General select a Timezone
    1. In Project Access Tokens copy post_client_item token and run `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
    1. In Source control enable Github