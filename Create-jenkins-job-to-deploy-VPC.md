Create jenkins job to deploy VPC #183
balogunrash edited this page 3 days ago · 12 revisions
This page contains how to use jenkins job to deploy VPC in AWS.

To run this job successfully ,you will need to do below steps

{1) Create a credential for your jenkins called "github-common-access" using your github username and token. Because this code is pulling a private repo {https://github.com/fuchicorp/cluster-infrastructure} from github it will be using this credential to be able to pull sucessfully.

(2) Create a credential in jenkins called "aws-access" and bind this credential to below 2 variables. This credential should be created with the d access-key-id and secret-access-key generated when you create a IAM role with fullaccess in AWS. Variables are

{a} AWS_SECRET_ACCESS_KEY

{b} AWS_ACCESS_KEY_ID