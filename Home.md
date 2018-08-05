A Content Management System (CMS) written with Ruby on Rails. Although it is a working project, it was not created with the intention of being a production system. Instead this has been my practice project over the years, used for testing new ideas.

# Development

1. Mac installation 
    1. Install Homebrew from https://brew.sh/
    1. `brew install imagemagick node postgresql rbenv yarn` to install dependencies
    1. `brew cask install docker` to install docker
1. Setup
    1. `docker-compose up -d` to start services
    1. `./bin/setup` to set up the system
1. Test
    1. `./bin/test` to run all tests
    1. `./bin/test spec/models/user_spec.rb` to run one test or folder
    1. `./bin/quality` to run code quality checks
1. Local server
    1. `./bin/run` to start services
    1. Visit http://localhost:3000/ to access the site
    1. Visit http://localhost:1080/ to check emails
    1. Visit http://localhost:8080/ to view API docs

# Deployment

Steps to deploy the application using AWS and Heroku. 

1. Choose a REGION, either United States (us-east-1) or Europe (eu-west-1)
1. Choose an APP NAME (can only contain lowercase letters, numbers, and dashes)
1. [[AWS CloudFormation]] - provisions AWS services.
1. [[AWS SES]] - Email sending.
1. [[AWS Cognito]] - User management.
1. [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

# Deployment optional services

### Amazon Web Services

* [[AWS Account]] - Good practices for all AWS accounts
* [[AWS CloudTrail]] - Track account user activity and API usage
* [[AWS Config]] - AWS account resource versioning

### Heroku Add-ons

* [[Heroku Addon Loader IO]] - load testing
* [[Heroku Addon New Relic]] - application monitoring
* [[Heroku Addon Papertrail]] - logging
* [[Heroku Addon Rollbar]] - error notifications
* [[Heroku Addon Scheduler]] - job runner
* [[Heroku Addon Scout]] - application monitoring

### Services

* [[Cloudflare]] - firewall
* [[DMARC Analyzer]] - email delivery reports
* [[Google Analytics]] - visitor statistics
* [[Google Login]]

