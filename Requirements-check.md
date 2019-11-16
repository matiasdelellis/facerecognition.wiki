### Requirements check

We understand that the complexity of this application is in its dependencies. On this page we will try to summarize some basic checks, to know if you meet the basic requirement.

### dlib:

**Make sure it is installed**

```
$ pkg-config --cflags dlib-1 
-I/usr/include/libpng16
```

**Test dlib**

We suggest to test the installation of dlib using its python examples.
 * https://github.com/davisking/dlib/blob/master/python_examples/face_clustering.py

```
[facerecognition]$ wget https://raw.githubusercontent.com/davisking/dlib/master/python_examples/face_clustering.py
[facerecognition]$ mkdir output
[matias@nube facerecognition]$ python3 face_clustering.py vendor/models/1/shape_predictor_5_face_landmarks.dat vendor/models/1/dlib_face_recognition_resnet_model_v1.dat tests/assets/ output
Processing file: tests/assets/black.jpg
Number of faces detected: 0
Processing file: tests/assets/lenna.jpg
Number of faces detected: 1
Number of clusters: 1
Biggest cluster id number: 0
Number of faces in biggest cluster: 1
Indices of images in the biggest cluster: [0]
Saving faces in largest cluster to output folder...
[facerecognition]$ ls output/
face_0.jpg
```
Hopefully, if the installation of dlib is correct you would not have any errors, and you would get a face in this directory.

### pdlib: PHP binding of dlib

**Make sure it is installed**

```
[facerecognition]$ php -m | grep pdlib
pdlib
```

If it returns `pdlib` the module is installed and loaded correctly.

**Test pdlib**
