[cloudformation]: https://aws.amazon.com/cloudformation/
[json]: https://www.json.org/
[ami]:https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
[region]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html
[ec2]: https://aws.amazon.com/ec2/
[cloudformationdesigner]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html

## Overview

An empty **Resources** section with fields needed to spin up an [EC2][ec2] instance would look something like this:

```Bash
 "Resources": {
        "<SOME NAME>": {
            "Type": "AWS::EC2::Instance",
            "Properties": {
                "InstanceType": {
                },
                "SecurityGroups": [
                ],
                "KeyName": {
                },
                "ImageId": {
                },
                "BlockDeviceMappings" : [
                ],
                "Tags" : [ 
                ],
                "UserData"    : {  
                }
            }
       }
  }
```

In above example **\<SOME NAME\>** would be given a name such as **GPUInstance** 

### `"Type": "AWS::EC2::Instance"`

Defines type of resource as **AWS::EC2::Instance** or an [EC2][ec2] instance. 

### `"Properties": { }`
 
Parent section under which other attributes for the [EC2][ec2] instance can be defined.

***

#### `"InstanceType": { }`

Defines type of instance. In case of CDeep3M the user gets to choose via the **GPUInstanceType** parameter and their selection is set with the following code:

```Bash
"InstanceType": {
                    "Ref": "GPUInstanceType"
                }
```