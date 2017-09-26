Steps for using CloudFormation to automatically set up AWS services.

1. Go to AWS CloudFormation
1. Select the region matching the Heroku region (United States = us-east-1, Europe = eu-west-1)
1. Create a new stack
1. Upload [cloudformation/app.yaml](https://github.com/obduk/cms/blob/master/cloudformation/app.yaml)
1. Set stack name the same as Heroku app name
1. Select the capabilities tick box
1. Create
1. When complete, copy outputs to set in Heroku