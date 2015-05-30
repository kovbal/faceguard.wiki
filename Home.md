FaceGuard 
=======================

This wiki contains the documentation for our coursework of the biometric identification course on the [University of Pannonia](http://www.uni-pannon.hu/).

Our goal was to identify people using a webcam based on a small set of training picture.

The application is written in C++ using the [Qt framework](http://www.qt.io/download-open-source/) and the [OpenCV](http://opencv.org/downloads.html) library.
It was tested under Windows 7, Windows 8.1 and Fedora 19.

__The purpose of this wiki is to document our application in order to easen further development.__
We intend to provide a high-level overview of the software _for developers_.
Basic knowledge of C++ programming, OpenCV, and Qt is assumed.
It only serves as an introduction, and does not describe every detail of the application—that knowledge is only obtainable by _reading the source code_.
It is probably advisable to start the reading with the [GUI page](https://github.com/kovbal/faceguard/wiki/Graphical-User-Interface).
 
Basic assumptions
-----------------

During the develeopment of our application we assumed that the user is cooperative.

As stated earlier, our goal was to _identify_ people, i.e. decide which person from a database sits in front of the computer.

How to compile
---------------

In order to compile the application, the [Qt framework](http://www.qt.io/download-open-source/) and the [OpenCV](http://opencv.org/downloads.html) library must be installed.

Under Windows the `OPENCV_PATH` and the `OPENCV_VERSION` qmake variable must be set correctly during the Makefile generation.
These values can be set in Qt Creator under the label _Additional arguments_ (_Projects_ → _Build Settings_ → _Build Steps_ → _qmake_ → _Additional arguments_).
Example values:
 - `OPENCV_PATH=../../opencv`
 - `OPENCV_VERSION=2411`

Under Linux, the OpenCV library is often placed somewhere in the PATH, therefore the above parameters does not need to be set.
However, if it is located elsewhere then the variables can be set accordingly.

After compilation, the following files must be placed in the executable's directory:
- `haarcascade_frontalface_default.xml`
- `haarcascade_eye.xml`
- `haarcascade_mcs_eyepair_small.xml`
- `haarcascade_mcs_lefteye.xml`
- `haarcascade_mcs_righteye.xml`

The generated Makefile's _install_ target copies all neccessary files to the executable's directory, including the aforementioned XMLs and the required Qt and OpenCV DLLs.
The easiest way to run the _install_ step is to add a "custom build step" to Qt Creator (_Projects_ → _Build Steps_ → _Add Build Step_ → _"Make arguments":_ install).

Deployment under Windows
------------------------

After the generated Makefile's _install_ target has ran, the only files missing are the DLLs for the C++ runtime as stated in the [Qt deployment guide](http://doc.qt.io/qt-5/windows-deployment.html).
In order to deploy the application on Windows one must copy these files to the target machine.

License
-------------

The application is licensed under the BSD license.