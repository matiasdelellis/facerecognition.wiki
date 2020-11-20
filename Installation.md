OK, once you are sure you have all needed [[requirements|Requirements and Limitations]], this is how you can install FaceRecognition app. In general, you will need to install [PDlib](https://github.com/goodspb/pdlib) library (this is PHP wrapper for DLib) and FaceRecognition app (this app).

# Easy way

Ideally, you will want to use precompiled libraries. We prepared PDLib PHP library for some systems. If you have one, proceed. If you don't have it, take a look how to compile it yourself below. So, you will need to add this repo to your sources and to install it:

Note that these packages only work with the php versions that officially accompany these distributions. If you use any external repository to have updated versions of php, you will not be able to use these packages and you must compile PDLib on your own. See [Relative eassily](#relatively-easily)

## Ubuntu Bionic
```bash
echo "deb https://repo.delellis.com.ar bionic bionic" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install php7.0-pdlib
```
**Note:** You may notice that Bionic uses php 7.2 and this package is called 7.0. The package is built correctly against php 7.2, but has an wrong name. Just use the instructions as is, which is correct.

## Ubuntu Focal
```bash
echo "deb https://repo.delellis.com.ar focal focal" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install php7.4-pdlib
```

## Debian Buster
```bash
echo "deb https://repo.delellis.com.ar buster buster" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install php7.3-pdlib
```

## Debian Bullseye
```bash
echo "deb https://repo.delellis.com.ar bullseye bullseye" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install php7.4-pdlib
```

## Fedora 28 onwards.
```bash
dnf copr enable matias/dlib
dnf install pdlib
```

# Relatively easily

Nextcloud increased the [PHP requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html#server) leaving out very popular distributions. Since there are still people who use third party repository to get updated versions of PHP, at least we keep the Dlib packages updated and only having to [compile PDlib](https://github.com/matiasdelellis/facerecognition/wiki/Installation#install-pdlib).

### Ubuntu Xenial
```bash
echo "deb https://repo.delellis.com.ar xenial xenial" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install libdlib-dev
```

### Debian stretch
```bash
echo "deb https://repo.delellis.com.ar stretch stretch" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install libdlib-dev
```

**NOTE:** You can use real test of these components using the following [tool](https://github.com/matiasdelellis/pdlib-min-test-suite). If this test passes correctly, you can continue with the installation of the application knowing that you really meet the requirements.

Once you did that, you can install FaceRecognition app from [Nextcloud app store](https://apps.nextcloud.com/).
> (It is not possible yet. Try [manual way](https://github.com/matiasdelellis/facerecognition/wiki/Installation#install-facerecognition-app).

Head over to [[Usage]] to see where to start from there!

# Docker way

We are aware that many users use Docker for their Nextcloud instances. We try to document some examples to help you quickly get started with Facerecognition using Docker.

See our docker documentation [here](https://github.com/matiasdelellis/pdlib/wiki/Docker):

# Hard way

## Install DLib

First you need to install [DLib](http://dlib.net/) library. You can follow procedure for your system, but here is quick overview if you are in hurry (taken from [here](https://github.com/goodspb/pdlib)). First, you need to have decent system, with:
* support for C++11,
* libx11-dev (on Ubuntu, install it with `sudo apt-get install libx11-dev`)
* BLAS library (If no BLAS library is found, DLib's built-in BLAS will be used. However, if you install an optimized BLAS such as OpenBLAS or the Intel MKL your code will run faster. On Ubuntu you can install OpenBLAS by executing `sudo apt-get install libopenblas-dev liblapack-dev`)

After that, remember to install DLib as **shared** library:
```bash
git clone https://github.com/davisking/dlib.git
cd dlib/dlib
mkdir build
cd build
cmake -DBUILD_SHARED_LIBS=ON ..
make
sudo make install
```

## Install PDLib

You will have to have PHP dev libraries. On Ubuntu, they can be obtained with `sudo apt-get install php7.x-dev`.

Installing PDLib boils down to:
```bash
git clone https://github.com/goodspb/pdlib.git
cd pdlib
phpize
./configure
make
sudo make install
```

Now you need to configure your PHP installation to know for pdlib. Edit your php.ini and append content below to it:
```
[pdlib]
extension="pdlib.so"
```

Note that you can have 2 php.ini files, one for FPM, one for CLI. You need to change both of them! On Ubuntu, you can generally find them in `/etc/php/7.x/cli/php.ini` and `/etc/php/7.x/fpm/php.ini`.

If everything is working, you will see one line after you execute this:
```bash
$ php -m | grep pdlib
pdlib
```

**NOTE:** You can use real test of these components using the following [tool](https://github.com/matiasdelellis/pdlib-min-test-suite). If this test passes correctly, you can continue with the installation of the application knowing that you really meet the requirements.

## Install FaceRecognition app

In general, there is no need to install FaceRecognition from source, please use [Nextcloud app store](https://apps.nextcloud.com/apps/facerecognition). This is needed only if you want to change source code and to contribute (in which case - big welcome!:smile:). Here is how you can install it on Ubuntu:

```bash
sudo apt-get install git-core composer
cd nextcloud/apps/   # or whatever your path to Nextcloud is
git clone https://github.com/matiasdelellis/facerecognition.git
cd facerecognition/
make
```

After installing the application and enable it, you must install the models. Within the Nextcloud folder, you must execute the following command with your HTTP user:

```bash
cd nextcloud/  # or whatever your path to Nextcloud is
sudo -u www-data php occ app:enable facerecognition # or ./occ app:enable facerecognition
sudo -u www-data php occ face:setup -m MODEL_ID # or ./occ face:setup -m MODEL_ID
```

If you have it manually installed and want to update to latest from master:
```bash
cd nextcloud/apps/facerecognition/
git pull
make
```

Congratulations, you should now have complete FaceRecognition set up!

Again, head over to [[Usage]] to see where to start from there.