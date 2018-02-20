This script runs Deep3m prediction

Usage:

```Bash
runprediction.sh 
usage: runprediction.sh [-h] [--1fmonly]
                      trainoutdir augimagesdir predictoutdir

              Version: 0.11.0rc4

              Runs Deep3M prediction using via caffe
    
positional arguments:
  trainoutdir          Directory containing Deep3m trained models
  augimages            Augmented image data from PreprocessImageData.m
  predictoutdir        Directory containing output from prediction

optional arguments:
  -h, --help           show this help message and exit
  --1fmonly            Only run prediction on 1fm model
```