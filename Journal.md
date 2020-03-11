## A. General

**26.02.2020**

designed sequence- and class-diagram

## B. Perception

**27.02.2020**

begin to build the number recognition model

**28.02.2020**

built the first edition of the number recognition model

### I. Image Pre-processing

**23.02.2020**

Basic paper detection using an image created in blender, gray scaling and hough circle detection. The test image contains a cirlce in it, which should be detected.

**24.02.2020**

Changed environment to use webcam images, as real world photos showed a considerably worse result.

**25.02.2020**

Changed environment to not use a circle, but detect the paper edges. Some contrast is assumed for that approach.
Image pipeline was created as: Gray scale -> bilateral filtering -> threshold -> median blur -> canny edge detection

**26.02.2020**

Improved image pipeline: Gray scale -> bilateral filtering -> adaptive threshold -> median blur -> border creation -> canny edge detection.

Border creation is useful, since an artificial edge is created at the border of the image, which returns better results, when the paper is not completely on the image.

Image pipeline continues with three ways: Hough line detection, Probibalistic hough line detection and contour detection.
Hough line detection hardly detects the image. Probibalistic hough line detection works a lot better, but not good enough to actually detect the paper. Contour detects all borders, but the contrast has to be high enough so that the image creates a continuous border (full circle).

**27.02.2020**

Decided for contour detection as the results were the best. The (mostly) correct contour is detected by abstracting the contour to a polygon with four corners, comparing the opposite edges, if they are roughly the same length, comparing the neighboring edges if they fullfil the aspect ratio of a paper and selecting polygons, which have a greater area than a certain threshold. (works great in test environment)

**01.03.2020**

Changed code into a class, which processes given images and optimized values. Added a bilateral filtering before the gray scale transformation, since it gives slightly better results.

**02.03.2020**

Changed selection of paper. Previously it was checked if the papers length of opposite edges and the aspect ratio were under a fixed threshold. Now a threshold in relation to the paper size is used insted. This means that small objects are no longer falsely identified as a paper. When disabling the check if the paper has a minimum size, the false positive rate is at nearly 0 in the test environment, while before over 20 small objects were detected, which were no papers.

Also added processing for the cut image. Previously the found paper was cut out of the input image, now it is processed with gray scale -> bilateral filtering -> adaptive threshold afterwards, so that the output shows the number with high contrast. Since the paper is one colored, this method works well.

**03.03.2020**

Worked on other machiene and tried to get number prediction working with the paper detection. Some issues showed up, but generally it appears to be working.

**04.03.2020**

Improved cut image processing. The colors are now inverted, as the number prediction learned with a white number on black ground. Also noise was reduced, especially on the edge of the image, which should increase prediction.

**05.03.2020**

Created class, which combines paper detection and number recognition. Tested both and both seem to work well together.

**10.03.2020**

Added distance calculation and paper position calculation to the perception module.

### II. Number  Recognition

**26.02.2020**

## C. Motion

### I. Units Conversing and Distance Calculating

**26.02.2020**

**09.03.2020**

Implemented distance and position calculation of a detected paper on an image.
The distance calculation is done by calculating the length of a line from the robot to the center point of the paper. For that the camera angle of the robots camera is used together with a line, which is created by abstracting that the whole images distance is the same as the paper. Like that a triangle is created and the distance can be calculated. With this method it is fairly accurate. The position of the paper is then calculated using the distance of the paper, the camera angle and the position of the paper on the image. Using the trigonomic functions the position can be calculated.

The received coordinates are in reference to the cameras position. The transformation to the torso coordinate system can be achieved by multiplying with a matrix, which transforms vectors from camera to torso system. (This is WIP at time of writing)

### II. Number Pointer

**26.02.2020**