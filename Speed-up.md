# Want your results faster?
Options to speed up segmentation:

****- Use a multi-GPU instance:****

To reduce wall-time speed up the processing using a multi-GPU instance. Segmentation will work parallelized and number of GPUs translates into a proportionally decrease of processing time. However read/write speed of the 

****- Set the speed parameter:****

This speeds up processing, but potentially with a negative effect on accuracy (speed of 1 equals highest accuracy).
Speed of 2 and 4 (twice and ~four times as fast result in a slightly less accurate result) 
A value of 10 is expected to result in a somewhat reduced accuracy, but the speed-up is >10 times faster.
Speed: supported values 1,2,4 or 10

****- Using the 1fm flag (2D only):****

using the 1fm flag together with the speed-up value of 10 will result in fastest processing (however may be significantly less precise)

Estimated time gain is up to 3* 16 = 48 times (compared to the original publication).
If using 8 GPUs it may be possible to reduce the wait to have results nearly in real-time with the time being decreased by up to ~350 times. However, this is mainly recommended to check if the model is adequate for your purpose.