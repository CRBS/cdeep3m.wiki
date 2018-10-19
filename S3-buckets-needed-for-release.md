[make]: https://www.gnu.org/software/make/
[s3]: https://aws.amazon.com/s3/
[cloudformation]: https://aws.amazon.com/cloudformation/


The [make][make] target **release** uploads the CDeep3M source code as a gzipped tarball and the [CloudFormation][cloudformation] template to the following [S3][s3] bucket.

```Bash
s3://cdeep3m-releases/<VERSION>/
```

In addition, trained models are stored in this bucket:

```Bash
s3://cdeep3m-trainedmodels
```

**NOTE:** If this needs to change then the paths set in `Makefile` **release** target and `aws/basic_cloudformation.json` need to be updated. Also previous releases still depend on the old paths and either the bucket would need to remain or previous release [CloudFormation][cloudformation] templates would need to be updated.