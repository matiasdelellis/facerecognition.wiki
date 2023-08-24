# Models
We refer simply as a Model to the set of Neural Networks Models trained to detect faces that we use within the application. We currently have 3 models implemented that use the [Dlib Neural Network Models](https://github.com/davisking/dlib-models) pretrained by [Davis King](https://twitter.com/nulhom) (Author of dlib).

## Install Models
You can list and install the models using the command `occ face:setup -m|--model [MODEL_ID]`.

### Model 1
This model uses a [CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network) face detector, and another model as [5-point landmarks](https://ibug.doc.ic.ac.uk/resources/facial-point-annotations/) shape predictor that allows aligning the faces to improve its descriptor. Finally use a [Resnet](https://en.wikipedia.org/wiki/Residual_neural_network) model to get the face descriptor that is used to group similar faces.

#### Requirements:
* [PDlib extension](https://github.com/goodspb/pdlib) installed.
* 1 GB RAM assigned as maximum memory of PHP process. See the documentation about [PHP Memory limit](https://github.com/matiasdelellis/facerecognition/wiki/PHP-memory_limit)

#### Model Files:
* [mmod_human_face_detector.dat](https://github.com/davisking/dlib-models#mmod_human_face_detectordatbz2)
* [shape_predictor_5_face_landmarks.dat](https://github.com/davisking/dlib-models#shape_predictor_5_face_landmarksdatbz2)
* [dlib_face_recognition_resnet_model_v1.dat](https://github.com/davisking/dlib-models#dlib_face_recognition_resnet_model_v1datbz2)

### Model 2 (Discouraged)
It uses the same CNN network for face detection, but use a [68-point landmarks](https://ibug.doc.ic.ac.uk/resources/facial-point-annotations/) shape predictor model to align the faces. Having this data, you can infer more information as pose estimation, expressions, drowsiness, or 3D reconstruction, however, it is outside the objectives of the application, and was discovered that it negatively affects the quality of the clustering of faces (See https://github.com/matiasdelellis/facerecognition/pull/294#issuecomment-657324077). Thus, its use is discouraged unless you specifically want this information. Finally, it also uses the same resnet to get the descriptors of the faces.

#### Requirements:
* [PDlib extension](https://github.com/goodspb/pdlib) installed.
* 1 GB RAM assigned as maximum memory of PHP process. See the documentation about [PHP Memory limit](https://github.com/matiasdelellis/facerecognition/wiki/PHP-memory_limit)

#### Model Files:
* [mmod_human_face_detector.dat](https://github.com/davisking/dlib-models#mmod_human_face_detectordatbz2)
* [shape_predictor_68_face_landmarks.dat](https://github.com/davisking/dlib-models#shape_predictor_68_face_landmarksdatbz2)
* [dlib_face_recognition_resnet_model_v1.dat](https://github.com/davisking/dlib-models#dlib_face_recognition_resnet_model_v1datbz2)

### Model 3
Use a [Histogram of Oriented Gradients](https://en.wikipedia.org/wiki/Histogram_of_oriented_gradients) face detector included internally in dlib, and same landmark predictor and resnet of Model 1. Note that the HOG model was training only with frontal and semi frontal faces, and find only faces with this position, therefore you will find less faces than with CNN models.

#### Requirements:
* [PDlib extension](https://github.com/goodspb/pdlib) installed.
* 128 MB RAM assigned as maximum memory of PHP process. See the documentation about [PHP Memory limit](https://github.com/matiasdelellis/facerecognition/wiki/PHP-memory_limit)

#### Model Files:
* [Buil-In Dlib HoG](https://github.com/davisking/dlib/blob/master/dlib/image_processing/frontal_face_detector.h)
* [shape_predictor_5_face_landmarks.dat](https://github.com/davisking/dlib-models#shape_predictor_5_face_landmarksdatbz2)
* [dlib_face_recognition_resnet_model_v1.dat](https://github.com/davisking/dlib-models#dlib_face_recognition_resnet_model_v1datbz2)

### Model 4
This model extends the model 1, doing a face validation with the Hog detector. Use the model 1 face detector to find as many faces as possible. However, we found that there are some faces that can cause problems, and these are correctly ignored by the HOG detector. Therefore, we go back to looking for faces using the HOG detector of Model 3, to avoid grouping the faces that can cause problems.

#### Requirements:
* [PDlib extension](https://github.com/goodspb/pdlib) installed.
* 1 GB RAM assigned as maximum memory of PHP process. See the documentation about [PHP Memory limit](https://github.com/matiasdelellis/facerecognition/wiki/PHP-memory_limit)
* Model 1 and Model 3 previously installed since they are dependencies.

#### Model Files:
* [mmod_human_face_detector.dat](https://github.com/davisking/dlib-models#mmod_human_face_detectordatbz2)
* [Buil-In Dlib HoG](https://github.com/davisking/dlib/blob/master/dlib/image_processing/frontal_face_detector.h)
* [shape_predictor_5_face_landmarks.dat](https://github.com/davisking/dlib-models#shape_predictor_5_face_landmarksdatbz2)
* [dlib_face_recognition_resnet_model_v1.dat](https://github.com/davisking/dlib-models#dlib_face_recognition_resnet_model_v1datbz2)

## Comparison
For details read the article [Comparative-analysis-of-the-models](https://github.com/matiasdelellis/facerecognition/wiki/Comparative-analysis-of-the-models), but here we reproduce the main conclusions.

Comparation | MODEL 1 (CNN5) | MODEL 2 (CNN68) | MODEL 3 (HOG) | MODEL 4 (CNN5HOG)
-- | -- | -- | -- | --
Faces Detected | Can find faces with very small images. | It uses the same face detector as model 1, therefore it has the same result. | Needs larger images to get the same results. | It uses the same face detector as model 1, therefore it has the same result.
Memory consumption | Memory consumption increases linearly according to the size of the image used. | Memory consumption increases linearly according to the size of the image used. Exactly the same as as Model 1. | Memory consumption is stable at around 100Mb regardless of the image analyzed. | Memory consumption increases linearly according to the size of the image used. Exactly the same as as Model 1.
Processing time | Processing time increases linearly according to the area of the image | It is exactly the same as Model 1 | It is slightly smaller than models 1 and 2 | The model analyzes the image twice, using CNN and complementing it with HOG, therefore it is practically twice as slow,
Clusters quality | High (Can have a few errors on some side faces) | Low (You can have more errors on faces that are not frontal.) | Very High (Only find fairly frontal faces) | Very High (Similar to model 3, but with many more faces)

## Model 5
The model 5, is an external model for the Nextcloud Face Recognition application. It allows to run it on an external machine, which can be faster, and thus free up important resources from the server where you have Nextcloud installed. and it allows you to install our app, without installing the pdlib extension, which can be annoying in some cases.
Theoretically, you can create any model, with any machine learning framework (tensorflow, ONX,et.), but we provide a reference model that implements the same models that we really explained above.

See:
- https://github.com/matiasdelellis/facerecognition-external-model

#### Requirements:
- https://github.com/matiasdelellis/facerecognition-external-model#use