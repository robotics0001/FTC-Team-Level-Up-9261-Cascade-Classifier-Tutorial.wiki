### Loading the cascade
The first step in using your cascade classifier is to actually load it into a CascadeClassifier object. OpenCV lets you do this easily by giving the CascadeClassifier a filepath to reference when it is first created. However, because FTC uses Android phones, we can either write the file to the phone's SD card, or we can load the cascade by copying it from the resources folder in the FTC app to a temporary file, and then reading from that file (Android is weird so we can't directly access the file). We chose the second option because it lets us easily change the cascade classifier for testing purposes. This tutorial will only cover the second option in detail, however, the first option is still just as valid. Also, the rest of the steps assume you followed the tutorial for installing OpenCV on Android. If you used a different method of installing OpenCV, the method I use can be adapted without much difficulty, but I will not be covering it here. the code I use for loading the cascade classifier I got from [this question](http://answers.opencv.org/question/35945/haar-cascade-in-android/) on the OpenCV question forum.
## Create the raw folder
First you need to create a place to store your cascade classifier xml file. It should be stored in the res\raw folder of the FtcRobotController folder. However, this folder doesn't exist yet, so you have to create it. To create your own raw folder, simply copy-paste one of the folders already inside the res folder, rename it to raw, and delete everything inside it. Then copy paste your cascade classifer xml into the new raw folder.
## Create the cascade classifier object
Next, go to the RobotControllerActivity class. It is located in the FtcRobotController folder in the "internal" section. This class is what actually controls the FTC app on the Android phone. At the top of the class where all the variables are defined, create a new public static CascadeClassifier object. The line of code you use to create it should look something like this: 
```java
public static CascadeClassifier yourcascadename;
```
Next, go the the bottom of the class and create a new loadCascade() function. This function should contain the following code:
```java
private void loadCascade() {

    try {
      InputStream is = getResources().openRawResource(R.raw.yourcascadename);
      File cascadeDir = getDir("cascade", Context.MODE_PRIVATE);
      File mCascadeFile = new File(cascadeDir, "cascade");
      FileOutputStream os = new FileOutputStream(mCascadeFile);
      byte[] buffer = new byte[4096];
      int bytesRead;
      while ((bytesRead = is.read(buffer)) != -1) {
        os.write(buffer, 0, bytesRead);
      }
      is.close();
      os.close();
      yourcascadename = new CascadeClassifier(mCascadeFile.getAbsolutePath());
      if (face_cascade.empty()) {
        Log.v("MyActivity", "--(!) Error loading A\n");
        return;
      } else {
        Log.v("MyActivity", "Loaded cascade classifier from " + mCascadeFile.getAbsolutePath());
      }
    } catch (IOException e) {
      e.printStackTrace();
      Log.v("MyActivity", "Failed to load cascade. Exception thrown: " + e);
    }
}
```
This uses the R class to load your cascade from the res folder, then write it to a known location and read it from there. Initially, the R.raw.yourcascadename class might give errors, but these are usually because the R class might not have been generated for your cascade yet, and will go away after you run the program. The next step is to call the loadCascade() function. We call it in the onManagerConnectedFunction in the definition of mLoaderCallback. This loads the cascade right after OpenCV starts. The mLoaderCallback object should look like this:
```java
private BaseLoaderCallback mLoaderCallback = new BaseLoaderCallback(this) {
      @Override
      public void onManagerConnected(int status) {
        switch (status) {
          case LoaderCallbackInterface.SUCCESS: {
            Log.i(TAG, "OpenCV loaded successfully");
            mOpenCvCameraView.enableView();
            loadCascade();
          }
          break;
          default: {
            super.onManagerConnected(status);
          }
          break;
        }
      }
    };
```
## Using the cascade classifier in a program
First, start by creating a new blank OpenCV program. It should look like this (assuming you installed OpenCV using Botcat's tutorial):
```java
@Autonomous(name = "Name", group = "Stuff")
public class BackgroundGetter extends LinearOpMode implements CameraBridgeViewBase.CvCameraViewListener2 {
    @Override
    public void runOpMode() {

        waitForStart();

        startOpenCV(this);

        while (opModeIsActive()) {

        }
        stopOpenCV();
    }

    @Override
    public void onCameraViewStarted(int width, int height) {

    }

    @Override
    public void onCameraViewStopped() {

    }

    @Override
    public Mat onCameraFrame(CameraBridgeViewBase.CvCameraViewFrame inputFrame) {
        Mat raw = inputFrame.rgba();
        return raw;
    }

    //Starts Opencv by sending a start message to FtcRobotControllerActivity
    public void startOpenCV(CameraBridgeViewBase.CvCameraViewListener2 cameraViewListener) {
        FtcRobotControllerActivity.turnOnCameraView.obtainMessage(1, cameraViewListener).sendToTarget();
    }

    //Stops Opencv by sending a start message to FtcRobotControllerActivity
    public void stopOpenCV() {
        FtcRobotControllerActivity.turnOffCameraView.obtainMessage().sendToTarget();
    }
}
```
Right after the class's start (and outside runOpMode()), add the line:
```java
CascadeClassifier yourcascade;
```
This creates a global CascadeClassifier object. Next, you have to copy the cascade from the RobotControllerActivity class into the new cascade object. This is done in the onCameraViewStarted() function, so that it only copies the cascade once. The onCameraViewStarted() function should look like this:
```java
@Override
public void onCameraViewStarted(int width, int height) {
    yourcascade = FtcRobotControllerActivity.yourcascadename;
}
```
You can't just define and copy the cascade classifier at the same time because it would then be a local variable, and so would be inaccessible by the onCameraFrame() function. To use your cascade classifier, create a new MatOfRect object to store the detected bounding boxes and then call the detectMultiScaleMethod on the image. This is done like this:
```java
MatOfRect boundingBoxes = new MatOfRect();
yourcasade.detectMultiScale(inputImage,boundingBoxes);
```
boundingBoxes now contains the bounding boxes of each detected object. To interact with each one, in this case drawing them to the screen, convert it to an array and loop through each rectangle, as shown in this example:
```java
 for(Rect box: boundingBoxes.toArray()) {
            Imgproc.rectangle(draw,new Point(box.x,box.y), new Point(box.x+box.width,box.y+box.height),new Scalar(0,0,0),5);
}
```
### Notes About detectMultiScale
1. Cascade Classifiers work on grayscale images. Passing it a color image will not cause an error, as it will just convert it from color to grayscale, but you can save a lot of FPS by using the inputFrame.gray image instead of the inputFrame.rgba image.
2. detectMultiScale has some other parameters. Here is the full list of parameters in the order the function takes them: inputImage, boundingBoxes, scaleFactor (this is the scale factor the cascade uses to create an image pyramid for detecting objects at multiple scales. 1.1 is the default value for this and usually works very well. Smaller values (greater than 1) make it more accurate, but slower, while larger values make it faster, but less accurate), minNeighbors (this is basically the confidence threshold for the detections. The default is 3, but I usually set this to 5 or more), flags (I don't think this works so just set it to 0), minimumBoundingBoxSize, maximumBoundingBoxSize (These two parameters are the minium and maximum sizes for the detected bounding boxes, and are used to remove obvious false detections, setting one of them as an empty size object will remove that limit. For example, making minimumBoundingBoxSize an empty size object would allow the detections to be any size less than the maximumBoundingBoxSize)