[aws]: https://aws.amazon.com/
[keypair]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
[iam]: https://www.amazonaws.cn/en/iam/
[iambest]: http://docs.amazonaws.cn/en_us/IAM/latest/UserGuide/best-practices.html

This page provides instructions on how to import an ssh key as a [keypair][keypair] via the [AWS console][aws]. 

## Step 1 Login to AWS 

**A.** [Click this link to log into AWS console](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#KeyPairs:sort=keyName)

A page similar to the one below should appear:

![AWS login console page](images/awsloginpage.png)

**B.** Enter 12 digit [IAM][iam] account id and click **Next** and enter [IAM][iam] username and password replacing the values seen in example below and click **Sign in**:

**NOTE:** For security, it is best to create a separate [IAM][iam] user to use with AWS. [Click here for AWS IAM best practices][iambest].

![AWS login console page](images/awsiamloginpage.png)



