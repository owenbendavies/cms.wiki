Rollbar provides error notifications.

1. Open addon from Heroku app
1. In Settings
    * In General select a Timezone
    * In Project Access Tokens copy post_client_item token and run:  
      `heroku config:set ROLLBAR_CLIENT_TOKEN=xxx`
    * In Source control enable Github