# Computer vision in autonomous driving tasks
This project was first created as part of the undergraduate course "Image processing methods" at MISIS University and continues to develop to this day.

To begin with, it is worth getting acquainted with content of cource and data to [download](https://github.com/sadekovlar/cv_book#data) additionally.

Presentations on lectures can be found [here](http://www.sadekov.su/ed_23_23.php).

## Сontent of cource

* Module 1 Basic image operation
* * Module 1a Camera, project and reproject points, bev transform
* * Module 1b Camera calibration
* * Module 1c Image compression
* Module 2 Image preprocessing
* * Module 2a Morphology
* Module 3 Edge detector
* Module 4 Feature point detector
* * Module 4a Feature tracking, image comparison
* * Module 4b Area detector. Segmentattion mapping
* Module 5 Hough Detector for camera calibration
* Module 6 Optical flow
* Module 7 Stereovision. Disparity map, 3d point create
* * Module 7a Stereovision. Camera calibration
* Module 8 Visual odometry
* Module 9 Structure for motion
* Module 10 Video and inertial data fusion

## How To Contribute

Use Github Flow, so all code changes happen through pull requests
1. Fork the repo and create your branch from main.
2. If you've added code that should be tested, add tests.
3. Ensure the test suite passes.
4. Make sure your code lints.
5. Issue that pull request!

## Document requirements

When you intend to contribute something, you should assure:
* File name 
* Content structure
* Content format (.py format files with comments)

## Tools Used

| Module or library | What is it for |
| --- | --- |
| `cv2` | Open library for working with computer vision algorithms, machine learning and image processing| 
| `os` | Library of functions for working with the operating system |
| `sys` | Module provides access to some variables and functions that interact with the python interpreter |
| `math` | The built-in module provides a set of functions for performing mathematical, trigonometric and logarithmic operations. |
| `time` | The module works with time, returns the time in seconds since the beginning of the epoch as a floating-point number. |
| `numpy` | Library that is used for mathematical calculations: starting with basic functions and ending with linear algebra, which helps to process images and videos. |
| `inspect` | Module provides several useful functions that help to get information about live objects, such as modules, classes, methods, functions, traces, frame objects and code objects. |
| `skimage` | Library designed for image processing (import measure). |
| `srccam` | Install with the command `cd srccam;` `pip install .`.|
