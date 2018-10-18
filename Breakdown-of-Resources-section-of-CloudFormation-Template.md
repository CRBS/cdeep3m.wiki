[cloudformation]: https://aws.amazon.com/cloudformation/
[json]: https://www.json.org/
[ami]:https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
[region]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html
[ec2]: https://aws.amazon.com/ec2/
[cloudformationdesigner]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html

## Overview

An empty **Resources** to spin up an [EC2][ec2] instance would look something like this

```Bash
 "Resources": {
        "GPUInstance": {
            "Type": "AWS::EC2::Instance",
            "Properties": {
                "InstanceType": {
                    "Ref": "GPUInstanceType"
                },
                "SecurityGroups": [
                    {
                        "Ref": "InstanceSecurityGroup"
                    }
                ],
                "KeyName": {
                    "Ref": "KeyName"
                },
                "ImageId": {
                    "Fn::FindInMap": [ "RegionMap",
                        { "Ref": "AWS::Region" }, "AMI" ]
                    
                },
                "BlockDeviceMappings" : [
                    {
                      "DeviceName" : "/dev/sda1",
                      "Ebs" : { 
                                 "VolumeSize" : { "Ref": "GPUDiskSize" },
                                 "VolumeType" : "gp2"
                              }
                    }
                ],
                "Tags" : [ 
                    {
                      "Key" : "Name", "Value" : { "Ref": "AWS::StackName" } 
                    }
                ],
                "UserData"    : { "Fn::Base64" : { "Fn::Join" : [ "", [
                     "#!/bin/bash\n\n",
                     "echo 'Installing octave' `date` ' ::::'`date +%s`\n",
                     "apt-get update\n",
                     "ecode=100\n",
                     "while [ $ecode -ne 0 ]\n",
                     "do\n",
                     "  apt-get -y install octave octave-image octave-pkg-dev git python-pip unzip parallel python-opencv python-mpi4py libtiff-dev libjpeg62\n",
                     "  ecode=$?\n",
                     "  echo 'Sleeping 1 second'\n",
                     "  sleep 1\n",
                     "done\n\n",
                     "echo 'Installing pip packages' `date` ' ::::'`date +%s`\n",
                     "pip install joblib\n",
                     "pip install requests\n",
                     "pushd /tmp\n",
                     "wget --timeout=5 http://hits.dwyl.io/CRBS/cdeep3m-wf.svg\n",
                     "popd\n",
                     "pip install -U https://s3.amazonaws.com/cloudformation-examples/aws-cfn-bootstrap-latest.tar.gz\n",
                     "sudo -u ubuntu echo 'export PATH=$PATH:/home/ubuntu/cdeep3m:/home/ubuntu/caffe_nd_sense_segmentation/build/tools' >> /home/ubuntu/.bashrc\n",
                     "sudo -u ubuntu echo 'export CAFFE_PATH=/home/ubuntu/caffe_nd_sense_segmentation' >> /home/ubuntu/.bashrc\n",
                     "cd /home/ubuntu\n",
                     "echo 'Installing caffe' `date` ' ::::'`date +%s`\n",
                     "sudo -u ubuntu git clone https://github.com/coleslaw481/caffe_nd_sense_segmentation.git\n",
                     "cd /home/ubuntu/caffe_nd_sense_segmentation\n",
                     "sudo -u ubuntu cp Makefile.config.example Makefile.config\n",
                     "sudo -u ubuntu sed -i 's/ \\/usr\\/local\\/include/\\/usr\\/local\\/include \\/usr\\/include\\/hdf5\\/serial\\//g' Makefile.config\n",
                     "sudo -u ubuntu sed -i 's/^# OPENCV_VERSION := 3/OPENCV_VERSION := 3/g' Makefile.config\n",
                     "sudo -u ubuntu sed -i 's/hdf5/hdf5_serial/g' Makefile\n",
                     "sudo -u ubuntu make -j `parallel --no-notice --number-of-cores` all\n",
                     "cd ..\n",
                     "echo 'Installing hdf5oct' `date` ' ::::'`date +%s`\n",
                     "sudo -u ubuntu wget https://github.com/stegro/hdf5oct/archive/b047e6e611e874b02740e7465f5d139e74f9765f.zip\n",
                     "sudo -u ubuntu unzip b047e6e611e874b02740e7465f5d139e74f9765f.zip\n",
                     "/bin/rm b047e6e611e874b02740e7465f5d139e74f9765f.zip\n",
                     "cd hdf5oct-*\n",
                     "sudo -u ubuntu make\n",
                     "make install\n",
                     "cd /home/ubuntu\n",
                     "/bin/rm -rf /home/ubuntu/hdf5oct*\n",
                     "echo 'Installing cdeep3m' `date` ' ::::'`date +%s`\n",
                     "export CDEEP3M_VERSION='@@VERSION@@'\n",
                     "sudo -u ubuntu wget https://s3-us-west-2.amazonaws.com/cdeep3m-releases/${CDEEP3M_VERSION}/cdeep3m-${CDEEP3M_VERSION}.tar.gz\n",
                     "sudo -u ubuntu tar -xf cdeep3m-${CDEEP3M_VERSION}.tar.gz\n",
                     "sudo -u ubuntu ln -s /home/ubuntu/cdeep3m-${CDEEP3M_VERSION} /home/ubuntu/cdeep3m\n",
                     "mv /home/ubuntu/cdeep3m/motd /etc/.\n",
                     "cd /home/ubuntu\n",
                     "echo 'Installing bats' `date` ' ::::'`date +%s`\n",
                     "sudo -u ubuntu wget https://github.com/bats-core/bats-core/archive/v0.4.0.tar.gz\n",
                     "sudo -u ubuntu tar -zxf v0.4.0.tar.gz\n",
                     "sudo -u ubuntu /bin/rm v0.4.0.tar.gz\n",
                     "cd bats-core-0.4.0\n",
                     "./install.sh /usr/local\n",
                     "cd /home/ubuntu\n",
                     "/bin/rm -rf /home/ubuntu/bats-core-0.4.0\n",
                     "echo 'Downloading trained models and imod' `date` ' ::::'`date +%s`\n",
                     "export mito_data='https://s3-us-west-2.amazonaws.com/cdeep3m-trainedmodels/sbem/mitochrondria/xy5.9nm40nmz/sbem_mitochrondria_xy5.9nm40nmz.tar.gz'\n",
                     "export mito_model='https://s3-us-west-2.amazonaws.com/cdeep3m-trainedmodels/sbem/mitochrondria/xy5.9nm40nmz/sbem_mitochrondria_xy5.9nm40nmz_30000iter_trainedmodel.tar.gz'\n",
                     "imodfile='imod_4.9.9_RHEL6-64_CUDA6.0.sh'\n",
                     "export imodurl=\"http://bio3d.colorado.edu/imod/AMD64-RHEL5/$imodfile\"\n",
                     "sudo -u ubuntu echo -e \"$mito_model\\n$mito_data\\n$imodurl\" | parallel --no-notice -N 1 -j 3 wget {1}\n",
                     "sudo -u ubuntu tar -zxf sbem_mitochrondria_xy5.9nm40nmz.tar.gz\n",
                     "/bin/rm sbem_mitochrondria_xy5.9nm40nmz.tar.gz\n",
                     "sudo -u ubuntu tar -zxf sbem_mitochrondria_xy5.9nm40nmz_30000iter_trainedmodel.tar.gz\n",
                     "/bin/rm sbem_mitochrondria_xy5.9nm40nmz_30000iter_trainedmodel.tar.gz\n",
                     "echo 'Installing IMOD' `date` ' ::::'`date +%s`\n",
                     "echo 'Imod installation downloading $imodfile'\n",
                     "chmod a+x $imodfile\n",
                     "./$imodfile -yes\n",
                     "rm -f $imodfile\n",
                     "echo 'Signaling completion' `date` ' ::::'`date +%s`\n",
                     "/usr/local/bin/cfn-signal --exit-code 0 -i gpu1 '", { "Ref" : "WaitHandle" }, "'\n",
                     "if [ $? != 0 ] ; then\n",
                     "  sleep 10;/usr/local/bin/cfn-signal --exit-code 0 -i gpu1 '", { "Ref" : "WaitHandle" }, "'\n",
                     "fi\n",
                     "export DATASETURL=",
                     { "Ref" : "DatasetURL" },
                     "\n",
                     "if [ -n \"$DATASETURL\" ] ; then\n",
                     "  cd /home/ubuntu\n",
                     "  echo -e '#!/bin/bash\nmkdir -p /home/ubuntu/.datasetdownload\n' > /home/ubuntu/datasetdownload.sh\n",
                     "  echo -e 'dataset='",
                     { "Ref" : "DatasetURL" },
                     " >> /home/ubuntu/datasetdownload.sh\n",
                     "  echo -e '\npushd /home/ubuntu/.datasetdownload\nwget --timeout=30 \"$dataset\"\n' >> /home/ubuntu/datasetdownload.sh\n",
                     "  echo -e 'if [ $? == 0 ] ; then\n  mv * /home/ubuntu/.\n' >> /home/ubuntu/datasetdownload.sh\n",
                     "  echo -e '  sudo wall \"Download of $dataset complete\"\nelse\n' >> /home/ubuntu/datasetdownload.sh\n",
                     "  echo -e ' sudo wall \"Download of $dataset failed\"\nfi\n' >> /home/ubuntu/datasetdownload.sh\n",
                     "  chmod a+x /home/ubuntu/datasetdownload.sh\n",
                     "  chown ubuntu.ubuntu /home/ubuntu/datasetdownload.sh\n",
                     "  sudo -u ubuntu screen -S downloader -d -m nice -n 19 /home/ubuntu/datasetdownload.sh\n",
                     "  export DATASETFILE=`echo \"$DATASETURL\" | sed 's/.*\\///'`\n",
                     "  echo 'NOTE: Downloading '$DATASETFILE' file in background to ~/.datasetdownload, file will appear in /home/ubuntu when done' >> /etc/motd\n",
                     "  echo '      Advanced users can see progress via this screen resume command: screen -r downloader' >> /etc/motd\n",
                     "  echo '      (To exit the screen type Ctrl-a d) If no screen is available, download has completed or failed' >> /etc/motd\n",
                     "fi\n",
                     "echo 'Done with update' `date` ' ::::'`date +%s`\n"
                       ]]}}
            }
```