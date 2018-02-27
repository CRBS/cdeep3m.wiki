[rstninja]: http://rst.ninjs.org/

This page describes the deployment process for Deep3m.

**NOTE: THESE INSTRUCTIONS ARE FOR DOING A RELEASE ONLY AND NOT FOR REGULAR COMMITS**

### NOTE: Releases should be done from **master** branch. 

# Testing

Before deploy verify code is working by invoking:

```Bash
make test
```

All tests should pass and output should look something like this:

```Bash
$ make test
bats tests
 ✓ test octave scripts
 ✓ run_all_predict.sh no args empty dir
 ✓ run_all_predict.sh success no args and no packages to process
 ✓ run_all_predict.sh success --1fmonly and no packages to process
 ✓ run_all_predict.sh success no args all packages done
 ✓ run_all_predict.sh success no args 1 package in each model dir
 ✓ run_all_predict.sh success --gpu 1 set
 ✓ run_all_predict.sh caffe_predict.sh fails
 ✓ run_all_train.sh no args empty dir
 ✓ run_all_train.sh success no args
 ✓ run_all_train.sh caffe_train.sh fail
 ✓ run_all_train.sh success custom iterations and gpu
 ✓ run_all_train.sh success --1fmonly
 ✓ runprediction.sh no args
 ✓ runprediction.sh verify correct input to CreatePredictJob.m
 ✓ runprediction.sh success
 ✓ runprediction.sh success --1fmonly set
 ✓ runprediction.sh run_all_predict.sh fails
 ✓ runtraining.sh no args
 ✓ runtraining.sh verify correct input to CreateTrainJob.m
 ✓ runtraining.sh success
 ✓ runtraining.sh run_all_train.sh fails
 ✓ runtraining.sh success custom --numiterations
 ✓ runtraining.sh success --1fmonly set

24 tests, 0 failures
```

# Committing code

Before doing a release, the code must be committed to master branch.


Now update the **VERSION** file with a new version.

```Bash
make updateversion
```

# Creating a release

The following operations are performed with a **release**

* Master branch is tagged with version from **VERSION** file and pushed to github
* Distributable source code is created and put under **dist/** folder
* Cloud formation template .json file is uploaded to AWS S3

**WARNING:** For this to work, you must be on a Linux box, have access to gitrepo, AWS S3 bucket s3://deep3m-releases/ in us-west-2 with write permission and with AWS cli tools installed and properly configured to us-west-2 on the system.

To create a release run the command below.

```Bash
make release
```

Under **dist/** will be files such as these:

```Bash
cdeep3m-0.13.0/		
cdeep3m_0.13.0_basic_cloudformation.json
cdeep3m-0.13.0.tar.gz
```



# Documenting release on github

1. From https://github.com/slash-segmentation/cdeep3m click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **HISTORY.rst**.
1. Attach distributable binaries created above to release via the **Attach binaries** link on the page.
1. Click publish release.

