[demo1]: 
[demo2]: 

You did Demorun 1 and Demorun 2, but are not entirely sure how to run this for your own data now?
Here are detailed step-by-step instructions for training your own model now:

### Steps:
* Upload training (images and labels)
* Pre process training data
* Run training

* Upload images to segment
* Pre process images
* Run Segmentation

* Ensemble Models
* Download Results

### Upload training (images and labels)

Collect your training data locally in a folder called training, with sub-directories called images and labels, containing a matching number of images (.png format, typically 8bit) and labels (.png) and have the same size in x/y.

Use the SCP command to transfer the entire training folder recursively:

`scp -i ~/.ssh/your-sshkey.pma -r ./training_directory ubuntu@ec2-**-***-**-**.us-west-2.compute.amazonaws.com:~/`

### Augment Training images

Login remotely to your cloud stack:

``


## Working while CDeep3M is processing?

If you wish to work on the cloud or check the status while you are processing data, use the screen command before starting your processing. Most important commands to 

Open new screen:
`screen`

To leave the screen running (processing) but stop watching:
`Ctrl-A Ctrl-D`

Resume your screen:
`screen -r`

Done Processing? Close down your screen:
`exit`

If you are completely new to Linux and command line tools, please see Linux cheatsheets for basic commands.