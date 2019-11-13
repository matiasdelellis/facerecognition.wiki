# This document shows the operation of the application for the user.

## Main view
In the user settings there is a 'Face Recognition' panel where first of all each user must enable the analysis.

![Main view with analysis disabled](https://user-images.githubusercontent.com/733715/58920134-38dc6700-8707-11e9-9c9a-6abcd596f561.png)

Once enabled, you will progressively see the discovery of your friends, and you can assign them names.
![imagen](https://user-images.githubusercontent.com/733715/58920240-95d81d00-8707-11e9-8efb-cd18b7147f42.png)

### Note:
 * Clicking on the pencil that is next to the name you can assign new name
 * Clicking on the face thumbnails, you will open the complete image.

## File manager
In the file application the user can search by typing your friend's name, and it will show the photos in which this person appears.

![File manager search by name](https://user-images.githubusercontent.com/733715/58920458-ad63d580-8708-11e9-878c-69cad0d9c4b8.png)

### Note:
 * Clicking on the thumbnails, you will open the complete image.

In the side panel of the file application, a 'Persons' tab is added where you can see a list of your friends in the photo, and rename them..
![File manager detail pane](https://user-images.githubusercontent.com/733715/58920409-6aa1fd80-8708-11e9-955d-dd993654be21.png)

### Note:
 * Clicking on the 3-point icon that is next to the name will show you the option to rename this person.

## Ignoring specific folders

If you want to ignore specific folders, so that images in those folders are not being processed (not being analyzed for faces), put empty file named .nomedia in root folder that you want ignored. As soon as you put it and you run next analysis, FaceRecognition app will wipe any faces found in that folder and all subfolders of that folder and run clustering again. This will affect all images in root folder and all subfolders of root folder. If/when you want to start processing images from these folder again, simply remove file .nomedia file - all images will be reprocessed again on next analysis

Unfortunately, you cannot skip/ignore individual images, we support only ignoring folders.