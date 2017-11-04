This page documents the steps to create an Amazon AMI image with deepEM3D and the special version of caffe installed and working. 

WARNING THIS PAGE MAY CONTAIN ERRORS, FOLLOW INSTRUCTIONS AT YOUR OWN RISK!!!


Raw notes to be cleaned up and formatted properly:

```Bash
# Used this ami: Deep Learning AMI Ubuntu Linux - 2.2_Aug2017 (ami-599a7721)
git clone https://github.com/coleslaw481/caffe_nd_sense_segmentation.git
cd caffe_nd_sense_segmentation
cp Makefile.config.example Makefile.config
sed -i "s/ \/usr\/local\/include/\/usr\/local\/include \/usr\/include\/hdf5\/serial\//g" Makefile.config
sed -i "s/^# OPENCV_VERSION := 3/OPENCV_VERSION := 3/g" Makefile.config
sed -i "s/hdf5/hdf5_serial/g" Makefile
make -j 2 all
make test
make runtest
```

Update 11/3 run:

```Bash
New AMI: Deep Learning AMI Ubuntu Linux - 2.4_Oct2017 (ami-f1d51489)
```