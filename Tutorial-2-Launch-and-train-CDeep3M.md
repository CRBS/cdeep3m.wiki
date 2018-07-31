[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[aws]: https://aws.amazon.com/
[ssh]: https://www.ssh.com/ssh/

This page provides instructions on how to train CDeep3M using training data generated in:

[Tutorial 1: Generating training data with IMOD](Tutorial-1-Generating-training-data-with-IMOD)

## Goals

1. Launch CDeep3M instance in [Amazon Web Services (AWS)][aws]
1. Upload training data to CDeep3M instance
1. Run CDeep3M train
1. Check on CDeep3M train status

## Requirements

* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)
* [ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)
* [Amazon Web Services (AWS)][aws] account

## Step 1 Launch CDeep3M instance on AWS

**WARNING:** The instructions on link below will launch a virtual machine on [AWS][aws] and charges will be incurred.

[Follow these instructions to launch CDeep3M instance on AWS](Launching-CDeep3m-via-AWS-CloudFormation)

## Step 2 Download dataset two

From the previous [tutorial](Tutorial-1-Generating-training-data-with-IMOD) you should have generated training data which is stored in the **_train_** directory and you should have a terminal open where the **_train_** directory is visible as seen here:

![Terminal showing unzip of datasettwo.zip file](images/tutorial2/download3.png)

If not, [click here](Download-datasettwo) to download training data that can be used for this tutorial.

## Step 3 Upload train directory to CDeep3M instance

**A.** Upload **_train_** directory to CDeep3M instance created in [Step 1](Tutorial-2-Launch-and-train-CDeep3M#step-1-launch-cdeep3m-instance-on-aws) \<PublicDNS\> can be found circled in red on [Step 9 from Launching CDeep3M via AWS CloudFormation](Launching-CDeep3m-via-AWS-CloudFormation#step-9-get-public-ip-address)

```Bash
ls train
scp -i ~/.ssh/id_rsa -r train ubuntu@<PublicDNS value from AWS>:/home/ubuntu/.
```

![Terminal showing upload of train directory to CDeep3M instance](images/tutorial2/uploadtrain.png)

**B.** Connect to CDeep3M instance

```Bash
ssh -i ~/.ssh/id_rsa ubuntu@<PublicDNS value from AWS>
```
![Terminal showing connection to CDeep3M instance](images/tutorial2/connect1.png)

**C.** Verify **_train_** directory was uploaded

```Bash
ls train
```

![Terminal showing verification of upload with ls train command](images/tutorial2/verifyupload.png)

## Step 4 Preprocess training data



## Step 5 Run CDeep3M train job

## Step 6 Check CDeep3M train job status

## Step 7 Download results