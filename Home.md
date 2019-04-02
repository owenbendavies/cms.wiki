Instructions for manual steps to configure services

## AWS Account

1. Go to AWS console
1. Go to billing
1. Create budgets to limit total spend
1. In preferences turn on "Receive PDF Invoice By Email"
1. Go to trusted advisor and fix any issues
1. Go to IAM and fix any issues

## Google Cloud

1. `export CLOUDSDK_CORE_PROJECT=obduk-cms-staging`
1. `gcloud projects create ${CLOUDSDK_CORE_PROJECT}`
1. `gcloud iam service-accounts create terraform --display-name "Terraform runner account"`
1. `gcloud iam service-accounts keys create /tmp/gcloud_credentials.json --iam-account terraform@${CLOUDSDK_CORE_PROJECT}.iam.gserviceaccount.com`
1. `gcloud projects add-iam-policy-binding ${CLOUDSDK_CORE_PROJECT} --member serviceAccount:terraform@${CLOUDSDK_CORE_PROJECT}.iam.gserviceaccount.com --role roles/editor`
1. `gcloud services enable cloudresourcemanager.googleapis.com`
1. In CircleCI context add GCLOUD_KEYFILE_JSON with the contexts of credentials file in
1. Go to monitoring and create a StackDriver workspace

## Heroku Addon PostgreSQL

```
heroku pg:backups:schedule --at '02:00 UTC' --app obduk-cms-production
```

## Heroku Addon Rollbar

1. Open Rollbar from Heroku app
1. Go to Settings
1. In general select a timezone
1. In source control enable Github
1. In project access tokens copy post_client_item token and run the following:

```
heroku config:set --app obduk-cms-production ROLLBAR_CLIENT_TOKEN=xxx
```

## Heroku Addon Scheduler

1. Open Heroku Scheduler from Heroku app
1. Add new job
1. Set command to `./bin/rails runner 'DailyJob.perform_now'`
1. Set frequency to daily

## Heroku Addon Scout

1. Open Scout from Heroku app
1. Go to alerts and set conditions, groups and channels
1. Go to app settings and set up Github integration