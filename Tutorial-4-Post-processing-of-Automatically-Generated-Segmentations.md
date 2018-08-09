[imod]: https://bio3d.colorado.edu/imod/
[mrc]: https://en.wikipedia.org/wiki/MRC_(file_format)
[sbem]: http://www.gatan.com/techniques/serial-block-face-imaging
[zip]: https://en.wikipedia.org/wiki/Zip_(file_format)
[cygwin]: http://www.cygwin.com/
[png]: https://en.wikipedia.org/wiki/Portable_Network_Graphics
[tif]: https://en.wikipedia.org/wiki/TIFF
[aws]: https://aws.amazon.com/
[ssh]: https://www.ssh.com/ssh/

This page provides instructions on how to convert results of CDeep3M (probability map images) into 3D models as well as perform some basic filtering and obtain some quantitative metrics of segmented objects

[Tutorial 2: Launch and train CDeep3M](https://github.com/CRBS/cdeep3m/wiki/Tutorial-2-Launch-and-train-CDeep3M)

## Goals

1. Convert output of CDeep3M results to 3D models
1. Apply filters to the automatic output to improve its accuracy
1. Obtain quantitative metrics (volume, surface area, centroid) of segmented objects

## Requirements

* Running CDeep3M instance from [Tutorial 2: Launch and train CDeep3M](Tutorial-2-Launch-and-train-CDeep3M)
* Command line terminal (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)
* [Ssh client][ssh] (on Windows the Cygwin Terminal that is installed with [IMOD][imod] will work)
* [IMOD][imod] If not done earlier [install instructions can be found here][imodinstall]
