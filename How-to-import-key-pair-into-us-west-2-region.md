[aws]: https://aws.amazon.com/
[keypair]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
[iam]: https://www.amazonaws.cn/en/iam/
[iambest]: http://docs.amazonaws.cn/en_us/IAM/latest/UserGuide/best-practices.html

This page provides instructions on how to import an ssh key as a [keypair][keypair] via the [AWS console][aws]. 

## Step 1 Login to AWS 

**A.** [Click here to log into AWS console for oregon aka us-west-2 region](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#KeyPairs:sort=keyName).

 1. Enter 12 digit [IAM][iam] account id and click **Next** 

    ![AWS login console page](images/awsloginpage.png)

 1. Enter [IAM][iam] username and password and click **Sign in**

    ![AWS login console page](images/awsiamloginpage.png)

## Step 2 Import [keypair][keypair]

**A.** From the EC2 [keypair][keypair] page click **Import Key Pair** as seen circled in red below:

![AWS ec2 key pair page](images/awsclickimport.png)

**NOTE:** The red arrow points to the region which should be set, by the link in Step 1, to **Oregon**.

**B.** In the **Import Key Pair** dialog click **Choose File** button circled in red below:

![AWS import key pair dialog](images/awsimportkeypairdialog.png)






