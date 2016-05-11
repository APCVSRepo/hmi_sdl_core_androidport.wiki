# Environment Configuration
## Demo OS:
Ubuntu 14.04 x86_64
## Android NDK:
Download and extract [Android NDK](http://developer.android.com/ndk/downloads/index.html)
**Note:**<br> 
making sure to download the correct version for your development platform.<br>
You must agree the Android Software Development Kit License before downloading.<br>

After expand the archive in the folder where you want to install(e.g.:/home/ndk/), install [standalone toolchain](developer.android.com/ndk/guides/standalone_toolchain.html) so that you can use the toolchains with Android NDK independently:
```
$pwd
/home/ndk/android-ndk-r11c
$cd build/tools
$sudo ./make-standalone-toolchain.sh --platform=android-18 --ndk-dir=/home/ndk/android-ndk-r11c --install-dir=/opt/android-18-toolchain --toolchian=arm-linux-androideabi=4.9

```
Export environment variable identifying the path to the NDK build and cross-compiler
```
export PATH=$PATH:/home/ndk/android-ndk-r11c
export PATH=$PATH:/opt/android-18-toolchain/bin
```

## Android SDK:
Download and extract [Android SDK](http://developer.android.com/sdk/index.html)
Export environment variable for use tools and platforms
```
export PATH=$PATH:/home/sdk/android-sdk-linux/tools
export PATH=$PATH:/home/sdk/android-sdk-linux/platforms
```

**Possible Issues:**
Available Android targets empty:
Run ```android``` command to install Android targets in Android SDK Manager<br>
if Android SDK Manager Log shows error: Unknown host dl.google.com:<br>
SDK Manager->Tools->Option<br>
Enter HTTP Proxy Server and HTTP Proxy Port if you are using a proxy to access internet.<br>
Check the box Force https://...sources to be fetched using http://...<br>
SDK Manager->Packages->Reload<br>


## Ant:
Download and install [Apache Ant](https://ant.apache.org/bindownload.cgi) to help building
Export environment variable in order to use ant everywhere
```
export PATH=$PATH:/home/ant/apache-ant-1.9.7/bin
```

## Using the tool installed:
1. Cross-compiler with ndk
Modify the project CMakeListst.txt file in sdl_core, instead variable COMPILER_PATH with NDK_PATH<br> 
set(NDK_PATH "opt/android-18-toolchain")<br>
set(CMAKE_CXX_COMPILER "${NDK_PATH}/bin/arm-linux-androideabi-g++")<br>
set(CMAKE_C_COMPILER "${NDK_PATH}/bin/arm-linux-androideabi-gcc")<br>

----
## **NOT Finished**