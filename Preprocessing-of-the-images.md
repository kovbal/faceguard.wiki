The input of the used face recognition algorithm is a grayscale image which only contains the face.
In order to produce conforming images, the input from the webcam must be preprocessed.<br>
Carrying out these operations are the responsibility of the `FacePreprocessor` class.

The method `Preprocess()` returns the cropped, preprocessed and scaled image.
It throws a `NoFaceFoundException` if no face was found.

The method first converts the input image to grayscale if it is not already in that form.
After that histogram equalization is performed.<br>
At that point face detection is performed with the following parameters: only the largest face is returned and the face must not be smaller than the ⅕ of the input image.
Both of these parameters serve as an optimization since they reduce the work the Haar classifier needs to do.<br>
After a face is detected, the algorithm tries to rotate the face.
The angle is determined by locating the eyes on the face.
If the eyes are found and their angle is lower than 20° then the face is rotated.
Not the whole image is rotated, only the region that contains the face.
Since the cropping after the rotation would mean black pixels, a larger region is rotated and then cropped.
That way a little more pixels are processed, but not nearly as much as the whole image.
A border must be added in case the rotated region contains pixels that are not part of the image (e.g. a face near one of the borders).<br>
After the rotation, the processed image is scaled to 384x384 pixels.
Since the detected faces rarely have the aspect ratio of 1:1, a border must be added before the image is scaled.

An instance of the `FacePreprocessor` class is intended to process only one image, so a new instance must be created for each video frame.
Since the class uses multiple `CascadeClassifier`s it is best to create these instances using the `FacePreprocessorFactory` factory class.