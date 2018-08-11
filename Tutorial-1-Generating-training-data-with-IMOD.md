[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[3dmodguide]: https://bio3d.colorado.edu/imod/doc/3dmodguide.html
[drawingtoolsvideo]: https://www.youtube.com/watch?v=BsNSVLIQ-cE
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[imodprogramlist]: https://bio3d.colorado.edu/imod/doc/program_listing.html
[imodinstall]: https://github.com/CRBS/nbcrtrainingvm/blob/master/Installation_instructions_for_required_tools.pdf


This page provides instructions on how to generate training data using [IMOD][imod] that can be used to train CDeep3M

## Goals

1. Use [IMOD][imod] program to get information about SBEM image stack
1. Generate a training dataset from training data using [IMOD][imod] to train CDeep3M

## Requirements

* [Follow these instructions to install IMOD and setup an ssh key][imodinstall]
* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)

## Step 1 Download and unzip the dataset

**A.** Download the [ZIP][zip] file entitled **[datasetone.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasetone.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasetone.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
unzip $HOMEPATH/Downloads/datasetone.zip
```

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasetone**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasetone**).

**C.** Open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasetone
```

**E.** List the directory's contents using the `ls` command. you should see two files, **_sbem_train.mrc_** and **_sbem_model.mod_**

![Terminal showing unzip of datasetone.zip file](images/tutorial1/download.png)

## Step 2 Determine the properties of the dataset

**A.** At the command line type `header sbem_train.mrc` and output like the following will be displayed:

![Detailed view showing output of header sbem_train.mrc](images/tutorial1/headerdetails.png)

 * The program `header` is part of the [IMOD][imod] software suite, and reads pertinent details from [MRC][mrc] files. [Click here for a list of tools in IMOD][imodprogramlist]

![Terminal showing output of header sbem_train.mrc](images/tutorial1/header.png)

## Step 3 Update [IMOD][imod] model file for training labels

To save time a model file **_sbem_model.mod_** has been included in **_datasetone.zip_** and already has all mitochondria traced **except for tile/slice 2**

**A.** Open the training data stack in 3dmod: `3dmod sbem_train.mrc`

![Window showing 3dmod after it opens sbem_train.mrc](images/tutorial1/open3dmod.png)

**B.** To save time open the existing model file **_sbem_model.mod_** by clicking **File -\> Open Model** in **3dmod** as seen in here:

![Shows file open in 3dmod](images/tutorial1/openmodel.png)

![Shows file open dialog in 3dmod](images/tutorial1/openmodel2.png)

Loaded model (mitochondria are outlined in green)

![Shows loaded model in 3dmod](images/tutorial1/openmodel3.png)


**C.** In this tutorial, we will be generating training data for mitochondria. Using the techniques described **TODO add link**, manually segment all instances of mitochondria in tile number **2** of your training data stack. 

For more information on segmentation and model files click [here][3dmodguide]. 

A useful video illustrating the use of IMOD's Drawing tools can be found [here][drawingtoolsvideo]

**D.** Be sure to save the model when done using the same name _sbem_model.mod_

## Step 4. Generate a Training label stack

**Goal:** generate a new [MRC][mrc] stack with same dimensions as the training images (we previously segmented)

All pixels inside of the traced contours value = 1,

All pixels outside of the traced contours value = 0.

Binary label stack will be created that will serve to tell the CDeep3M training algorithm where mitochondria are.

We will use the [IMOD][imod] program `imodmop` to generate this stack.

**A.** Create the binary label stack using the following command:

```Bash
imodmop -mask 1 sbem_model.mod sbem_train.mrc sbem_train_labels.mrc
```

(To understance the meaning of these arguments and the `imodmop` syntax, view the **imodmop** man page in the terminal by typing `man imodmop` -- to exit the man page type `q` 

**B.** Visuallize the label stack using 3dmod:

```Bash
3dmod sbem_train_labels.mrc
```
![Shows loaded binary mrc stack in 3dmod](images/tutorial1/binarymodel.png)

## Step 5 Generate training image and label [PNGs][png]

The CDeep3M training algorithm can take [PNGs][png] (or [TIFs][tif]). Since [PNG][png] files are smaller we will convert from [MRC][mrc] to [PNG][png]. 

**A.** First we need to make sub-directories under the **_train_** folder for images and labels
(The **'-p'** argument for `mkdir` will automatically create any missing parent directories):

```Bash
mkdir -p train/images
mkdir train/labels
```

**B.** Next, convert the [MRC][mrc] stack of raw training images to individually numbered [PNGs][png] using the [IMOD][imod] program `mrc2tif`. The **'-p'** forces conversion to [PNG][png], rant then [TIF][tif] and the **'x'** at end is needed by `mrc2tif` as a filename prefix:

```Bash
mrc2tif -p sbem_train_labels.mrc train/images/x
```

**C.** Convert the [MRC][mrc] stack of training labels to individually numbered [PNGs][png] using the [IMOD][imod] program `mrc2tif`:

```Bash
mrc2tif  sbem_train_labels.mrc train/labels/x
```

![Terminal showing commands to generate training data](images/tutorial1/gentrain.png)

## Next

Congratulations on completing Tutorial 1. 

[Click here to continue with Tutorial: 2 Launch and train CDeep3M](Tutorial-2-Launch-and-train-CDeep3M)
