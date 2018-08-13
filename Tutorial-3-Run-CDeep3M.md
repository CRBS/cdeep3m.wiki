[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[aws]: https://aws.amazon.com/
[ssh]: https://www.ssh.com/ssh/
[backtick]: https://www.computerhope.com/jargon/b/backquot.htm
[bashforloop]: http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-7.html
[convert]: https://www.imagemagick.org/script/convert.php

This page provides instructions on how to run CDeep3M with trained model created in:

[Tutorial 2: Launch and train CDeep3M](https://github.com/CRBS/cdeep3m/wiki/Tutorial-2-Launch-and-train-CDeep3M)

## Goals

1. Upload data to segment onto CDeep3M instance
1. Run CDeep3M
1. Check on CDeep3M status
1. Download results

## Requirements

* [Required tool installation instructions](Tutorial-required-tools)
* Completed [Tutorial 2: Launch and train CDeep3M](Tutorial-2-Launch-and-train-CDeep3M) and still have a running instance of CDeep3M

## Step 1 Download and unzip dataset three

**A.** Download the [ZIP][zip] file entitled **[datasetthree.zip](https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip)** from: 

https://github.com/CRBS/cdeep3m/wiki/data/datasetthree.zip

**B.** Unzip the contents to an easily accessible location:

 * **For Windows 7/8/10:** Unzip the file into a new folder in your home directory. If you used the [IMOD][imod] [cygwin][cygwin] install, the home directory will be **C:\Users\\<username\>** (for windows 10 it may be **C:\cygwin\home\\<username\>**) 

From the [cygwin][cygwin] terminal this can be done with this command (_$HOMEPATH_ is an environment variable in Windows set to the user's home directory):

```Bash
cd ~
unzip $HOMEPATH/Downloads/datasetthree.zip
```

 * **For Mac:** Unzip the file into a new folder (e.g. **/Users/\<username\>/datasetthree**).

 * **For Linux:** Unzip the file into a new folder (e.g. **/home/\<username\>/datasetthree**).

**C.** If not already open already, open your terminal program

**D.** Navigate to the directory to which you unzipped the dataset, using the `cd` command in the terminal:

```Bash
cd ~/datasetthree
```

**E.** List the directory's contents using the `ls` command. you should see one file, **_sbem_volume.mrc_** 

![Terminal showing unzip of datasetthree.zip file](images/tutorial3/download3.png)

## Step 2 Extract images from MRC volume

**A.** CDeep3M works on stacks of images, but not [MRC][mrc] files so lets convert the volume. First lets create a directory to hold the images using the `mkdir` command as seen below

```Bash
mkdir images
```

**B.** To extract images we will use the `mrc2tif` program again. Run the following:

```Bash
mrc2tif -p sbem_volume.mrc images/x
```

**C.** The above should have populated the **_images/_** directory with [PNG][png] files as shown below with `ls` command:

![Terminal showing extraction of images from sbem_volume.mrc with mrc2tif](images/tutorial3/extract.png)


## Step 3 Upload images to CDeep3M instance

**A.** Upload **_images_** directory to CDeep3M instance created in [Tutorial 2 - Step 1](Tutorial-2-Launch-and-train-CDeep3M#step-1-launch-cdeep3m-instance-on-aws). 

**NOTE:** This tutorial assumes `$cdeep3mhost` variable is set, [Click here for instructions](Tutorial-2-Launch-and-train-CDeep3M#step-3-upload-train-directory-to-cdeep3m-instance)

```Bash
scp -i ~/.ssh/id_rsa -r images ubuntu@$cdeep3mhost:/home/ubuntu/.
```

![Terminal showing upload of images directory to CDeep3M instance](images/tutorial3/upload.png)

**B.** Connect to CDeep3M instance and verify **_images_** directory was uploaded

```Bash
ssh -i ~/.ssh/id_rsa ubuntu@$cdeep3mhost
ls images
```

![Terminal showing connection to CDeep3M instance](images/tutorial3/connectandverify.png)

## Step 4 Run CDeep3M job

**A.** Run `screen` command and hit **enter** key to get past screen information.

```Bash
screen
```

**B.** Run CDeep3M prediction by invoking `runprediction.sh` 

[Information about runprediction.sh can be found here](runprediction.sh)

```Bash
runprediction.sh --augspeed 10 ~/model ~/images ~/predict
```
Output:

```Bash
octave: X11 DISPLAY environment variable not set
octave: disabling GUI features
Starting Image Augmentation
Check image size of:
/home/ubuntu/images/
Reading file: /home/ubuntu/images/x.000.png
z_blocks =

    1   80

Start up worker to generate packages to process
Start up worker to run prediction on packages
Start up worker to run post processing on packages

To see progress run the following command in another window:

tail -f /home/ubuntu/predict/logs/*.log
octave: X11 DISPLAY environment variable not set
octave: disabling GUI features
warning: your version of GraphicsMagick limits images to 16 bits per pixel
warning: called from
    imformats>default_formats at line 256 column 11
    imformats at line 79 column 3
    imageIO at line 106 column 11
    imread at line 106 column 30
    /home/ubuntu/cdeep3m/EnsemblePredictions.m at line 50 column 31
Saving Image # 1 of 80: /home/ubuntu/predict/ensembled/Segmented_0001.png
.
.
Saving Image # 80 of 80: /home/ubuntu/predict/ensembled/Segmented_0080.png
Elapsed time for merging predictions is 000024 seconds.

Prediction has completed. Results are stored in /home/ubuntu/predict/ensembled
Have a nice day!
```

![Terminal showing running CDeep3M prediction with runprediction.sh](images/tutorial3/runpredict.png)


## Step 5 Download results

**A.** Convert [PNG][png] files to [TIF][tif] files

Although this can be done after the download, lets convert the [PNG][png] files to [TIF][tif] files here since the [IMOD][imod] command we will be using in the next tutorial requires [TIF][tif] files. This will be done with the [ImageMagick command convert][convert] and a [bash for loop][bashforloop]. Run the following from the terminal (it is best to copy and paste this text):

**NOTE:** In the second line below the [backtick key][backtick] is used and **NOT** the single quote.

```Bash
mkdir ~/mitochondria
for Y in `/bin/ls ~/predict/ensembled` ; do convert ~/predict/ensembled/$Y ~/mitochondria/$Y.tif ; done
```

![Screenshot in terminal showing above convert command](images/tutorial3/convert_to_tif.png)

**B.** Verify conversion to [TIF][tif] by looking at contents of **_~/mitochondria_** directory. Run the following command to verify there are [TIF][tif] files like seen in screenshot below:

```Bash
ls ~/mitochondria
```

![Screenshot in terminal showing ls of mitochondria directory](images/tutorial3/verifyconvert.png)

**C.** Exit from `screen` and Cdeep3M instance

```Bash
exit
exit
```

**D.** From local terminal copy results back

```Bash
scp -i ~/.ssh/id_rsa -r ubuntu@$cdeep3mhost:/home/ubuntu/mitochondria ./mitochondria
```

**E.** View results

For **Windows** the following can be run:

```Bash
cd mitochondria
explorer .
```

The above will open a window showing a list of [PNG][png] image files (the result of CDeep3M). Double click on one of the files to see it in an image viewer as seen in screenshot below:

![Screenshot in windows showing contents of ensembled directory and of image result from cdeep3m](images/tutorial3/explorer.png)

For **Mac** the following can be run:

```Bash
cd mitochondria
open .
```

The above will open a window showing a list of [PNG][png] image files (the result of CDeep3M). Double click on one of the files to see it in an image viewer.

## Next

Congratulations on completing Tutorial 3.

[Click here to continue with Tutorial 4: Post processing of Automatically Generated Segmentations](Tutorial-4-Post-processing-of-Automatically-Generated-Segmentations)

**NOTE:** If you are **not** continuing to the next tutorial be sure to shutdown your CDeep3M to avoid incurring additional EC2 charges. 

[Instructions for shutdown can be found here](Shutting-down-CDeep3M-AWS-CloudFormation)