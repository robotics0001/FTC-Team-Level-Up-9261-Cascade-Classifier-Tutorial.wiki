# What is a Cascade Classifier?
To answer this question, we first need to understand what we mean by classifier. In computer vision, a classifier is any algorithm that can separate objects into discrete classes. They can be as simple as a square detector or as complicated as a pedestrian tracker. Using a single classifier for object detection, however, is sometimes not an option, as single classifiers are often too inaccurate to reliably use.

Enter the cascade classifier. 

Cascade classifiers chain multiple classifiers together, drastically increasing the accuracy of the overall classifier's detections. To create the individual classifiers that make up a cascade classifier, you usually use a machine learning algorithm to identify the important features of the target objects in a large dataset. The three most common types of cascade classifiers are Haar cascades, LBP (Local Binary Pattern) cascades, and HOG (Histogram of Oriented Gradient) cascades.  LBP cascades are much faster than Haar cascades, but have a higher false positive rate. I don't know much about HOG cascades, but I've heard that they are similar to Haar cascades. In this tutorial, I will be focusing on creating Haar cascades, but all of the other cascades can be created using the same process (I will note where any deviations occur for anyone who is interested in creating LBP cascades or HOG cascades).

## Haar Cascades
Haar cascades are the most accurate, but also the slowest. They work by finding straight line features of the target image using the Viola-Jones algorithm. In this picture of a face for example, the cascade trainer found two features of interest: the bridge of the nose is always lighter than the area next to it and the area under the eye sockets is always lighter than the eye sockets themselves. While this is a simple example, real Haar cascades look at thousands of features similar to these ones.

![](https://docs.opencv.org/3.3.0/haar.png)

## LBP cascades
I'll write this soon

## HOG cascades
I'll write this soon
