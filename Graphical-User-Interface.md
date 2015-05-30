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

DatabaseCreator
===============

FaceRecognizerSelectorWidget
============================