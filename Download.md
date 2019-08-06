**For Windows** you additionally need to download ffmpeg from [Zeranoe](http://ffmpeg.zeranoe.com/builds/) *(32-bit Builds (Static))* and extract `ffmpeg.exe` into the same directory as `slowmoUI.exe`.

**On Linux,** if slowmoVideo crashes in a file dialog with an error message like `QSpiAccessible::accessibleEvent not handled`, removing `qt-at-spi` should fix the problem.

###  Mac OS X 
To build a native OSX version, take a look at [README.osx](https://github.com/slowmoVideo/slowmoVideo/blob/master/README.osx.md) for more detailed instruction

###  Requirements 
In a nutshell:
* Linux or Windows or OS X
* Any GPU for better results

slowmoVideo runs on Linux and on Windows. It comes with two algorithms for calculating the Optical Flow, a CPU based one from OpenCV and a GPU based one from GPU-KLT+FLOW.

The GPU flow program (optional) is called `flowBuilder` and usually produces evidently better results. Is not yet available for Windows nor recent Linux.

##  Compiling 
*The following instructions are only important for you if you want to develop slowmoVideo or if there is no package for your distribution.*

First you may have to resolve some dependencies. CMake will most likely inform you about missing packages as well, just in case some are missing here.
* slowmoVideo requires ffmpeg or libav, the Qt4 or Qt5 libraries, and OpenCV 2.x.
* Additionally for compiling you need cmake, g++, and git.




####  Installing the required packages … 
Some distribution specific installation instructions:


####  Debian/Ubuntu
for _sufficiently recent_ Debian or Ubuntu flavors (Debian/Jessie, Ubuntu 15.04 or newer), you may
install the build dependencies with

    apt-get install git build-essential cmake libavformat-dev libopencv-dev \
                    qtbase5-dev qtscript5-dev freeglut3-dev libglew-dev

For Ubuntu 14.04 follow these build instructions:

    sudo apt-get install build-essential cmake git libavformat-dev libavcodec-dev libswscale-dev libqt4-dev freeglut3-dev libglew-dev libsdl1.2-dev libjpeg-dev libopencv-video-dev libopencv-highgui-dev libopencv-dev libqt5webkit5-dev qttools5-dev qtdeclarative5-dev qtdeclarative5-dev-tools qtquick1-5-dev qtscript5-dev
    sudo add-apt-repository ppa:kirillshkrogalev/ffmpeg-next
    sudo apt-get update
    sudo apt-get install ffmpeg
    git clone git://github.com/slowmoVideo/slowmoVideo.git
    cd slowmoVideo/
    mkdir build
    cd build/
    cmake -DENABLE_TESTS=FALSE ../src
    make
    sudo make install


####  Fedora 
For ffmpeg you may need to add the rpmfusion repository first, as explained [here](http://rpmfusion.org/Configuration/).

    yum install cmake ffmpeg ffmpeg-devel git qt4-devel gcc-c++ glew-devel glut-devel SDL-devel libpng-devel libjpeg-devel opencv-devel

####  openSUSE 
As with Fedora, an additional repository is required for ffmpeg, [Packman](http://en.opensuse.org/Additional_package_repositories#Packman)

    zypper in cmake ffmpeg libffmpeg-devel git libqt4-devel gcc-c++ glew-devel freeglut-devel libSDL-devel opencv-devel


####  … and compiling slowmoVideo 
You can get the source code by either downloading the .bz2 archive, or by using git — latter is the recommended way as you can easily update the sources. Git works as follows:

    git clone git://github.com/slowmoVideo/slowmoVideo.git
    cd slowmoVideo
    git pull # *Run this whenever you want to update to the latest source code version*

Now slomoVideo needs to be compiled and installed. (Note: This has changed recently, and flowBuilder does not need to be compiled separately anymore.)

    mkdir build 
    cd build
    cmake ../src
    make -j3
    sudo make install

If you want to install slowmoVideo to a different directory (e.g. your home directory) so you don’t need root rights, run cmake as below instead. By default, slowmoVideo is installed to `/usr/local/bin/`.

    cmake ../src -DCMAKE_INSTALL_PREFIX=*/home/archibald/slowmoVideo*

If all of this worked, you should be able to run `slowmoUI`.

##### Debian package
Some Debian/Ubuntu/Mint users might be interested in building a DEB package for slowmoVideo, instead of just directly compiling the sources; software installed this way is known to the package manager, which will care not to break library dependencies on regular system updates, or at least prompt you explicitly to remove such a package when it gets into the way of an more important update.

We provide a Debian package definition on a separate git branch named `debian`

    git checkout debian
    dpkg-checkbuilddeps
    dpkg-buildpackage -b -r fakeroot


# Gentoo

On Gentoo, an ebuild is available:

```
layman --add and3k-sunrise
emerge slowmovideo
```
