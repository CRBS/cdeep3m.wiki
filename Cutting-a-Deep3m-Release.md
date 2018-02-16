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

Before doing a release, the code must be assigned a new version, committed to github, and tagged in the github repo.  

First run **git tag** to find the latest version.  Pick the next highest version number.  The tags in github start with **v** because versions cannot start with numeric value.  

**git tag example:**

```Bash
$ git tag
v0.2.0
v0.3.0
v0.4.0
```

Now update the **VERSION** with a new version.  Omit the **v** when setting the version. 
Commit the above changes and push to **master**:

```Bash
git commit -m 'message...' VERSION
git push origin master
```

# Tagging code

Now tag source with version:

```Bash
git tag -a v0.4.0 -m 'Information describing release'
```

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v0.4.0
```

# Create distributable binaries

From Deep3m source tree generate the CloudFormation json file and .tar.gz file

```Bash
make dist
```
Under **dist/** will be files such as these:

```Bash
deep3m-0.2.0/		
deep3m_0.2.0_basic_cloudformation.json
deep3m-0.2.0.tar.gz
```
# Releasing to AWS S3

```Bash
make release
```
TODO: Finish

# Documenting release on github

1. From https://github.com/slash-segmentation/deep3m click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **HISTORY.rst**.
1. Attach distributable binaries created above to release via the **Attach binaries** link on the page.
1. Click publish release.

