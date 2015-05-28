database.[cpp|h]
================

Database class
--------------

Its purpose is to link together the internally used IDs (which is required by the OpenCV) and the names of the users. Also training with the currently selected FaceRecognizer can be executed via this class. Saving / Loading should always occur via the _Database_ because it uses the file convention described in [File format](https://github.com/kovbal/faceguard/wiki/File-format).

databasecreator.[cpp|h|ui]
==========================

DatabaseCreator class
---------------------

facepreprocessor.[cpp|h]
========================

facepreprocessorfactory.[cpp|h]
===============================

facerecognizercontainer.[cpp|h]
===============================

facerecognizerselectorwidget.[cpp|h|ui]
=======================================

main.cpp
========

mainwindow.[cpp|h]
==================