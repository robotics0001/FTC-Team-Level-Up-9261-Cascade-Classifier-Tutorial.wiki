All you have left to do is run the opencv_traincascade.exe tool with the correct parameters! You have almost trained your own cascade classifier!

### A note on parameters
I do not know what all of these parameters do. Here is a list of the parameters that I do not know what to do with and will not be covering:-weightTrimRate <weight_trim_rate = 0.95>, -maxDepth <max_depth_of_weak_tree = 1>, and -maxWeakCount <max_weak_tree_count = 100>.

If anyone reading this knows what these do, send me an e-mail and I will add them to the tutorial.
# The opencv_traincascade function: Parameters
#### -data <cascade_dir_name>
This is the folder where opencv_traincascade will store your cascade's stages, parameters, and final result. The folder used for that in the training arena is the classifier directory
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
When a cascade classifier is trained against the same dataset too many times, it becomes too specific to that dataset. This is called overfitting. This parameter is used to prevent over-training cascade classifiers. The acceptance ratio is a measurement of how accurate the cascade classifier is with the current dataset (citation needed). When it gets to below the acceptanceRatioBreakValue, opencv_traincascade will stop training and create the cascade classifier. If it isn't set, it will only stop training once it has finished going through all of the stages you set. I have found that a good value for this parameter is 0.00005.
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
##### ----- Discrete Adaboost
The Discrete Adaboost algorithm is the simplest boosting algorithm of the four. When the cascade classifier tries to detect an object, it sorts the output of each stage into two discrete groups, negatives and positives. While the other three boosting algorithms are generally better than Discrete Adaboost, it sometimes surpasses their accuracy when the max_depth parameter is increased. I have not messed around with this boosting algorithm or the max_depth parameter, so I leave this for you to experiment with.
##### ----- Real Adaboost
Real Adaboost is similar to Discrete Adaboost, except that instead of sorting detection into negative and positive classes, it gives each detection a probability of being negative or positive. I have had trouble using Real Adaboost, but if you can get it to work, it is definitely good to experiment with.
##### ----- Gentle Adaboost
Gentle Adaboost is one of the most popular boosting techniques. It is essentially the same as Real Adaboost, except that it tries to make sure the probabilities do not become overweighted because of random chance.
##### ----- LogitBoost
I have heard that Logitboost is similar in its results to Gentle Adaboost, but I have not personally used it and have found very little documentation about how it works.
#### -minHitRate <min_hit_rate> = 0.995>
This is the minimum chance that a stage will correctly identify a positive image as positive. I usually set this value to 0.999, but the default would also likely work.
#### -maxFalseAlarmRate <max_false_alarm_rate = 0.5>
This is the maximum fraction of false alarms each stage will have. While 0.5 (50%) seems high, it is actually fine because all you need is for each stage to have a better than guessing chance to correctly identify the object, as the accuracy will increase exponentially per stage.
### Haar-Only Parameters
Haar cascades have one extra parameter, while HOG and LBP cascades have no extra parameters
#### -mode <BASIC(default) | CORE | ALL
BASIC will use only "upright" Haar features and ALL will use both upright and 45 degree rotated features. I was unable to find any documentation on what the CORE setting does.
## Readjusting Parameters
Sometimes, when you test the cascade, it will either give you too many false positives or too many false negatives. To deal with the issue of false negatives, you can either feed it more positive training data, or you can retrain it with a reduced number of negatives per stage. To solve the problem of false negatives, you can captures each false negative image and retrain the cascade using those false positives as some of your background pictures (see notes about taking pictures with OpenCV on the FTC app).
## After entering the command
After you enter the command, it should start training the various stages. This will take a very long time. It should print a table containing the stage number (at the top), the feature number, the hit rate, and the false alarm rate.
## After the Cascade Classifier is Generated
Once the training is complete, the cascade classifier will be in the classifier folder with a large amount of other .xml files (hint: it is called cascade.xml). Copy it into the trained_cascades folder. You have now trained a cascade classifier!