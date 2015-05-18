Outline
-------

The input of the used face recognition algorithms is a fixed-size grayscale image which only contains the face.
In order to produce conforming images, the input from the webcam must be preprocessed.<br>
Carrying out these operations are the responsibility of the `FacePreprocessor` class.

An instance of the `FacePreprocessor` class is intended to process only one image, so a new instance must be created for each video frame.
Since the class uses multiple `CascadeClassifier`s it is best to create these instances using the `FacePreprocessorFactory` [factory class](https://en.wikipedia.org/wiki/Factory_%28object-oriented_programming%29).

The preprocessing is inspired by the manual process described in the [Gender Classification with OpenCV](http://docs.opencv.org/modules/contrib/doc/facerec/tutorial/facerec_gender_classification.html) tutorial.

Detailed description
--------------------

The member function `FacePreprocessor::Preprocess()` returns the cropped, preprocessed and scaled image.
It throws a `NoFaceFoundException` if no face was found.

The function first converts the input image to grayscale if it is not already in that form.
After that histogram equalization is performed.

At that point face detection is performed with the following parameters: only the largest face is returned and the face must not be smaller than the ⅕ of the input image.
Both of these parameters serve as an optimization since they reduce the work the Haar classifier needs to do.
The used Haar classifier is the one that is bundled with OpenCV ("haarcascade_frontalface_default.xml").

Sometimes people tilt their head, so after a face is detected, the algorithm tries to rotate the face.
The angle is determined by locating the eyes on the face.
The eye detection is ran on the upper half of the face—this speeds up the detection and removes a lot of false positives.
The detection is done with the "haarcascade_eye.xml" Haar classifier.
Since the objects detected by the classifier may intersect, the intersecting objects needs to be removed.<br>
If the eyes are found and their angle is lower than 20° then the face is rotated.
The 20° threshold exists because we assume cooperative users.
Not the whole image is rotated, only the region that contains the face.
Since the cropping after the rotation would mean black pixels, a larger region is rotated and then cropped.
That way more pixels are processed, but not nearly as much as the whole image.
A border must be added in case the rotated region contains pixels that are not part of the image (e.g. the face is near one of the borders).

After the rotation, the processed image is scaled to 384x384 pixels.
Since the detected faces rarely have the aspect ratio of 1:1, a border must be added before the image is scaled.

The returned preprocessed image always contains the largest face on the input image scaled to 384x384.
However, it is not guaranteed that it is rotated correctly.
This information can be queried by a set of getter functions (`AreEyesFound()`, `IsRotated()`).
Another way is to use the `GetAccuracy()` member function.
It returns 1.0 if both eyes were found and their angle was lower than 20°.
If the eye detection was not successful it returns a lower value.

Known issues
------------

The face detection algorithm is quite robust, it can even detect barely visible faces, although some false positives might occur.
The exact position and size of the rectangle around the face, can differ significantly even between very similar images.
This phenomenon may cause problems during the face recognition phase—some algorithms tolerate this better than others.

The face rotation described earlier, depends on finding the correct position of the eyes.
Most online sources recommend the usage of the Haar classifier shipped with OpenCV for this purpose.
However, our tests showed that this method has a very low reliability—it rarely finds both eyes or finds features that often intersect.
Because of these results an alternate method was developed (`GetEyesAlternateMethod()`), however, that performed even worse, so it is not used.

Faces are often illuminated from one side, and histogram equalization amplifies this effect.
This means that faces are often extremely bright on one side, and very dark on the other.
It might be a good idea to equalize the histogram of both sides independently, as suggested by the [Mastering OpenCV](https://github.com/MasteringOpenCV/code/blob/master/Chapter8_FaceRecognition/preprocessFace.cpp) book.
