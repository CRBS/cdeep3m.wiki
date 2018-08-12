[aws]: https://aws.amazon.com/
[keypair]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
[iam]: https://www.amazonaws.cn/en/iam/
[iambest]: http://docs.amazonaws.cn/en_us/IAM/latest/UserGuide/best-practices.html
[awsimport]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#how-to-generate-your-own-key-and-import-it-to-aws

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

**NOTE:** The red arrow points to the region which should be set, by the link in [Step 1](How-to-import-key-pair-into-us-west-2-region#step-1-login-to-aws), to **Oregon**.

**B.** In the **Import Key Pair** dialog click **Choose File** button circled in red below:

![AWS import key pair dialog](images/awsimportkeypairdialog.png)

**C.** Select **public** ssh key in File dialog

 1. If coming from [Tutorial 2](Tutorial-2-Launch-and-train-CDeep3M#step-1-launch-cdeep3m-instance-on-aws) and you used instructions to generate ssh key via Cygwin then navigate to **_c:\cygwin\home\\\<YOUR USERNAME\>\\.ssh_** and select **_id_rsa.pub_** in File dialog as seen below:

    ![Select public key dialog](images/selectpublickeyfiledialog.png)

 1. If coming else where [click here for instructions][awsimport]

**D.** Set name of key (pointed to by red arrow), names must be unique and click **Import** button circled in red below:

![Click import in import dialog](images/awsimportdialogset.png)

**E.** If import is successful the keypair will be visible on the EC2 keypair page as seen below:

![Click import in import dialog](images/awskeyafterimport.png)

## End

Congratulations on adding a keypair!!! 

[Click here to return back to tutorial 2](Tutorial-2-Launch-and-train-CDeep3M#step-1-launch-cdeep3m-instance-on-aws) 

[Or click here for more information about AWS keypairs][keypair] 












