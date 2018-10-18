[cloudformation]: https://aws.amazon.com/cloudformation/
[json]: https://www.json.org/
[ami]:https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
[region]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html
[ec2]: https://aws.amazon.com/ec2/
[cloudformationdesigner]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html
[securitygroup]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-ec2-security-group.html
[waitcondition]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-waitcondition.html
[waithandle]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-waitconditionhandle.html

## Overview
The **Resources** section has lots of subsections but each resource has the following format:

```Bash
 "Resources": {
        "<NAME>": {
            "Type": { },
            "Properties": { }
        }
```

Here is a resource to spin up [EC2][ec2] instance along with some needed fields under the **Properties** subsection:

```Bash
        "<INSTANCE NAME>": {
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

In above example **\<INSTANCE NAME\>** would be given a name (such as **GPUInstance** for CDeep3M)

In addition, a [security group][securitygroup] resource is also defined as is a [wait condition][waitcondition] and [wait handle][waithandle] so the [CloudFormation][cloudformation] template knows when the [EC2][ec2] instance is ready. An example of this is here:

```Bash
"InstanceSecurityGroup": {
            "Type": "AWS::EC2::SecurityGroup",
            "Properties": { }
        },
        "WaitHandle" : {
            "Type" : "AWS::CloudFormation::WaitConditionHandle",
            "Properties" : { }
        },
        "WaitCondition" : {
            "Type" : "AWS::CloudFormation::WaitCondition",
            "DependsOn" : "<INSTANCE NAME>",
            "Properties" : { }
        }
}
```

The rest of this page describes these resources in more detail.

***

### `"Type": { }`

Under the **\<NAME\>** section and defines type of resource. For CDeep3M the big resource is **AWS::EC2::Instance** which is an [EC2][ec2] instance. 

### `"Properties": { }`
 
This section also under the  **\<NAME\>** section which other attributes for that resource can be defined.

#### `"Properties": { "Type": "AWS::EC2::Instance", "InstanceType": { } }`

For [EC2][ec2] resource types this defines type of instance. In case of CDeep3M the user gets to choose via the **GPUInstanceType** parameter and their selection is set with the following code:

```Bash
"InstanceType": {
                    "Ref": "GPUInstanceType"
                }
```