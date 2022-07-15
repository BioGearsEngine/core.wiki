Cross compilation of Native C++ Libraries is an intermediate to expert skill that requires knowledge of the workings of compilers, linker, and system tool-chains in general. Android is a multi platform OS that can be deployed on over 5 processor architectures which further complicates the generation of documentation on how to generate Android builds.  This documentation focuses on the generation of aarch64 builds fro targeting the majority of Android Mobile Phones. Targeting this platform requires familiarity with the Android Native Development Kit (NDK) and integration in to an APK requires familiarity of the Android Software Development Kit (SDK).  Incorporating Bio Gears in to your own Android project is outside of scope of this documentation and we refer you to the following resources for learning how to make Android projects before attempting incorporation of a large project like BioGears in to your own project.  

1.  [Android NDK EXAMPLES](https://github.com/android/ndk-samples)
2.  [Android Application Development](https://developer.android.com/training/basics/firstapp)

Instead this documentation focuses on the creation of Architecture appropriate binaries for libBioGears and its dependencies using the toolchain and compilers provided by the Android NDK.  This documentation will call out specific versions of the Android NDK that were tested against the instructions. While other versions of the NDK should be able to compile BioGears for Android correctly, they are untested and may require additional instructional as compiler versions and header storage with in the NDK change over time. Additionally, methods of using CMake with the NDK are improving with each release and may be different then the NDKs referenced in these instructions. That said the NDK versions referenced in these instructions should provide compatible binaries for all Android phones up to 2022.

**Warning**: _This documentation is intended for those failure with concepts of C++ and Mobile development. It assumes you are capable of setting up your own build environments and makes assumptions about your ability to manage your personal environment variables.  This documentation is open source and does accept contributions to improve clarity_

## Requirements 

* Android NDK - android-ndk-r17c - Last GCC Release / Last gnustl release - June 2018
* Android SDK - API Level 29 / 30 - 2019


## Meta Build Scripts

[CMakeLists.txt](https://github.com/BioGearsEngine/core/files/9123020/CMakeLists.txt)

For this documentation I will be referring to the BioGears MetaBuild CMakeLists.txt. The purpose of this file is to simplify gathering of all the required third party libraries needed to make a cross compilation.  The script is attached to this documentation

### Example Use

```shell
 cmake -G \"Unix Makefiles\"" +
						" -B " + config.build_path +
						" -S " + ThirdpartySourceDir +
						" -D CMAKE_BUILD_TYPE=Release" +
						" -D CMAKE_MAKE_PROGRAM=" + cmake_make_program +
						" -D CMAKE_TOOLCHAIN_FILE=" + android_toolchain_file +
						" -D ANDROID_STL=gnustl_shared" +
						" -D ANDROID_CPP_FEATURES='rtti;exceptions'" +
						" -D ANDROID_ABI=" + ((config.architecture == "armeabi-v7a") ? "armeabi-v7a" : "arm64-v8a") + ((config.architecture == "arm64-v8a") ? "" : " -DANDROID_ARM_NEON=ON") +
						" -D ANDROID_PLATFORM=\"android-24\"" +
						" -D CMAKE_INSTALL_PREFIX=" + config.install_path +
						" -D CMAKE_PREFIX_PATH=" + config.native_path +
						" -D CMAKE_FIND_ROOT_PATH=" + config.install_path +
						" -D CMAKE_BUILD_TYPE=" + ((config.configuration == "rel") ? "Release" : "RelWithDebInfo") +
						" -D XERCES_C_transcoder=icu" +
						" -D BG_META_PLATFORM=" + config.platform +
						" -D BG_META_ARCHITECTURE=" + config.architecture +
						" -D BG_META_CONFIGURATION=" + config.configuration +
						" -D NATIVE_CODE_GENERATOR=\"Visual Studio 15 2017 Win64\""; 
```