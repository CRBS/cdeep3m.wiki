[aws]: https://aws.amazon.com/
[ec2]: https://aws.amazon.com/ec2/
[p2]: https://aws.amazon.com/ec2/instance-types/p2/
[p3]: https://aws.amazon.com/ec2/instance-types/p3/
[global_infrastructure]: https://aws.amazon.com/about-aws/global-infrastructure/
[cloudformation]: https://aws.amazon.com/cloudformation/
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell

This page describes steps to run Deep3m via an [AWS][aws] [EC2][ec2] instance via [CloudFormation][cloudformation].

WARNING THIS PAGE MAY CONTAIN ERRORS AND OMISSIONS. IN NO EVENT SHALL WE BE LIABLE TO ANY PARTY FOR DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST PROFITS, ARISING OUT OF THE USE OF THESE INSTRUCTIONS, EVEN IF THE WE HAVE BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

**WARNING: Running the CloudFormation stack described below will result in EC2 charges**

## Prerequisites

* [AWS][aws] account
* Ability to launch [p2][p2] or [p3][p3] instances. To check [click here.](Check-and-increase-AWS-EC2-limits)
* An [ssh][ssh] client

## Step 1 Launch Deep3m CloudFormation template

Click the icon below to launch the Deep3m CloudFormation template which will spin up 1 EC2 instance.

[![Launch Deep3m AWS CloudFormation link](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-west-2#/stacks/new?stackName=deep3m-stack-v0-2-0&templateURL=https://s3-us-west-2.amazonaws.com/deep3m-releases/0.2.0/deep3m_v0.2.0_basic_cloudformation.json)

**WARNING: Running the above CloudFormation stack will result in EC2 charges**

## Step 2 Click Next button

Clicking the launch image above will open a new window in the browser as seen below. Click the **Next** button circled in red below.

![Initial create stack page](images/initial_create_stack_page.png)

## Step 3 Configure stack

TODO

## Step 3 Launch stack

TODO

## Step 4 Create stack

## Step 5 Ssh to EC2 instance



