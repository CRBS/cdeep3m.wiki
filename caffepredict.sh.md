[caffe]: http://caffe.berkeleyvision.org/

Runs [caffe][caffe] prediction on a specific model within the directory created by **runprediction.sh**

**Usage:**

```Bash
./caffepredict.sh 
usage: caffepredict.sh [-h]
                      model augimagesdir outputdir

              Version: 0.20.0

              Runs caffe on CDeep3M model specified by model argument 
              to perform training. The trained model will be stored in
              <model>/trainedmodel directory
              Output from caffe will be redirected to <model>/log/out.log
    
positional arguments:
  model                Path to .caffemodel file or directory with caffe
                       model. If later then the latest is used.
  augimagesdir         Directory path with prefix containing the 16 .h5
                       files that end with v#.h5. This data would have been
                       created PreprocessImageData.m
  outdir               Destination directory to write output. Will be
                       created if it does not exist.
optional arguments:
  -h, --help           show this help message and exit
```

**Example usage:**

```Bash
TODO
```