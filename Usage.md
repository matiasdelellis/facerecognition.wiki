# Basic use for the user

## Main view
In the user settings there is a 'Face Recognition' panel where first of all each user must enable the analysis.

![Enable Face recognition](https://user-images.githubusercontent.com/733715/145901767-8b19c157-1d0e-4e7f-b5ab-41e0967d28b7.png)

Once enabled, you will progressively see the discovery of your friends, and you can assign them names.

![Assigning names](https://user-images.githubusercontent.com/733715/145904899-de95212f-0829-4f79-a8a5-08be42aa6d2f.png)

...and you can finally see all your loved ones.

![Persons View](https://user-images.githubusercontent.com/733715/145901872-40f9e38a-6a33-48b1-ab4e-e93633b1d38a.png)

By clicking on any of them, you will see all the photos in which it appears.

![Person photos..](https://user-images.githubusercontent.com/733715/145901976-630403c9-0bcf-4630-a0bf-9bf7c54871db.png)

### Note:
 * Clicking on the pencil you can assign a new name.
 * Clicking on the cross person icon, you can hide this person.
 * Clicking on the file thumbnails, you will open the complete image.

## File manager
In the file application (and also in the photo application) a Persons tab is added, where you will find your friends in each photo. You can rename them, see all the photos of each one, or correct when a person has the wrong name.

![Photo sidebar](https://user-images.githubusercontent.com/733715/145903491-32bee6a9-fe52-41a6-a7af-f98cee241f9b.png)

## Ignoring specific folders

If you want to ignore specific folders, you can also disable the analysis with the same tab.

![Disable Folder](https://user-images.githubusercontent.com/733715/145903893-797f79df-5ae8-41ee-9b2a-90e0c2162bf4.png)

The application also respects the standard files `.nomedia` or `.noimage` in each folder that you want ignored. As soon as you put it and you run next analysis, FaceRecognition app will wipe any faces found in that folder and all subfolders of that folder and run clustering again. This will affect all images in root folder and all subfolders of root folder. If/when you want to start processing images from these folder again, simply remove that file and all images will be reprocessed again on next analysis

Unfortunately, you cannot skip/ignore individual images, we support only ignoring folders.