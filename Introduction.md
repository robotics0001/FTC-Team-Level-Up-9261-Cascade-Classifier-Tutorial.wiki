# What is a Cascade Classifier?
To answer this question, we first need to understand what we mean by classifier. In computer vision, a classifier is any algorithm that can separate objects into discrete classes. They can be as simple as a square detector or as complicated as a pedestrian tracker. Using a single classifier for object detection, however, is sometimes not an option, as single classifiers are often too inaccurate to reliably use.

Enter the cascade classifier. 

Cascade classifiers chain multiple classifiers together, drastically increasing the accuracy of the overall classifier's detections. To create the individual classifiers that make up a cascade classifier, you usually use a machine learning algorithm to identify the important features of the target objects in a large dataset. The three most common types of cascade classifiers are Haar cascades, LBP (Local Binary Pattern) cascades, and HOG (Histogram of Oriented Gradient) cascades.  LBP cascades are much faster than Haar cascades, but have a higher false positive rate. I don't know much about HOG cascades, but I've heard that they are similar to Haar cascades. In this tutorial, I will be focusing on creating Haar cascades, but all of the other cascades can be created using the same process (I will note where any deviations occur for anyone who is interested in creating LBP cascades or HOG cascades).

## Haar Cascades
Haar cascades are the most accurate, but also the slowest. They work by finding straight line features of the target image using the Viola-Jones algorithm. In this picture of a face for example, the cascade trainer found two features of interest: the bridge of the nose is always lighter than the area next to it and the area under the eye sockets is always lighter than the eye sockets themselves. While this is a simple example, real Haar cascades look at thousands of features similar to these ones.

![](https://docs.opencv.org/3.3.0/haar.png)

### Haar Cascades in FTC
In my experience, running haar cascades on FTC legal phones like the Moto G2 does work, but is EXTREMELY slow. You should use them if you really need the extra accuracy boost that they give you.

## LBP cascades
LBP stands for local binary patterns. Like its name suggests, LBP classifiers do a binary calculation on groups of pixels, and use the values produced by the calculation to find features. LBP cascades produce more false positives than haar and HOG cascades, but are also significantly faster. The reason for this speed difference is partially because of the method each classifier uses to calculate features. Haar classifiers use floating point math to calculate features, while LBP cascades use integer math. This quality also makes then much faster to train, reducing training times from weeks to hours.
Below is a comparison of haar cascade feature calculation (top) to LBP feature calculation (bottom)

<img src="https://docs.opencv.org/3.3.0/visualisation_video.png" width="460">

### LBP cascades in FTC
In my opinion, LBP cascades are the best type of cascade to use for FTC. They have extremely low training times, run at high fps (for opencv) on FTC legal phones, and require less training time. While haar cascades are more accurate, they often take weeks to train, making them hard to experiment with. Also, they run at much slower speeds. Our team is currently getting around 7 FPS with our jewel LBP cascade (This is a lot for opencv). Previously in the season, we attempted to use a haar cascade on our phone. It ran at 0.25 FPS (This is very slow, even for opencv). It is possible to train a LBP cascade that is as good as a haar cascade, it just requires some experimentation with parameters.

## HOG cascades
HOG stands for histogram of oriented gradients. I have absolutely zero experience with HOG cascades. ~~From what I've read on the internet, HOG cascades are used with support vector machines to create very accurate object classifiers. HOG cascades, however, do not work in real time, which is a major problem for any applications in robotics.~~ It turns out HOG cascades DO work in real time and DO NOT require a support vector machine to work. However, OpenCV's implementation of the HOG cascade has been deprecated, and so cannot be used in the current version (this is sad). However, HOG features (not cascades), which I will likely be covering in a different tutorial, can be used in a support vector machine to produce highly accurate classifiers that work in real time (albeit much slower than cascade classifiers)

### HOG cascades in FTC
Because of the fact that OpenCV no longer has an implementation of a HOG cascade, using one would require either an old version of OpenCV or a completely new implementation of the HOG cascade. While it is possible to do both of these things, it would mean either sacrificing functionality or a major investment of time, it is likely not the best choice for FTC. (If anyone actually creates a working one, e-mail me and I'll add a link to your github)