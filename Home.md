Create Jenkins job to deploy EKS
merycicek edited this page 2 hours ago · 2 revisions
This page contains how to use Jenkins job to deploy EKS in AWS.

Before starting you need to make sure to have below repositories in your machine.

git clone git@github.com:fuchicorp/cluster-infrastructure.git => cd cluster-infrastructure/aws/eks

git clone git@github.com:fuchicorp/jenkins-global-library.git

To be able to deploy the EKS cluster infrastructure, make sure you have finished with VPC deployment and configure "eks.tfvars" in your codes to be able to deploy EKS cluster.

To run this job successfully, you will need to do below steps

1- Create a credential for your Jenkins called "github-common-access" using your GitHub username and token. Due to pulling a private repo "https://github.com/fuchicorp/cluster-infrastructure" from GitHub it will be using this credential to be able to pull successfully.

2- Create a credential in Jenkins called "aws-access" and bind this credential to below 2 variables. This credential should be created with the d access-key-id and secret-access-key generated when you create a IAM role with full access in AWS. Variables are

a- AWS_SECRET_ACCESS_KEY

b- AWS_ACCESS_KEY_ID

There are two groovy files that are created to run this EKS Jenkins job. One of them is in jenkins-global-library "AwsEksDeployPipeline.groovy" which includes groovy script with AWS credentials. The other one that is placed in cluster-infrastructure repository "JenkinsDeployer.groovy" which includes three lines of codes to trigger terraform codes in cluster-infrastructure. Basically, you play with this two files to create a Jenkins job in Jenkins.
