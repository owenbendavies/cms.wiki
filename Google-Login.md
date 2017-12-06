Google login enables users to log in with their Google account.

* Website: https://console.developers.google.com

## Instructions

1. Go to 'Credentials'
1. Create a new project
1. Go to 'OAuth consent screen'
1. Provide an 'email address' and 'product name'
1. Create some 'OAuth Credentials'
    1. Select 'Web application'
    1. Set a name
    1. Set 'Authorized redirect URIs', e.g. https://www.example.com/user/auth/google/callback
    1. Copy credentials and run `heroku config:set GOOGLE_CLIENT_ID=xxx GOOGLE_CLIENT_SECRET=xxx`
1. Enable the 'Contacts API' and 'Google+ API'