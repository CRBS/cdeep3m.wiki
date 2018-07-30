[aws]: https://aws.amazon.com/
[ec2]: https://aws.amazon.com/ec2/
[p2]: https://aws.amazon.com/ec2/instance-types/p2/
[p3]: https://aws.amazon.com/ec2/instance-types/p3/
[global_infrastructure]: https://aws.amazon.com/about-aws/global-infrastructure/
[cloudformation]: https://aws.amazon.com/cloudformation/
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell
[pricing]: https://aws.amazon.com/ec2/pricing/on-demand/
[ec2keypair]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
[ipv4cidr]: https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing
[ipv4]: https://en.wikipedia.org/wiki/IPv4
[stack]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html

This page describes steps to run Deep3m via an [AWS][aws] [EC2][ec2] instance via [CloudFormation][cloudformation].

[Disclaimer](Disclaimer)


**WARNING: Running the CloudFormation stack described below will result in EC2 charges ($0.9-$3 per hour runtime)**

## Prerequisites

* [AWS][aws] account
* Ability to launch [p2][p2] or [p3][p3] instances. To check [click here.](Check-and-increase-AWS-EC2-limits)
* A [ssh][ssh] client
* Import or create [AWS key pair][ec2keypair] used to connect to instance via [ssh][ssh]. 
## Step 1 Launch CDeep3m CloudFormation Create Stack

**Click** the **Launch Stack** icon below to launch the CDeep3m CloudFormation template which will spin up 1 EC2 instance (~20 minutes to bootup):

**Link below will launch in Oregon Region:**

[![Launch CDeep3m AWS CloudFormation link](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-west-2#/stacks/new?stackName=cdeep3m-stack-1-2-2&templateURL=https://s3-us-west-2.amazonaws.com/cdeep3m-releases/1.2.2/cdeep3m_1.2.2_basic_cloudformation.json)

**WARNING: Running the above CloudFormation stack will result in EC2 charges**

## Step 2 Create Stack - Select Template

Clicking the **Launch Stack** icon above will open a new window in the browser as seen below. 

Click the **Next** button circled in red below.

![Initial create stack page](images/initial_create_stack_page.png)

## Step 3 Create Stack - Specify Details
After clicking **Next** a page similiar to the one below will be displayed. 

This page lets one configure details about the [CloudFormation][cloudformation] stack. Information about the fields are below this figure. 

When satisfied with configuration click **Next** circled in red.

![Configure stack](images/configure_stack.png)

![Stack name field](images/configure_stack_stack_name.png)

 * This field sets the name of the stack. By default CDeep3m [CloudFormation][cloudformation] template uses the name **deep3m-stack-vVERSION**, but can be customized if desired. 


**NOTE:** Duplicate stack names are **NOT** allowed so multiple launches will require adjustment of this field.

![GPU disksize field](images/configure_stack_gpudisksize.png)

 * This field sets the size of the disk on the GPU [EC2][ec2] instance to spin up. The default is **100** gigabytes. 

![GPU instance type field](images/configure_stack_gpuinstancetype.png)

 * Defines, via dropdown, type of [EC2][ec2] instance to spin up. [p3][p3] instances are faster, but more expensive then [p2][p2] instances. See [Pricing][pricing] for current prices.

![Keypair field](images/configure_stack_keyname.png)

 * Sets [ssh][ssh] [Keypair][ec2keypair] to add to the GPU [EC2][ec2] instance that will be spun up. This field is a dropdown listing [Keypairs][ec2keypair] already setup with [AWS][aws] account. This must be set otherwise it will **NOT** be possible to [ssh][ssh] into the gpu machine. [Click here for more information on AWS EC2 Keypairs][ec2keypair]

![SSH Location field](images/configure_stack_sshlocation.png)

 * Sets what [IPV4][ipv4] ip addresses are allowed to access GPU [EC2][ec2] instance. This field expecs an [IPV4 Cidr][ipv4cidr]. The default value of **0.0.0.0/0** allows access from everywhere and is **NOT** recommended. It is probably better to set the ip address to the address of your machine. Sites like (https://www.whatismyip.com/) can get retrieve your ip address and the cidr notation for single address is just the address with **/32** added to the end. 


When satisfied with configuration click **Next**

## Step 4 Create Stack - Options
This next page offers more configuration options, but these can be skipped. Just scroll down and click **Next** which circled in red in the figure below to review the stack configuration:

![More configuration options](images/options_top.png)

## Step 5 Create Stack - Review

This next page (as shown below in figure) lets one review the configuration of the stack to be created. If satisfied click **Create** (circled in red below):

![Create stack review page](images/create_stack.png)

## Step 6 CloudFormation Console

After creating the [stack][stack] from the previous step. The next page displayed will look like the figure below. Click the refresh icon circled in red.

![CloudFormation Console](images/first_page_after_stack_created.png)

After clicking on the refresh icon the view should change to a table and a row should show the created [CloudFormation][stack] like the following figure:

![CloudFormation console with stack](images/stack_after_refresh.png)

## Step 7 CloudFormation Table view - Waiting for Completion of Stack Creation

To get detailed views of information about the stack being created click in two locations circled in red. Once in the row with the stack (NOT on stack name since that will take you to a detailed view) and once on the icon to bring up the lower detail panel.

![detailed view](images/detailed_tableview.png)

## Step 8 CloudFormation Table view - Outputs view

When status for [CloudFormation stack][stack] is green and says **CREATE_COMPLETED** (Could take 10 minutes) click on tab circled in red and select **Outputs**

![switching tabs](images/switching_tabs.png)

## Step 9 Get Public IP Address

Note the ip address circled in red. This will appear and be available once the [CloudFormation stack][stack] has completed.  

![public ip address](images/get_public_address.png)

## Step 10 Connecting to server and running CDeep3M

Below are instructions for running CDeep3M with a pre-trained model or starting from scratch and training a model before running prediction.

[Click here to return to Tutorial 2](https://github.com/CRBS/cdeep3m/wiki/Tutorial-2:-Launch-and-train-CDeep3M)

[Demorun 1 Running prediction with pre trained model](Demorun-1-Running-prediction-with-pre-trained-model)

[Demorun 2 Running small training and prediction with mito testsample dataset](Demorun-2-Running-small-training-and-prediction-with-mito-testsample-dataset)

## Shutting down CloudFormation stack

**WARNING:** Until this operation described below is done AWS charges will continue to acrue

[Click here for instructions on how to shutdown/delete CloudFormation stack created above](Shutting-down-CDeep3M-AWS-CloudFormation)

