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


http://docs.opencv.org/3.2.0/db/d64/tutorial_load_save_image.html





