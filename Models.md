# Models
We refer simply as a Model to the set of Neural Networks Models trained to detect faces that we use within the application. We currently have 3 models implemented that use the [Dlib Neural Network Models](https://github.com/davisking/dlib-models) pretrained by [Davis King](https://twitter.com/nulhom) (Author of dlib).

## Model 1
This model uses a [CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network) face detector, and another model as [5-point landmarks](https://ibug.doc.ic.ac.uk/resources/facial-point-annotations/) shape predictor that allows aligning the faces to improve its descriptor. Finally use a [Resnet](https://en.wikipedia.org/wiki/Residual_neural_network) model to get the face descriptor that is used to group similar faces.

## Model 2
It uses the same CNN network for face detection, but use a [68-point landmarks](https://ibug.doc.ic.ac.uk/resources/facial-point-annotations/) shape predictor model to align the faces. Having this data, you can infer more information as pose estimation, expressions, drowsiness, or 3D reconstruction. This is outside the objectives of the application, but there is an API to use this information. Finally, it also uses the same resnet to get the descriptors of the faces.

## Model 3

## Comparison
