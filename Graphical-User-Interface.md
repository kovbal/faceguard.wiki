This page describes the C++ components of the GUI and the important use cases.

Outline
=======

For user interactions it is helpful to have a graphical user interface. The GUI were made with the _Qt Creator_ application with the _Design_ sub component, and compiled to C++ code during the build process.

In the software there are three windows which will pop up in different situations.

Qt *.ui files
=============

The GUI components for the application can be described in an *.ui file. The syntax of this file is XML. Ui files should not be edited with a text editor, instead with _Qt Creator_ or _Qt Design_. The latter can be found both as a standalone application or in the _Qt Creator -> Design_ tab.

During the build process all of the *.ui files are compiled to C++ code, which can be reached via a header file. The name of the header file is the same as the *.ui file, but with a _ui__ prefix and _.h_ extension.

MainWindow
==========

A _MainWindow_ class object is instantiated in the _main.cpp_, so if the user starts the application it immediately shows this window. The constructor of the class builds up the GUI elements with the generated C++ code.

The _MainWindow_ class is responsible for handling the attached camera. In every second the _MainWindow::UpdateCameraImage()_ method is called 33 times. This procedure captures the image of the camera, and then executes the preprocessing step on it ([Preprocessing of the images](https://github.com/kovbal/faceguard/wiki/Preprocessing-of-the-images)). If the preprocessing was successful then the processed image is shown on the window by setting the pixmap attribute of a _QLabel_.

Also on the _MainWindow_ layout there are some buttons and a _File_ menu. With the help of these GUI elements the user can create and load databases, and can identify the currently captured face. Also on the layout there is a button named _Freeze image_, which stops the capturing of the images of the camera, so all of the instructions are performed on this image.

Database creation
=================

There is support for creating database from previously captured images saved as JPEG files, or from the image of the camera. In both cases first a face recognizer has to be applied. This can be achieved via _File -> Select face recognizer_ which pops up a _FaceRecognizerSelectorWidget_ window.

From camera
-----------

Clicking on the _Add to database plan_ button, the image is stored in the database with the given name, which can be set with a _QLineEdit_ component next to the previously mentioned button. Multiple images can be assigned to the same name. After the user added all of the required names and images to the database plan, clicking on the _Create database_ button a file selector window will pop up, where the user can choose the name and the location of the files, which will be created. Any existing files with the same names will be overwritten.

From image files
----------------

Clicking on the _File -> Create database_ button an other window (_DatabaseCreator_) will pop up. This window was implemented similarly as the _MainWindow_, so it consists of a databasecreator.h, databasecreator.cpp and a databasecreator.ui file. An object from the class is instantiated in the _MainWindow_ class, but is hidden until the user activates the previously mentioned _File -> Create database_ menu item.

On the _DatabaseCreator_ window, the user can choose a folder by clicking on the _Browse_ button in the row of the _Database directory:_ label. The user can manually type the location of the directory, but it is more convenient to use the former solution. The location of the directory can be given by relative or absolute path. The saved file name and location can be given similarly with the _Browse_ button next to the _Save file:_ label.

Clicking on the _Create_ button the application will find all of the files from the selected directory, which are in the format _firstname-lastname-number.jpg_. This format can be described with the [Qt regular expression](http://doc.qt.io/qt-4.8/qregexp.html): (`\w+_\w+_\d+.jpg`), so the file names contain the first and last name and a number of the person. After loading the images the software will train the selected face recognizer and save the created database.

Loading database from file
==========================

To load a previously saved database the correct face recognizer (the same method with the same settings which were used during training) has to be selected.

Clicking on the _File -> Load database_ menu item a file selector window will pop up. With this the _DatabaseName_.facedb file has to be selected. It is assumed that a _DatabaseName_.facedb.nlabels file also exists according to [File format](https://github.com/kovbal/faceguard/wiki/File-format). If both files exist then the application trains the currently selected face recognizer and load the names and IDs.

Identification
==============

For identification a database have to be created or loaded. This assumes that a face recognizer is selected as well.

The user can identify a person by using an image file or the image of the camera. The former can be achieved by clicking on the _Identify from image_ and the latter by clicking on the _Identify from camera_ button. For the first one a browser window will pop up, and the user can select an existing JPEG file. For the second one the software uses the last captured image of the camera.

In both cases the best match found is written under the image of the camera. Along the name also the confidence level is printed. The latter is a number which describes how sure the software is about the chosen person. A lower number means more confidence.

FaceRecognizerSelectorWidget
============================

By clicking on the _File -> Select face recognizer_ menu item a _FaceRecognizerSelectorWidget_ window will pop up. This class is similar to the _DatabaseCreator_, it is instantiated in the _MainWindow_ and also uses _.h_, _.cpp_ and _.ui_ files.

On this widget the OpenCV face recognizer can be selected then applied. Selecting a face recognizer changes the layout of the widget through a _QStackedWidget_. This is necessary, because the different face recognizers have different parameters which have to be set. In our application only one face recognizer is applied, which is stored in the _FaceRecognizerContainer_ singleton class.

* [Eigen Face Recognizer](http://docs.opencv.org/modules/contrib/doc/facerec/facerec_api.html#createeigenfacerecognizer)
* [Fisher Face Recognizer](http://docs.opencv.org/modules/contrib/doc/facerec/facerec_api.html#createfisherfacerecognizer)
* [LBPH (Circular Local Binary Pattern Histogram) Face Recognizer](http://docs.opencv.org/modules/contrib/doc/facerec/facerec_api.html#createlbphfacerecognizer)

Known issues and room for improvement
=============================

* In the DatabaseCreator widget the progress bar next to the _Feedback_ label is not used. It could be an improvement to provide some feedback to the user during the process of the training.
* The _DatabaseName_.facedb.nlabels file should contain the settings of the face recognizer which were used during the training of the database. This information could be used during the database loading process.