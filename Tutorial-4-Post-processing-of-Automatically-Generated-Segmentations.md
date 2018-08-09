[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[aws]: https://aws.amazon.com/
[ssh]: https://www.ssh.com/ssh/
[imodinstall]: https://github.com/CRBS/nbcrtrainingvm/blob/master/Installation_instructions_for_required_tools.pdf


This page provides instructions on how to create and quantify 3D models from CDeep3M results created in:

[Tutorial 3: Run CDeep3M](Tutorial-3-Run-CDeep3M)

## Goals

1. Convert output of CDeep3M results to 3D models
1. Apply filters to the automatic output to improve its accuracy
1. Obtain quantitative metrics (volume, surface area, centroid) of segmented objects

## Requirements

* Running CDeep3M instance from [Tutorial 2: Launch and train CDeep3M](Tutorial-2-Launch-and-train-CDeep3M)
* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)
* [ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)
* [IMOD][imod] If not done earlier [install instructions can be found here][imodinstall]

## Step 1 Download dataset four

## Step 2 Convert Mitochondrial Probability Maps to [MRC][mrc]

## Step 3 Alter the Header Info of Converted [MRC][mrc] Stack

## Step 4 Generate Contours from Probability Map Stack

## Step 5 Create 3D Meshes from Contours

## Step 6 Split the Model into Spatially Separated Objects

## Step 7 Filter the Objects Based on Morphology

## Step 8 Quantifying the Results Using IMOD

## Step 9 Generate Contours using thresholding

## Step 10 Manual Proofreading/Correction of the Results
 
## End

Congratulations you have finished the tutorials!!!
