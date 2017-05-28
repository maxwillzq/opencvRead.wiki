 http://docs.opencv.org/3.2.0/db/df5/tutorial_linux_gcc_cmake.html

```c++ 
\\sample codes
#include <opencv2/opencv.hpp>
using namespace cv;
Mat image;
image = imread(file,1);
namedWindow("window name", WINDOW_AUTOSIZE);
imshow("Display", image);
waitkey(0);
```

use cmake to build it

http://docs.opencv.org/3.2.0/d7/d16/tutorial_linux_eclipse.html

Qiang: how to output opencv linked lib path?

If you do not know where your opencv files are, open the Terminal and type:
pkg-config --cflags opencv
For instance, that command gave me this output:
-I/usr/local/include/opencv -I/usr/local/include


http://docs.opencv.org/3.2.0/d4/db1/tutorial_documentation.html

This page show good example how to use latex in doxygen document.


http://docs.opencv.org/3.2.0/db/dfa/tutorial_transition_guide.html

describe how to transit from opencv 2.4 to 3.2

Good way to use cv:algorithm

```c++
// good ways
Ptr<SomeAlgo> algo = makePtr<SomeAlgo>(...);
Ptr<SomeAlgo> algo = SomeAlgo::create(...);
```

It also have a lot machine learning function in ml module. This is rewritten in 3.0
ocl (opencl) have been hide behind c++ interface


## The Core Functionality (core module)

http://docs.opencv.org/3.2.0/d6/d6d/tutorial_mat_the_basic_image_container.html

Mat no need manage memory manually 
Use reference count for memory management, also assign and copy only copy header,
not the pointer matrix.
If users want to copy the matrix, use function clone() or copyTo()

http://docs.opencv.org/3.2.0/db/da5/tutorial_how_to_scan_images.html
example code how to read and scan image https://github.com/opencv/opencv/blob/master/samples/cpp/tutorial_code/core/how_to_scan_images/how_to_scan_images.cpp
```c++
#include <opencv2/core.hpp>
#include <opencv2/core/utility.hpp>
#include "opencv2/imgcodecs.hpp"
```


http://docs.opencv.org/3.2.0/d7/d37/tutorial_mat_mask_operations.html

http://docs.opencv.org/3.2.0/d5/d98/tutorial_mat_operations.html

read grayscale image: Mat img = imread(filename, 0);
write to filename: imwrite(filename, img);
use imdecode and imencode to read and write image from/to memory rather than a file.
Read information at (x,y):  Scalar intensity = img.at<uchar>(Point(x, y));  or img.at<uchar>(y,x);

cvtColor(img, grey, COLOR_BGR2GRAY); //convert color image to grayscale

Change image type from 8UC1 to 32FC1: src.convertTo(dst, CV_32F);

 very useful to see intermediate results of your algorithm during development process. OpenCV provides a convenient way of visualizing images. A 8U image can be shown using:

```c++
Mat img = imread("image.jpg");
namedWindow("image", WINDOW_AUTOSIZE);
imshow("image", img);
waitKey();
```

http://docs.opencv.org/3.2.0/d5/dc4/tutorial_adding_images.html

```c++
#include "opencv2/imgcodecs.hpp"
#include "opencv2/highgui.hpp"
#include <iostream>
...
  addWeighted( src1, alpha, src2, beta, 0.0, dst);
   imshow( "Linear Blend", dst );
   waitKey(0);
```











