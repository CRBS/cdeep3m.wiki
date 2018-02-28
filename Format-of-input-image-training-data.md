This page describes expected format of training image data that can be fed into [PreprocessTrainingData.m](PreprocessTrainingData.m)


[PreprocessTrainingData.m](PreprocessTrainingData.m) expects a directory of 8-bit grayscale png files containing the images and another directory of 8-bit grayscale png files containing the labels as image files. The label image files should have intensity of 1 to denote a feature that should be segmented and a value of 0 for areas that should not be segmented. 

![Input Training images file and directory layout](images/overviewofcdeep3mtrain.png)

