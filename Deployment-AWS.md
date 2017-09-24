Steps for using CloudFormation to automatically set up AWS services.

1. Go to AWS CloudFormation
1. Select the region needed (for Heroku select either us-east-1 or eu-west-1)
1. Create a new stack
1. Upload [cloudformation/app.yaml](https://github.com/obduk/cms/blob/master/cloudformation/app.json)
1. The stack name will be used for resources such as S3 bucket, so set as something like `company-project-environment`, e.g. `myorg-cms-production`
1. Fill in any parameters as directed
1. Add any tags you want
1. Select the capabilities tick box
1. Create
1. When complete, copy outputs to set in Heroku