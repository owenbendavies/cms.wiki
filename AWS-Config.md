AWS Config adds account resource versioning

* Website: https://aws.amazon.com/config/

## Instructions

1. Go to AWS CloudFormation
1. Go to US East (N. Virginia) region
1. Create a new stack
1. Upload [cloudformation/aws-config.yaml](https://github.com/obduk/cms/blob/master/cloudformation/aws-config.yaml)
1. The stack name will be used for the S3 bucket, so choose something globally unique which contains only lowercase letters, numbers, and dashes, e.g. "companyname-aws-config"
1. Select the capabilities tick box
1. Create
1. Go to every other region you use, and repeat