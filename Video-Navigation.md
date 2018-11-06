# Video Navigation

There are two main ways to navigate using a video image / video stream
* Based on a known image size (Vuforia)
* Identifying colors/patters in an image (OpenCV)

## Vuforia navigation
The logic here is comparing the known size of an image (Vuforia Markers) vs the image obtained from the phone camera. The smaller the size of the marker, the farther away the phone camera is from the target.
The Vuforia library also allows us to identify the angle at which we are looking at the image, from where we can infer if the target is on the left, right, above or under.

Look at the details here [Explaining Video](https://www.youtube.com/watch?v=T3-F2xpaesg) and here [Ftc Forum messages](https://ftcforum.usfirst.org/forum/ftc-technology/android-studio/6866-vuforia-target-tracking-example)

The challenge remains on how to translate this information into a cartesian (XY) & heading of our robot. (Think of a checkerboard). We could create a table with pre-computed XY location values based on the 4 different images and its correspondent angles for each of these XY locations.

## OpenCV navigation
Applying a HUE filter to an image to determine the biggest object, and then identifying the center of that object in relation to the center of the image captured. Knowing the location of our camera, we can identify where the object is in relation to our robot and we can navigate to it.

This is the sample code we created in the past team meeting on October 2018. [Github Link](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/commit/1cd89b80c52d78d23870b659beb807dc50afb2d7)

## TensorFlow navigation
TensorFlow is a project that helps make machine learning more accessible. In FTC, we can use it with the camera to determine if the camera is seeing the cubes or balls. With this, we can determine if the cube is on the left, center, or right of the three minerals as needed for the Relic Recovery autonomous program. Because TensorFlow uses machine learning instead of hue filters, we are able to more accurately determine what the block looks like and base the detection on a previous knowledge of what the minerals look like rather than on a specific color, which can lead to incorrect detection of objects with similar colors.