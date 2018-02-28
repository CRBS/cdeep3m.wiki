This page documents how to find ami-id for the Amazon Deep Learning AMI

CDeep3M uses this AMI as the starting point:

```Bash
Deep Learning AMI with Source Code (CUDA 9, Ubuntu)
```
To find it via aws cli:

```Bash
aws ec2 describe-images --owners 898082745236 --filters "Name=name,Values=Deep Learning AMI with Source Code v2.0"
```
To figure out owner id above calling this on an ami image id got the info needed:

```Bash
# command below is for ami in us-west-2 aka oregon
aws ec2 describe-images --image-id ami-bcce6ac4
```

