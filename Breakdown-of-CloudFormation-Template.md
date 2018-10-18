[cloudformation]: https://aws.amazon.com/cloudformation/
[json]: https://www.json.org/

This page describes the structure of CDeep3M's AWS [CloudFormation][cloudformation] template. This template provides a way to spin up AWS infrastructure via a web interface provided by AWS.

CDeep3M [CloudFormation][cloudformation] template is a file located here in the source tree: `aws/basic_cloudformation.json` and is in [json][json] format. 

[Click here for more information on CloudFormation templates][cloudformation]

## Overview

An empty [CloudFormation][cloudformation] template would look something like this:

```Bash
{
 "AWSTemplateFormatVersion": "2010-09-09",
    "Description": "<Put human readable description here>",
    "Parameters": { 
    },
    "Mappings": {
    },
    "Resources": {
    },
    "Outputs": {
    },
    "Metadata": {
    }
}
```

The rest of this document will break down version 1.6.2 of CDeep3M [CloudFormation][cloudformation] template file based on those main sections in the example above.



### Description and parameters section

At the top of the [json][json] file is the description area which is text displayed to the user when the 

**NOTE:** The file contains `@@VERSION@@` tags which are updated by the **dist** target in the [CDeep3M makefile](How-CDeep3M-release-system-works)

