## How to retrain a pretrained network on Cloud

The following instructions use the **[mito_testsample](Datasets-and-trained-models-preloaded-on-CDeep3M-via-Amazon-AWS-Cloud)** dataset stored with this repository and a 30,000 iteration mitochondria trained model pre-loaded and stored in **/home/ubuntu/sbem/mitochrondria/xy5.9nm40nmz/30000iterations_train_out** on Cdeep3M cloud instance as an example on how to retrain a trained network. 

### Step 1) Connect via ssh to instance created by these [instructions](Launching-CDeep3m-via-AWS-CloudFormation)

```Bash
ssh ubuntu@PublicDNS_VALUEFROM_WEBPAGE_ABOVE
```

### Quick and Dirty run

Here are the commands to run once logged into the instance. Below in Steps 2+ are more detailed instructions on what is happening.

```Bash
cd ~
PreprocessTrainingData.m ~/cdeep3m/mito_testsample/training/images/ ~/cdeep3m/mito_testsample/training/labels/ ~/mito_testaugtrain
cd ~/sbem/mitochrondria/xy5.9nm40nmz/30000iterations_train_out
./run_all_train.sh --numiterations 32000 --retrain ~/mito_testaugtrain
```


### Step 2) Run PreprocessTrainingData.m

[More information about PreprocessTrainingData.m can be found here](PreprocessTrainingData.m)

```Bash
cd ~
PreprocessTrainingData.m ~/cdeep3m/mito_testsample/training/images/ ~/cdeep3m/mito_testsample/training/labels/ ~/mito_testaugtrain
```

Output:

```Bash
octave: X11 DISPLAY environment variable not set
octave: disabling GUI features
Starting Training data Preprocessing
Training Image Path:
/home/ubuntu/cdeep3m/mito_testsample/training/images/
Training Label Path:
/home/ubuntu/cdeep3m/mito_testsample/training/labels/
Output Path:
/home/ubuntu/mito_testaugtrain
Loading:
/home/ubuntu/cdeep3m/mito_testsample/training/images/
Image importer loading ...
/home/ubuntu/cdeep3m/mito_testsample/training/images/
Reading file: /home/ubuntu/cdeep3m/mito_testsample/training/images/images.010.png
.
.
/home/ubuntu/cdeep3m/mito_testsample/training/labels/
Image importer loading ...
/home/ubuntu/cdeep3m/mito_testsample/training/labels/
Reading file: /home/ubuntu/cdeep3m/mito_testsample/training/labels/mitos_3D.010.png
.
.
Create variation 8 and 16
Saving: /home/ubuntu/mito_testaugtrain/training_full_stacks_v8.h5
Elapsed time is 15.1134 seconds.
-> Training data augmentation completed
Training data stored in /home/ubuntu/mito_testaugtrain
For training your model please run CreateTrainJob.m /home/ubuntu/mito_testaugtrain <desired output directory>
```

### Step 3) Run [run_all_train.sh](run_all_train.sh)

In this step since we already have a trained model in **30000_iterations_train_out** directory we are going to directly invoke [run_all_train.sh](run_all_train.sh) with **--retrain** flag passing the path to the new augmented training data to use. We also set **--numiterations**, in this case, to a value 2,000 iterations higher then what the model had been trained to. 

```Bash
cd ~/sbem/mitochrondria/xy5.9nm40nmz/30000iterations_train_out
./run_all_train.sh --numiterations 32000 --retrain ~/mito_testaugtrain
```

Output:

```Bash
octave: X11 DISPLAY environment variable not set
octave: disabling GUI features
Verifying input training data is valid ... success
Copying over model files and creating run scripts ... success

A new directory has been created: /home/ubuntu/sbem/mitochrondria/xy5.9nm40nmz/30000iterations_train_out
In this directory are 3 directories 1fm,3fm,5fm which
correspond to 3 caffe models that need to be trainedas well as two scripts:

caffe_train.sh -- Runs caffe for a single model
run_all_train.sh -- Runs caffe_train.sh serially for all 3 models

Detected 4 GPU(s). Will run in parallel.

Training has completed. Have a nice day!
Training has completed. Results are stored in /home/ubuntu/train_out
Have a nice day!
```

