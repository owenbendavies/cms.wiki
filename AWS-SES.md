AWS Simple Email Service (SES) is a email delivery service.

* Website: https://aws.amazon.com/ses/

## Instructions

1. Add new domain and select Generate DKIM Settings
1. Update DNS settings as instructed
1. Under Notifications Edit configuration
    1. Under SNS Topic Configuration select your applications SNS topics
1. Under MAIL FROM Domain Set MAIL FROM Domain
    1. Set as 'email' and select reject
    1. Update DNS settings as instructed