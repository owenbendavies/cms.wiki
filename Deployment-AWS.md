Steps for using CloudFormation to automatically set up AWS services.

1. Go to AWS CloudFormation
1. For each item below in order:
    1. Select the region
        * Primary: the region where your app is hosted (same as Heroku region, either us-east-1 or eu-west-1)
        * All: Every region where your app is hosted, and us-east-1 region
    1. Create a new stack
    1. Upload the template
    1. Set stack name as `company-project-environment-stack`, e.g. `myorg-cms-production-sns`
    1. Fill in any parameters as directed
    1. Add any tags you want
    1. If needed, in capabilities tick box
    1. Create
    1. When complete, copy outputs to set in Heroku

| template | region |
|----------|--------|
| [cloudformation/sns.json](https://github.com/obduk/cms/blob/master/cloudformation/sns.json) | all
| [cloudformation/s3.json](https://github.com/obduk/cms/blob/master/cloudformation/s3.json)  | primary |
| [cloudformation/rds.json](https://github.com/obduk/cms/blob/master/cloudformation/rds.json)  | primary |
| [cloudformation/iam.json](https://github.com/obduk/cms/blob/master/cloudformation/iam.json)  | us-east-1 |
| [cloudformation/cloudfront.json](https://github.com/obduk/cms/blob/master/cloudformation/cloudfront.json)  | us-east-1 |