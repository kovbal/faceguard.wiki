For user interactions it is necessary to have a graphical user interface. The GUI were made with the _Qt Creator_ application with the _Design_ sub component, and compiled to C++ code during the _qmake_ process.

In the software there are three windows which will pop up in different situations.

Qt *.ui files
=============

The GUI components for the application can be described in an *.ui file. The syntax of this file is XML. Ui files should not be edited with a text editor, instead with _Qt Creator_ or _Qt Design_. The latter can be found both as a standalone application or in the _Qt Creator -> Design_ tab.

During the process of the _qmake_ all of the *.ui files are compiled to C++ code, which can be reached via a header file. The name of the header file is the same as the *.ui file, but with a _ui__ prefix and _.h_ extension.

MainWindow
==========

A MainWindow class object is instantiated in the _main.cpp_, so if the user starts the application it immediately shows this window. In the constructor of the class it builds up the GUI elements via the generated C++ code.

The _MainWindow_ class is responsible for handling the attached camera. In every second the _MainWindow::UpdateCameraImage()_ method is called 33 times. This procedure captures the image of the camera, and then executes the preprocessing step on it ([Preprocessing of the images](https://github.com/kovbal/faceguard/wiki/Preprocessing-of-the-images)). If the preprocessing was succesful then the processed image is shown on the window by setting the pixmap attribute of a _QLabel_.

Also on the _MainWindow_ layout there are some buttons and a _File_ menu. With the help of these GUI elements the user can create and load databases, and can identify the currently captured face. Also on the layout there is a button named _Freeze image_, which stops the capturing of the images of the camera, so all of the instructions are performed on this image.

Database creation
=================

There is support for creating database from previously captured images saved as jpg files, or from the image of the camera. In both case first a face recognizer has to be applied. This can be achieved via _File -> Select face recognizer_ which pops up a _FaceRecognizerSelectorWidget_ window.

From camera
-----------

Clicking on the _Add to database plan_ button, the image is stored in the database with the given name, which can set with a _QLineEdit_ component next to the previously mentioned button. There is no constraint given according to the number of images added to a name. After the user added all of the required names and images to the database plan, clicking on the _Create database_ button a file selector window will pop up, where the user can choose the name and the location of the files, which will created.

From image files
---------------

FaceRecognizerSelectorWidget
============================