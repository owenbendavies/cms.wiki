AWS CloudTrail tracks account user activity and API usage.

* Website: https://aws.amazon.com/cloudtrail/

## Instructions

1. Go to AWS CloudFormation
1. Go to US East (N. Virginia) region
1. Create a new stack
1. Upload [cloudformation/aws-cloudtrail.yaml](https://github.com/obduk/cms/blob/master/cloudformation/aws-cloudtrail.yaml)
1. The stack name will be used for the S3 bucket, so choose something globally unique which contains only lowercase letters, numbers, and dashes, e.g. "companyname-aws-cloudtrail"
1. Select the capabilities tick box
1. Create
