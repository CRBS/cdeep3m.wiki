This script runs CDeep3M prediction

Usage:

```Bash
usage: runprediction.sh [-h] [--models MODELS] [--augspeed AUGSPEED]
                      trainoutdir imagesdir predictoutdir

              Version: 0.20.0

              Runs Deep3M prediction using via caffe
    
positional arguments:
  trainoutdir          Directory containing Deep3m trained models
  images               Directory of images to process
  predictoutdir        Directory containing output from prediction

optional arguments:
  -h, --help           show this help message and exit
  --models             Only run prediction on models specified
                       in comma delimited list. (default 1fm,3fm,5fm)
  --augspeed           Augmentation speed. Higher the number
                       the less augmentations generated and
                       faster performance at cost of lower
                       accuracy. (valid values 1, 2, 4, 10)
                       (default 1)
```