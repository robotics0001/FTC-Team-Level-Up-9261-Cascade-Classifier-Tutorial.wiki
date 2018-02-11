Now the part you've all been waiting for... TRAINING A CASCADE CLASSIFIER!!!!

### A note on parameters
I do not know what all of these parameters do. Here is a list of the parameters that I do not know what to do with and will not be covering:-weightTrimRate <weight_trim_rate = 0.95>, -maxDepth <max_depth_of_weak_tree = 1>, and -maxWeakCount <max_weak_tree_count = 100>.

If anyone reading this knows what these do, send me an e-mail and I will add them to the tutorial.
# The opencv_traincascade function: Parameters
#### -data <cascade_dir_name>
This is the folder where opencv_traincascade will store your cascade's stages, parameters, and final result.
#### -vec <vec_file_name>
This is the path to your .vec file that you are using to train the cascade
#### -bg <background_file_name>
This is the path to your bg.txt file. It is used to find all of your negative images.
#### -numPos <number_of_positive_samples>
This is the number of positive images used from your .vec file **PER STAGE**. It **SHOULD NOT** be set to the total amount of positive images in your .vec file. Initially, it should be set at around 80-90% of the total number of images in the .vec file.
#### -numNeg <number_of_negative_samples>
This is the number of negative images used from your bg.txt file **PER STAGE**. It **SHOULD NOT** be set to the total amount of negative images listed in your bg.txt file. It should initially be set to 2x whatever the number of positives was.
#### -numStages <number_of_stages>
This is the number of stages in the cascade. To understand what this does, read the introduction part about cascade classifiers and how they work.
#### -precalcValBufSize <precalculated_vals_buffer_size_in_Mb = 1024> and -precalcIdxBufSize <precalculated_idxs_buffer_size_in_Mb = 1024>
This is the amount of memory allocated to the opencv_traincascade tool. It is usually best to leave these at their default values and not include them in the overall command.
#### -baseFormatSave
This will save the cascade classifier in OpenCV's old cascade classifier format, which is still used on devices running outdated OpenCV code
#### -numThreads <max_number_of_threads>
This is the maximum number of cores that you let opencv_traincascade use to work on training the cascade. By default it is set to a maximum of all the cores on your computer. I think its best to just leave this setting as it is and not include it in the final command, but if you really wanted to you could change it.
#### -acceptanceRatioBreakValue <value> = -1>
When a cascade classifier is trained against the same dataset too many times, it becomes too specific to that dataset. This is called overtraining. This parameter is used to prevent over-training cascade classifiers. The acceptance ratio is a measurement of how accurate the cascade classifier is with the current dataset (citation needed). When it gets to below the acceptanceRatioBreakValue, opencv_traincascade will stop training and create the cascade classifier. If it isn't set, it will only stop training once it has finished going through all of the stages you set. I have found that a good value for this parameter is 0.00005.
#### -stageType <BOOST(default)>]
This just tells the program that you are using a secondary "boosting" algorithm to try to increase the accuracy of the cascade classifier. You can't change this to anything else, so it is a little useless. It is already set to the default value, so you don't have to include it in your final command
#### -featureType <{HAAR(default), LBP, HOG}>
This is one of the only deviations between the training of Haar, HOG, and LBP cascade classifiers. You should set the featuretype parameter to whichever type of cascade classifier you want to use. See the introduction to learn about the types of cascade classifiers.
#### -w <sampleWidth = 24>
This is the width value you used while creating your .vec file.
#### -h <sampleHeight = 24>]
This is the width value you used while creating your .vec file.
#### -bt <{DAB, RAB, LB, GAB(default)}>
This is the boosting algorithm that will be applied to the cascade classifier. The options for this are the Discrete Adaboost (DAB) algorithm, the Real Adaboost (RAB) algorithm, the Gentle Adaboost (GAB) algorithm, and the Logitboost (LB) algorithm.
##### Discrete Adaboost
The Discrete Adaboost algorithm is the simplest boosting algorithm of the four. While using the cascade classifier
  [-minHitRate <min_hit_rate> = 0.995>]
  [-maxFalseAlarmRate <max_false_alarm_rate = 0.5>]
  [-weightTrimRate <weight_trim_rate = 0.95>]
  [-maxDepth <max_depth_of_weak_tree = 1>]
  [-maxWeakCount <max_weak_tree_count = 100>]
## 