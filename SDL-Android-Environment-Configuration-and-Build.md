# Environment Configuration
## Prerequisite
**Demo OS:**<br>
If your OS is different, please download relative tools match your OS, in this wiki:<br>
Ubuntu 14.04 x86_64<br>
**Packages:**<br>
Please download and install these packages if your system not installed:
```
$sudo apt-get install doxygen mscgen lmodern
$sudo apt-get install python
$sudo apt-get install gcc
$sudo apt-get install g++
$sudo apt-get install cmake
```

## Android NDK:
Download and extract [Android NDK](http://developer.android.com/ndk/downloads/index.html)<br>
**Note:**<br> 
making sure to download the correct version for your development platform.<br>
You must agree the Android Software Development Kit License before downloading.<br>

After expand the archive in the folder where you want to install(e.g.:/home/ndk/), install [standalone toolchain](http://developer.android.com/ndk/guides/standalone_toolchain.html) so that you can use the toolchains with Android NDK independently:

The table below specifies the API Level supported by each version of the Android platform

Platform Version | Android 6.0 | Android 5.1 | Android 5.0 | Android 4.4 | Android 4.3 | Android 4.2, 4.2.2 | Android 4.1, 4.1.1 
---------------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------------ | --------
API Level | 23 | 22 | 21 | 19 | 18 | 17 | 16

Platform Version | Android 4.0.3, 4.0.4 | Android 4.0, 4.0.1, 4.0.2 | Android 3.2 | Android 3.1.x | Android 3.0.x | Android 2.3.4, 2.3.3 | Android 2.3.2, 2.3.1, 2.3
---------------- | ----------- | ----------- | ----------- | ----------- | ----------- | ------------------ | ------
API Level |  15 | 14 | 13 | 12 | 11 | 10 | 9
``` 
$pwd
/home/ndk/android-ndk-r11c
$cd build/tools
$sudo ./make-standalone-toolchain.sh --platform=android-18 --ndk-dir=/home/ndk/android-ndk-r11c --install-dir=/opt/android-18-toolchain --toolchian=arm-linux-androideabi-4.9

```
Export environment variable identifying the path to the NDK build and cross-compiler
```
$export PATH=$PATH:/home/ndk/android-ndk-r11c
$export PATH=$PATH:/opt/android-18-toolchain/bin
```

# Android sdl build

**step_1:**<br> 
&nbsp;&nbsp;Clone the hmi_sdl_android code:
```
$git clone https://github.com/APCVSRepo/hmi_sdl_android.git
$cd hmi_sdl_anroid
```
**step_2:**<br> 
&nbsp;&nbsp;Create a new directory
```
$sudo mkdir android_SDL_build
$cd android_SDL_build
```
**step_3:**<br> 
&nbsp;&nbsp;Enter this directory, run:
```
$cmake -DSYSTEM_NAME="Android" -DCMAKE_BUILD_TYPE="Release" -DCOMPILER_PATH="opt/android-18-toolchain" 
-DBUILD_TARGET_LIBRARY=ON ../sdl_core
``` 
&nbsp;&nbsp;_COMPILER_PATH_ should be the NDK root directory which we have configured in above setting.<br>
&nbsp;&nbsp;During this step running, you will notice a display remind information: "current build system is Android"<br>
**step_4:**<br>
&nbsp;&nbsp;Waiting until step_3 is finished<br> 
&nbsp;&nbsp;Run ```make``` command<br>
**step_5:**<br> 
&nbsp;&nbsp;Waiting until step_4 is finished<br>
&nbsp;&nbsp;Run command ```make install```, after finishing this step, will generate a bin directory in current directory<br>
**step_6:**<br>
&nbsp;&nbsp;Check the dynamic library file **libsmartDeviceLinkCore.so** is generated in directory ./bin<br>
&nbsp;&nbsp;Copy the file libsmartDeviceLinkCore.so to hmi_sdk directory ../hmi_sdk/hmi_sdk/Library/android/sdl, copy other files under ./bin directory to hmi_sdk directory ../hmi_sdk/hmi_sdk/Library/android/sdl/config/.<br>
```
$cp ./bin/libsmartDeviceLinkCore.so ../hmi_sdk/hmi_sdk/Library/android/sdl
$find ./ -type f -not -iname "libsmartDeviceLinkCore.so" -exec cp {} ../hmi_sdk/hmi_sdk/Library/android/sdl/config/ \;
```