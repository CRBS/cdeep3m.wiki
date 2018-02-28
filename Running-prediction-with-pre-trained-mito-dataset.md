## Training with pretrained mitochrondria model

These steps skip the training and go straight to prediction by using a 2,000 pretrained mitochrondria model. 

### Step 1) Connect via ssh to instance created from link above

```Bash
ssh ubuntu@PublicDNS_VALUEFROM_WEBPAGE_ABOVE
```

### Quick and Dirty run

Here are the commands to run once logged into the instance. Below in Steps 2+ are more detailed instructions on what is happening.

```Bash
cd ~
PreprocessImageData.m ~/cdeep3m/mito_testsample/testset/ ~/mito_testaugimages
runprediction.sh ~/sbem/mitochrondria/xy5.9nm40nmz/2000iterations_train_out ~/mito_testaugimages/ ~/predictout
EnsemblePredictions.m ~/predictout/1fm ~/predictout/3fm ~/predictout/5fm ~/predictout/ensembled
# results are in ~/predictout/ensembled
ls ~/predictout/ensembled
```

