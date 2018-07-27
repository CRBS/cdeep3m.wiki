[imod]: https://bio3d.colorado.edu/imod/
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)

This page provides instructions on how to generate training data using [IMOD][imod] that can be used to train CDeep3M

## Goals

1. Use [IMOD][imod] program to get information about SBEM image stack
1. Generate a training dataset from training data using [IMOD][imod] to train CDeep3M

## Requirements

* [IMOD][imod] 
* ...

## Step 1 Download and unzip the dataset

**A.** Download the [ZIP][zip] file entitled **datasetone.zip** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasetone.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**)

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasetone**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasetone**).

**C.** Open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasetone
```

**E.** List the directory's contents using the `ls` command. you should see two files, _sbem_train.mrc_ and _sbem_model.mod_

## Step 2 Determine the properties of the Dataset

**A.** At the command line type `header sbem_train.mrc`

 * The program `header` is part of the [IMOD][imod] software suite, and reads pertinent details from MRC files. The output should contain the following:



