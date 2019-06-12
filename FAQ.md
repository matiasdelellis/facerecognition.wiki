# Frequently asked questions (FAQ)

**Q:** The process stops with a message: `Out of memory: Kill process 2059 (php) score 961 or sacrifice child`

**A:** This message indicates that your system ran out of free RAM memory, and the kernel decided he should stop this process to continue functioning properly.

The memory is shared between this application, and any process that is running in the system. This may be a temporary problem if your system has a high load temporarily, and in which case, you can ignore it and the process will continue in the next execution. If it's a recurring problem, you may have to adjust your [PHP settings](http://php.net/manual/en/ini.core.php#ini.memory-limit), or expand your system's memory.

If you can not improve this, or release unnecessary processes from the system, you probably should not use this application

See [[Performance analysis of DLib’s CNN face detection]] to better understand the use of memory.

***

**Q:** Process stops with a message: `Error PHP imagecreatefromjpeg(): gd-jpeg: JPEG library reports unrecoverable error`

**A**: This is knows issue in libgd library. It can be solved by upgrading it to version >=2.2. If you are on Debian-based system, try:

    sudo apt-get --only-upgrade install libgd3

For reference, here is our [internal issue on this](https://github.com/matiasdelellis/facerecognition/issues/149), and here is [libgd fix](https://github.com/libgd/libgd/pull/346).
