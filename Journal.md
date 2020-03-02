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

### II. Number  Recognition

**26.02.2020**

## C. Motion

### I. Units Conversing and Distance Calculating

**26.02.2020**

### II. Number Pointer

**26.02.2020**