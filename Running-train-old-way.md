These instructions assume you are using the AMI image setup with deep3m installed in /home/ubuntu/deep3m and are on an instance with a GPU with 12 gigabytes of ram (p2.xlarge works)

To run train the old way, one must run the **train.sh** script for each model located in the following directories:

```Bash
/home/ubuntu/deep3m/model/inception_residual_train_prediction_1fm
/home/ubuntu/deep3m/model/inception_residual_train_prediction_3fm
/home/ubuntu/deep3m/model/inception_residual_train_prediction_5fm
```

## Running 1fm train

#### Uploading the data

The **1fm** **train.sh** script assume the training data is located here:

```Bash
/home/ubuntu/deep3m/data
```
with the following files:

```Bash
snemi3d_train_v10.h5  snemi3d_train_v16.h5  snemi3d_train_v6.h5
snemi3d_train_v11.h5  snemi3d_train_v1.h5   snemi3d_train_v7.h5
snemi3d_train_v12.h5  snemi3d_train_v2.h5   snemi3d_train_v8.h5
snemi3d_train_v13.h5  snemi3d_train_v3.h5   snemi3d_train_v9.h5
snemi3d_train_v14.h5  snemi3d_train_v4.h5
snemi3d_train_v15.h5  snemi3d_train_v5.h5
```
If the data resides elsewhere the **train_file.txt** must be adjusted accordingly.

#### Running train.sh

Assuming **data/** directory exists and has correct data to run train one should do the following:

The commands below start a **screen** session (optional, but highly recommended) and change to the 1fm directory:

```Bash
screen 
cd /home/ubuntu/deep3m/model/inception_residual_train_prediction_1fm
```
Now run **train.sh** command

```Bash
./train.sh
```
That is it output should look like the following:

```Bash
I1129 21:42:53.778611 17879 solver.cpp:409]     Test net output #2: class_Acc = 1
I1129 21:42:53.778671 17879 solver.cpp:409]     Test net output #3: loss_deconv_all = 87.3366 (* 1 = 87.3366 loss)
I1129 21:43:09.461002 17879 solver.cpp:237] Iteration 0, loss = 0.813393
I1129 21:43:09.461386 17879 solver.cpp:253]     Train net output #0: loss_deconv_all = 0.93527 (* 1 = 0.93527 loss)
I1129 21:43:09.461426 17879 sgd_solver.cpp:106] Iteration 0, lr = 0.01
I1129 21:43:58.714398 17879 solver.cpp:237] Iteration 3, loss = 1.26947
I1129 21:43:58.714638 17879 solver.cpp:253]     Train net output #0: loss_deconv_all = 1.43017 (* 1 = 1.43017 loss)
```
The trained model will be saved to the **trained_weights** directory.

Training will run until value set in **solver.prototxt** but can be stopped by typing Ctrl-c in the terminal.

To resume a run for any reason you'll neeed to edit the **train.sh** script and append the **--snapshot** flag with path latest .solverstate file (the number before .solverstate is the iteration number)

## Running 3fm and 5fm train

#### Uploading the data

The **3fm and 5fm ** **train.sh** scripts assume the training data is located here:

```Bash
/home/ubuntu/deep3m/data
```
with the following files:

```Bash
snemi3d_train_full_stacks_v10.h5  snemi3d_train_full_stacks_v2.h5
snemi3d_train_full_stacks_v11.h5  snemi3d_train_full_stacks_v3.h5
snemi3d_train_full_stacks_v12.h5  snemi3d_train_full_stacks_v4.h5
snemi3d_train_full_stacks_v13.h5  snemi3d_train_full_stacks_v5.h5
snemi3d_train_full_stacks_v14.h5  snemi3d_train_full_stacks_v6.h5
snemi3d_train_full_stacks_v15.h5  snemi3d_train_full_stacks_v7.h5
snemi3d_train_full_stacks_v16.h5  snemi3d_train_full_stacks_v8.h5
snemi3d_train_full_stacks_v1.h5   snemi3d_train_full_stacks_v9.h5
```
**NOTE: These are different files then for 1fm**

If the data resides elsewhere the **train_file.txt** must be adjusted accordingly.

Running **train.sh** is the same as for 1fm above.

