This page documents the steps to create an Amazon AMI image with CDeep3M and the special version of caffe installed and working. 

WARNING THIS PAGE MAY CONTAIN ERRORS, FOLLOW INSTRUCTIONS AT YOUR OWN RISK!!!


Raw notes to be cleaned up and formatted properly:

```Bash
git clone https://github.com/coleslaw481/caffe_nd_sense_segmentation.git
cd caffe_nd_sense_segmentation
cp Makefile.config.example Makefile.config
sed -i "s/ \/usr\/local\/include/\/usr\/local\/include \/usr\/include\/hdf5\/serial\//g" Makefile.config
sed -i "s/^# OPENCV_VERSION := 3/OPENCV_VERSION := 3/g" Makefile.config
sed -i "s/hdf5/hdf5_serial/g" Makefile
make -j 2 all
make test
make runtest
```
Update 11/3 run:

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

The above worked like a charm. To get the private cdeep3m repo I decided to add a deploy key to the repo. Here is the private key that lets you clone the repo:

```Bash
-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAtkyq4FXPKNPuL/UB1/5H05MVyAXeE5GG6QlvAwjb1NVF30n7
tVjRRzFZ4tNLiNV1sG0YkB0A5Y44xUNCQblyUc6JD1j+br7W217uf1/Gz4LcInZB
9mUNzmBKt24k4JgD3hM2E6OqnOhWTYmprnO4M3Jwi5FVAknOnB2z9+sOqfEp3MyT
O0jqJvxDtJFjw/ILVUzVSB35eiCBCMFa8GkgiAret5ikmLVQs/2wuqKkteliAPr0
B0q1HhiNEvmMBlFQqGFirZTsB1rtJVtil7jW1J305XBdKyOm+Wc4aXqLi1Uc7kDo
DDtwDodUbNs1CFjkXsPGV+5T4Ke+NwQYcoLYuQIDAQABAoIBACA5o0cuxAUCmatO
kzncUFQdPw9xwhURd5jAOyh9K2cPIF/dUyp2feAo4CvRkBurKDe8wUfQaLUrk+uC
/TZjEstVSDM3Vxq6j36N5HkNtDZAeqt43iYxLOSbbvnH9ariFGTwXnHQT7uW8pKY
UC9vc1Nc2npBgZZ695PvSD3+BkSR+VAIM2PuM1Mwkv9AsugXYFH+R+kb9zYB7bMN
J5gcL3EhZ+vP+bShq0SCbee4oQYz4e4Twer6Xd3i2VwEKGbu4+PD+4C/bWHohNly
3UsRHcaWgQ3B5X/3339dxAGnfO/aLb/cRr++zOccrWynduhH8tRD3lWjCE3VJhzN
7fREZYECgYEA7SVvUDHoPuWl29EBsuAnUMVhrFVHeZbO4a7LP4CDTH63FovmPaxu
MfIdW5UkfylgzbegH+wf6sRdjKRhG1Yi218SaFo+WYZBsotUuRcv2lBaBlBF8uyg
RCxQOkTULUY76yWxP++F+r+Xa4d4MzmayrSCNb+rd1pDonYZktOWO7ECgYEAxMr0
FyA8Sm/xhsNT5Doe6UpR9bfGHkL524YBRjZLWrEeBHhVXCXmYRy/gjM0GntX+9vN
Vo3COnIcP15onKNha0L9zsFRtTv1IHurmpZ4CoLM/SOhLwDw9RThAA5uUNlkd61W
H5Iqzc+ZKkDULaH0PJ5f00B7TMLn/Ny8aOPAF4kCgYEAiDu2K7rP8boZwyLZt/nf
fB44EzlWezowlSPGLS/Vvc8ZvQEXfpydHWI6jU8rjUWnD+cKPOx4FXVDTLVt97dP
BPkj6QDWyrU+7qPuQvpYCjGY1gGtfXWESEWwvRinT28GovqfTdx6+mawRRyo57yS
+Rojp1750PHw4ta3sEqPBrECgYEAhG5r2tA3ooQ4zk7OOs0eFjKMe0YjziOWTzOb
0eshxLNilvF/yBY9NecJvY3Fp3iP2g6t3WxiY8B83+whjB+qpGsdsDCKUuM5b5Wq
Asr1l2U0m7mJc783aEaXr9kGReQ15w+/4FkV8xCca0HbR6YwXUbbB6fiEeMsCQ9m
v1Nc5rkCgYAz+dwfDKso1+8Vd6v8ZgNp5RRaRYnMQyMZtoNkf804rdQuZdBDRfRs
hNDnUAjpEQdqaAvjXq0yPI/CKRSm9hLtImplj1PgC5xtX+WY3lSufTpPJvnmclw9
kskgvWfqxWq436ehaO/2UIYfqr5J6+Z+SrA0s6TICr4zm9c80kt5Lg==
-----END RSA PRIVATE KEY-----
```

Basically put that key on the remote EC2 instance here /home/ubuntu/.ssh/cdeep3m_deploy and run this command to clone the cdeep3m repo:

**NOTE:** Be sure to run chmod 0600 /home/ubuntu/.ssh/cdeep3m_deploy

```Bash
chmod 0600 /home/ubuntu/.ssh/cdeep3m_deploy
GIT_SSH_COMMAND='ssh -i /home/ubuntu/.ssh/cdeep3m_deploy' git clone git@github.com:slash-segmentation/cdeep3m.git
```

Set the path to cdeep3m in .bashrc

```Bash
echo "export PATH=$PATH:/home/ubuntu/cdeep3m" >> ~/.bashrc
echo "export PS1="$ " >> ~/.bashrc
```

### Octave

```Bash
sudo apt-get update
sudo apt-get install -f
# sometimes gotta call this: sudo dpkg --configure -a
sudo apt-get upgrade
```

```Bash
sudo apt-get install octave octave-image octave-pkg-dev
wget https://github.com/stegro/hdf5oct/archive/0.4.0.tar.gz
tar -zxf 0.4.0.tar.gz
cd hdf5oct-0.4.0
make 
sudo make install
cd ..
```

