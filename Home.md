A Content Management System (CMS) written with Ruby on Rails. Although it is a working project, it was not created with the intention of being a production system. Instead this has been my practice project over the years, used for testing new ideas.

# Development setup

1. Download [Vagrant](https://www.vagrantup.com/)
1. Download [VirtualBox](https://www.virtualbox.org/)
1. `vagrant up` to start a virtual machine
1. `vagrant ssh` to log onto the virtual machine
1. `cd /vagrant` to go to the repository
1. `./bin/test` to run all tests
1. `./bin/test spec/models/user_spec.rb` to run one test or folder
1. `./bin/quality` to run code quality checks
1. `./bin/run` to spin up a development web server
1. Visit http://cms.test:3000/ to access the site
1. Visit http://cms.test:3000/emails to check development emails (e.g. forgot password emails)
1. Visit http://cms.test:3000/swagger to view API docs

# Deployment

Steps to deploy the application using AWS and Heroku. 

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
1. Follow the optional steps below to add extra services.

### Amazon Web Services

* [[AWS Account]] - Good practices for all AWS accounts
* [[AWS SES]] - Email alternative to sendgrid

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

