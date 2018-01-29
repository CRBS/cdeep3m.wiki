[ec2]: https://aws.amazon.com/ec2/
[p2]: https://aws.amazon.com/ec2/instance-types/p2/
[p3]: https://aws.amazon.com/ec2/instance-types/p3/
[global_infrastructure]: https://aws.amazon.com/about-aws/global-infrastructure/

This describes steps and check and request an increase in [EC2][ec2] instance limits for [p2][p2] and [p3][p3] instances. 

WARNING THIS PAGE MAY CONTAIN ERRORS AND OMISSIONS. IN NO EVENT SHALL WE BE LIABLE TO ANY PARTY FOR DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST PROFITS, ARISING OUT OF THE USE OF THESE INSTRUCTIONS, EVEN IF THE WE HAVE BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

TODO: Enable this: https://aws.amazon.com/blogs/devops/construct-your-own-launch-stack-url/

## Step 1 Log into AWS Management Console

Open a browser and go to AWS Management Console: https://aws.amazon.com/

## Step 2 Navigate to EC2 Dashboard

Type **ec2** in AWS Services search bar (circled in red below) and hit enter.

![Searching for ec2 in via AWS Services search bar on AWS Management Console landing page](images/ec2_from_console.png)

## Step 3 Navigate to Limits

In EC2 Dashboard click on **Limits** link (circled in red) on left side of page.

![Clicking Limits link from AWS Management Console](images/limits_link_on_ec2_page.png)

## Step 4 Select EC2 instance type to request limit increase

In Limits page scroll down to EC2 instance of interest. The current limit is listed. To increase the limit click on **Request limit increase** 

A red arrow points to this link for [p3.2xlarge][p3] instance type in the image below:

![Reviewing Limits and clicking request limit increase link](images/limits_page.png)


## Step 5 Fill out form to request limit increase

In **Regarding** section select **Service Limit Increase**

In **Limit Type** section select **EC2 Instances**

In **Request 1** sub-section select desired [region][global_infrastructure] from **Region** dropdown. **NOTE:** [p2][p2] and/or [p3][p3] instances are available only in some regions.

**Primary Instance Type** dropdown select ([p2.xlarge][p2] or [p3.2xlarge][p3] are the cheapest)

Set **Limit** dropdown to **Instance Limit**

Set **New limit value** to **1** if it was zero before. (requesting more then 1 or 2 initially may get rejected) 

In **Use Case Description** add text describing request. This seems to work:

```Bash
Hi,
  I would like to test out a caffe deep learning image segmentation algorithm which needs a powerful GPU.

Thank you
```

Be sure to choose a **Contact Method** and click **Submit** button. Requests are usually honored within a day or two.

![Request Limit increase page](images/limit_increase_request.png)


