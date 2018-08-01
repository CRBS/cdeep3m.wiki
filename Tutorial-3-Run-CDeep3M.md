[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[aws]: https://aws.amazon.com/
[ssh]: https://www.ssh.com/ssh/

This page provides instructions on how to run CDeep3M with trained model created in:

[Tutorial 2: Launch and train CDeep3M](https://github.com/CRBS/cdeep3m/wiki/Tutorial-2-Launch-and-train-CDeep3M)

## Goals

1. Upload data to segment to CDeep3M instance
1. Run CDeep3M
1. Check on CDeep3M status

## Requirements

* Running CDeep3M instance from [Tutorial 2: Launch and train CDeep3M](Tutorial-2-Launch-and-train-CDeep3M)
* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)
* [Ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)

## Step 1 Download and unzip dataset three

**A.** Download the [ZIP][zip] file entitled **[datasetthree.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
unzip $HOMEPATH/Downloads/datasetthree.zip
```

![Terminal showing unzip of datasetthree.zip file](images/tutorial3/download3.png)

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasetthree**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasetthree**).

**C.** If not already open already, open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasetthree
```

**E.** List the directory's contents using the `ls` command. you should see one file, **_sbem_volume.mrc_** 

![Terminal showing contents of datasetthree.zip file](images/tutorial3/download3ls.png)

## Step 2 Extract images from MRC volume

**A.** CDeep3M works on stacks of images, but not [MRC][mrc] files so lets convert the volume. First lets create a directory to hold the images using the `mkdir` command as seen below

```Bash
mkdir images
```

**B.** To extract images we will use the `mrc2tif` program again. Run the following:

```Bash
mrc2tif -p sbem_volume.mrc images/x
```

**C.** The above should have populated the **_images/_** directory with [PNG][png] files as shown below:

## Step 2 Upload images to CDeep3M instance

**A.** Upload **_images_** directory to CDeep3M instance created in [Step 1](Tutorial-2-Launch-and-train-CDeep3M#step-1-launch-cdeep3m-instance-on-aws) \<PublicDNS\> can be found circled in red on [Step 9 from Launching CDeep3M via AWS CloudFormation](Launching-CDeep3m-via-AWS-CloudFormation#step-9-get-public-ip-address)

```Bash
ls train
scp -i ~/.ssh/id_rsa -r train ubuntu@<PublicDNS value from AWS>:/home/ubuntu/.
```

![Terminal showing upload of train directory to CDeep3M instance](images/tutorial3/uploadtrain.png)

**B.** Connect to CDeep3M instance

```Bash
ssh -i ~/.ssh/id_rsa ubuntu@<PublicDNS value from AWS>
```
![Terminal showing connection to CDeep3M instance](images/tutorial3/connect1.png)

**C.** Verify **_train_** directory was uploaded

```Bash
ls train
```

![Terminal showing verification of upload with ls train command](images/tutorial3/verifyupload.png)

## Step 3 Run CDeep3M job

## Step 4 Check CDeep3M job status

## Step 5 Download results