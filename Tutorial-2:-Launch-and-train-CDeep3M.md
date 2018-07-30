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

[Tutorial 1: Generating training data with IMOD](https://github.com/CRBS/cdeep3m/wiki/Tutorial-1:-Generating-training-data-with-IMOD)

## Goals

1. Launch CDeep3M instance in [Amazon Web Services (AWS)][aws]
1. Upload training data to CDeep3M instance
1. Run CDeep3M train
1. Check on CDeep3M train status

## Requirements

* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)
* [Ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)

## Step 1 Launch CDeep3M instance on AWS

[Follow these instructions to launch CDeep3M instance on AWS](Launching-CDeep3m-via-AWS-CloudFormation)

## Step 2 Download and unzip dataset two

**A.** Download the [ZIP][zip] file entitled **[datasettwo.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasettwo.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasettwo.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
unzip $HOMEPATH/Downloads/datasettwo.zip
```

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasettwo**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasettwo**).

**C.** Open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasettwo
```

**E.** List the directory's contents using the `ls` command. you should see one directory, **_train_**

## Step 3 Upload dataset two to CDeep3M instance

## Step 4 Run CDeep3M train job

## Step 5 Check CDeep3M train job status

## Step 6 Download results