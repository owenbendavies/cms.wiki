Steps deploy the application using AWS and Heroku. 

1. Choose a REGION, either United States (us-east-1) or Europe (eu-west-1)
1. Choose an APP NAME (can only contain lowercase letters, numbers, and dashes)
1. Go to AWS CloudFormation
    1. Select the REGION
    1. Create a new stack
    1. Upload [cloudformation.yaml](https://github.com/obduk/cms/blob/master/cloudformation.yaml)
    1. Set stack name to APP NAME
    1. Select the capabilities tick box
    1. Create
    1. When complete, copy outputs to set in Heroku
1. [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

The following optional steps can be followed to add extra services.

## Amazon Web Services

* [[AWS Account]] - Good practices for all AWS accounts
* [[AWS SES]] - Email alternative to sendgrid

## Heroku Add-ons

* [[Heroku Addon Loader IO]] - load testing
* [[Heroku Addon New Relic]] - application monitoring
* [[Heroku Addon Papertrail]] - logging
* [[Heroku Addon Rollbar]] - error notifications
* [[Heroku Addon Scheduler]] - job runner
* [[Heroku Addon Scout]] - application monitoring

## Services

* [[Cloudflare]] - firewall
* [[DMARC Analyzer]] - email delivery reports
* [[Google Analytics]] - visitor statistics
* [[Google Login]]

