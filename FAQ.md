# Frequently asked questions (FAQ)

### Q: Do I need to have GPU?

**A:** GPU is absolutely **not** required, but it will dramatically speed up analysis (50x-100x!). We suggest you start first without it and see if you need it. Also, getting GPU to work is not straightforward, you will need to recompile DLib yourself (with CUDA libraries installed on your system) to take advantage of GPU processing. Head over to [Installation (Hard way)](https://github.com/matiasdelellis/facerecognition/wiki/Installation#hard-way) to read more how to install all dependencies yourself. This [SO question](https://stackoverflow.com/questions/49841147/why-i-get-dlib-isnt-going-to-use-cuda-when-i-compile-dlib-python-interface) be good starting resource if you are struggling getting DLib with CUDA (ignore Python parts, you don't need that).

***

### Q: Facerecognition ignore shared files, external storage, or group folders.

**A:** By default, these file types are ignored. There is a lot of discussion about whether we should analyse the images of other users, but the fundamental reason for disabling this option by default is performance. In order to analyse these images we must obtain a local copy of each file, consuming a large bandwidth. See our documentation about [advanced settings](https://github.com/matiasdelellis/facerecognition/wiki/Settings#hidden-settings) to enable it.

***

### Q: How much memory do I need to run this app? 

**A:** If you run with GPU (see previous question), doesn't really matter. In this case, 1-2GB should be enough.

If you are not leveraging GPU, 2GB is minimum, and 4GB is preferred. Note that the use of RAM memory for PHP application is limited to the [PHP configuration](http://php.net/manual/en/ini.core.php#ini.sect.resource-limits). Make sure you change values for both CLI and FPM configurations!

Without 2GB, app will refuse to run, because face detection is requiring this memory. If you have above 4GB, only 4GB will be used (we [noticed](https://github.com/matiasdelellis/facerecognition/wiki/Performance-analysis-of-DLib%E2%80%99s-CNN-face-detection) there is very little improvement going above this amount of memory). Anything between 2GB and 4GB is OK and you might get more faces detected the more memory you have (as we dynamically resize image based on available memory).

Check out [Hardware requirements](https://github.com/matiasdelellis/facerecognition/wiki/Requirements-and-Limitations#hardware-requirements) for more details.

***

### Q: I have some folders in which are images that I don't want to be analyzed, I want them ignored and skipped.

**A:** If you have cases like this, put empty file named `.nomedia` in root folder that you want ignored. As soon as you put it and you run next analysis, FaceRecognition app will wipe any faces found in that folder and all subfolders of that folder and run clustering again. This will affect all images in this and all subfolders of it. If/when you remove file `.nomedia` from there - all images will be reprocessed again on next analysis. Unfortunately, you cannot skip/ignore individual images, we support only ignoring folders.

***
### Q: The process ignore some images with a message: image will be skipped because it is too small

**A:** To avoid analyzing some images unnecessarily, for example audio covers, logos or in general small low-quality images, images with a side smaller than 500px are ignored by default. You can avoid it by changing the settings. See [Settings](https://github.com/matiasdelellis/facerecognition/wiki/Settings#hidden-settings)

***

### Q: The process stops with a message: `Out of memory: Kill process 2059 (php) score 961 or sacrifice child`

**A:** This message indicates that your system ran out of free RAM memory, and the kernel decided he should stop this process to continue functioning properly.

The memory is shared between this application, and any process that is running in the system. This may be a temporary problem if your system has a high load temporarily, and in which case, you can ignore it and the process will continue in the next execution. If it's a recurring problem, you may have to adjust your [PHP settings](http://php.net/manual/en/ini.core.php#ini.memory-limit), or expand your system's memory.

If you can not improve this, or release unnecessary processes from the system, you probably should not use this application

See [[Performance analysis of DLib’s CNN face detection]] to better understand the use of memory.

***

### Q: Process stops with a message: `Error PHP imagecreatefromjpeg(): gd-jpeg: JPEG library reports unrecoverable error`

**A**: This is knows issue in libgd library. It can be solved by upgrading it to version >=2.2. If you are on Debian-based system, try:

    sudo apt-get --only-upgrade install libgd3

For reference, here is our [internal issue on this](https://github.com/matiasdelellis/facerecognition/issues/149), and here is [libgd fix](https://github.com/libgd/libgd/pull/346).

***

### Q: APT gpg key expired

**A**: The certificate by which the debian repository packages are signed expires after two years. You must download and update the gpg key again.

    wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
    sudo apt update
