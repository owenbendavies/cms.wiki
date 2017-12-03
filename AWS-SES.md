AWS Simple Email Service (SES) is a email delivery service.

* Website: https://aws.amazon.com/ses/

## Instructions

* Add new domain and select Generate DKIM Settings
* Update DNS settings as instructed
* Under Notifications Edit configuration
    * Under SNS Topic Configuration select your applications SNS topics
* Under MAIL FROM Domain Set MAIL FROM Domain
    * Set as 'email' and select reject
    * Update DNS settings as instructed