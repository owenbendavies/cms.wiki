AWS Cognito manages users.

* Website: https://aws.amazon.com/cognito/

## Instructions

1. Go to AWS Cognito user pool
1. Select the REGION
1. Users and Groups
    1. Create groups 'admin', 'sysadmin' and domains, e.g. 'www.example.com'
    1. Create user then add to groups
1. App client settings
    1. Enable Cognito User Pool
    1. Set callback urls `https://www.example.com/auth/cognito-idp/callback`
    1. Set signout urls `https://www.example.com/`
    1. Enable Authorization code grant
    1. Enable all Allowed OAuth Scopes
1. Set a Domain name then copy value to set in Heroku