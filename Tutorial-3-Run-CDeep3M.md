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

* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)
* [Ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work just fine)

## Step 1 Download and unzip dataset three

**A.** Download the [ZIP][zip] file entitled **[datasetthree.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
unzip $HOMEPATH/Downloads/datasetthree.zip
```

![Terminal showing unzip of datasetthree.zip file](images/tutorial2/download3.png)

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasetthree**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasetthree**).

**C.** If not already open already, open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasetthree
```

**E.** List the directory's contents using the `ls` command. you should see one file, **_sbem_volume.mrc_** 

![Terminal showing contents of datasetthree.zip file](images/tutorial3/download3ls.png)



## Step 3 Upload dataset three to CDeep3M instance

## Step 4 Run CDeep3M job

## Step 5 Check CDeep3M job status

## Step 6 Download results