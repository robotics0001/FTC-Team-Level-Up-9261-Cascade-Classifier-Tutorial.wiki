# Images
## Types of images
Cascades use two different types of images, negative images and positive images. Positive images are images which have your object in them, while negative images are pictures of anything except your object. Both negative and positive images should be taken in a variety of lightings, scales, and poses. While they can be saved in most commonly used formats, .bmp images seem to reduce training time, so the image converter program in the misc tools folder can optionally be used to turn your images to .bmp form.
## Number of images
Cascade classifiers need a lot of images. Not as many as a neural network, but still, a lot. To get negative images, the best method I know of is to either extract them from a video or to download a few thousand grayscale images off a site like [ImageNet](http://www.image-net.org/). Positive images can sometimes be easily downloaded from the internet as well, but for FTC, this (unfortunately) isn't the case. Large numbers of positive images can, however, be generated from small subsets of positive images using the createsamples tool (this will be covered in step 2) (currently broken in opencv 3.4.0's official release, but not on the Github. I will be fixing my version of createsamples soon). This approach has its drawbacks, but does give decent results in my experience. There is no set number of negative and positive images. The general rule is the more data, the better the cascade.
## Storage
The positive images should be stored in the positive_image folder and the negative images should be stored in the negative_image folder
## Annotation
This is the most tedious part of the entire process. You have to label the location of your object in each of your images by hand. Expect this to take a while. OpenCV provides a useful took for doing this: opencv_annotation, which is located in the tools/annotation folder.

To run the program, run the command line, navigate to the Training Arena directory, and run this command:
```
tools/annotation/opencv_createsamples.exe --annotations=<absolute path to your positives.txt file in the positive_images folder> --images=<absolute path to your positive images folder>
```
This should cause the annotation program to open an image on the screen. If the image is so large you can't work with it, press the escape key to exit the program and then run this command:
```
tools/annotation/opencv_createsamples.exe --annotations=<absolute path to your positives.txt file in the positive_images folder> --images=<absolute path to your positive images folder> --maxWindowHeight=<number of pixels high the max image height should be. If an image is above this height it will be resized by the 1/resize factor> --resizeFactor=<2 by default, I usually use 4>
```
This program will let you draw bounding boxes for your object. To draw a bounding box, click once on the picture to specify a corner, and again to specify the opposite corner. To confirm your selection, press c. The box should turn from red to green. If you made a mistake with your selection, press d to delete your last confirmed selection. Escape exits the program, and n moves you to the next picture. You should draw one bounding box for each instance of the object in your image. The program will continue to run until you have annotated all your positive images. If you decided not to draw a bounding box on one of your positive images, go into the positives.txt file and delete it. It will be the only photo in the list with only a zero after its name. The positives.txt is a list of all the positive images and the coordinates of the bounding boxes. It will be used later during the createsamples part of the tutorial.
### Do I need to annotate negative images?
No, you don't need to annotate negative images. You do however need to make a list of all your negative images.