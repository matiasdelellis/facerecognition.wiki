# Batched face clustering

The Face Clustering task is done by default in a single run with all of the user's faces. The time of this task seems to increase exponentially depending on the number of faces to be grouped, which is not feasible if the user has many images.

![imagen](https://github.com/matiasdelellis/facerecognition/assets/733715/cd7f96c4-ff06-476e-952a-c7bcf662740f)

In order to improve this behavior, Batched clustering was implemented in Face Recognition v0.9.51. It is still done with all the user's faces, but it is done by dividing all the faces into several batches to improve the times involved.


![imagen](https://github.com/matiasdelellis/facerecognition/assets/733715/6c07a29b-dc20-4fb0-b79f-e5b93b060ec9)

![imagen](https://github.com/matiasdelellis/facerecognition/assets/733715/fa954158-2e23-40f7-80fd-3d98947923a7)

# Setting
This is an advanced setting and therefore is not found in the administrator panel. To configure it, you must use the nextcloud occ command.

`$ occ config:app:set facerecognition clustering_batch_size --value='1000' --type=integer`