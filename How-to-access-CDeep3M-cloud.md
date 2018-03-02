[cloudformation]: [https://us-west-2.console.aws.amazon.com/cloudformation/]

New to working on the cloud or using command line?

# How to login to my cloud stack?

## Where to find your cloud stack address:

Return to the [cloudformation page][cloudformation]

Tick the box on the left side of your cloud, to select your cloud stack (Make sure Status changed to Create_Complete)

Click the output tab, and copy the output value in PublicDNS, typically something like: ec2-**-***-**-**.us-west-2.compute.amazonaws.com

## Now connect to CDeep3M cloud

Open a SSH client (e.g. Terminal for Mac)

ssh -i ~/.ssh/your-sshkey.pma ubuntu@ec2-**-***-**-**.us-west-2.compute.amazonaws.com


# How to copy to my cloud stack

You can copy using the SCP command. To simply transfer entire folders add the -r flag.

scp -i ~/.ssh/your-sshkey.pma -r ~/local_directory ubuntu@ec2-**-***-**-**.us-west-2.compute.amazonaws.com:~/

# 

If you are completely new to Linux and command line tools, please see Linux cheatsheets for basic commands.