As a convenience a few datasets have been preloaded into the virtual machine launched by [Running CDeep3m via AWS CloudFormation](Running-CDeep3m-via-AWS-CloudFormation)

## Mito test sample dataset

The Mito test sample dataset is a very small dataset with 20 training images and labels along with 5 additional images that can be used to test the prediction. Each image is 1,024 x 1,024 pixels and is a 8-bit grayscale png file. The label images have 0 intensity for background and 1 intensity for features to be segmented.

This dataset is also distributed with the CDeep3M source code as well as the released tarball. 

**Location on virtual machine:** /home/ubuntu/cdeep3m/mito_testsample

* testset -- contains 5 test images
* images -- contains 20 training images
* labels -- contains 20 label images that tell CDeep3M what features in the training images to segment.

**Output of tree command on directory**

```Bash
mito_testsample/
├── testset
│   ├── images.081.png
│   ├── images.082.png
│   ├── images.083.png
│   ├── images.084.png
│   └── images.085.png
└── training
    ├── images
    │   ├── images.010.png
    │   ├── images.011.png
    │   ├── images.012.png
    │   ├── images.013.png
    │   ├── images.014.png
    │   ├── images.015.png
    │   ├── images.016.png
    │   ├── images.017.png
    │   ├── images.018.png
    │   ├── images.019.png
    │   ├── images.020.png
    │   ├── images.021.png
    │   ├── images.022.png
    │   ├── images.023.png
    │   ├── images.024.png
    │   ├── images.025.png
    │   ├── images.026.png
    │   ├── images.027.png
    │   ├── images.028.png
    │   └── images.029.png
    └── labels
        ├── mitos_3D.010.png
        ├── mitos_3D.011.png
        ├── mitos_3D.012.png
        ├── mitos_3D.013.png
        ├── mitos_3D.014.png
        ├── mitos_3D.015.png
        ├── mitos_3D.016.png
        ├── mitos_3D.017.png
        ├── mitos_3D.018.png
        ├── mitos_3D.019.png
        ├── mitos_3D.020.png
        ├── mitos_3D.021.png
        ├── mitos_3D.022.png
        ├── mitos_3D.023.png
        ├── mitos_3D.024.png
        ├── mitos_3D.025.png
        ├── mitos_3D.026.png
        ├── mitos_3D.027.png
        ├── mitos_3D.028.png
        └── mitos_3D.029.png

4 directories, 45 files
```