# eSpeak NG Native Shared Libraries for Android

This repository provides precompiled **eSpeak NG native shared libraries (`.so`)**, required headers, and data files for Android projects.

These files allow Android applications to integrate **eSpeak NG Text-to-Speech** functionality.

## 📦 Native Shared Libraries

- `libespeak-ng.so`
- `libc++_shared.so`

Place the libraries inside:

```
app/src/main/jniLibs/<ABI>/
```

Example:

```
app/src/main/jniLibs/arm64-v8a/libespeak-ng.so
```

Ensure ABI compatibility with your target devices (`armeabi-v7a`, `arm64-v8a`, etc.).


## 📦 eSpeak NG Data Files

- `espeak-ng-data/`

Contains all required runtime voice and configuration data.

These files should be included in your application assets or accessible storage location.

## 📦 eSpeak Library API Headers

- `speak_lib.h`
- `espeak_ng.h`
- `encoding.h`

Required when integrating via **JNI / Android NDK**.

## 🔗 Original eSpeak NG Project

This repository distributes binaries derived from the official **eSpeak NG** project:

https://github.com/espeak-ng/espeak-ng

Please refer to the original project for:

- Source code
- Documentation
- Updates
- Licensing details

## 📜 License Information

**eSpeak NG Text-to-Speech** is released under the  
**GNU General Public License v3 (GPL v3) or later**.

Because this repository distributes compiled eSpeak NG binaries,  
applications using these files must comply with the GPL license terms.

License details:

https://www.gnu.org/licenses/gpl-3.0.html

### Additional Licensing Notes

The `getopt.c` compatibility implementation for Windows is derived from  
the **NetBSD `getopt_long` implementation**, licensed under a  
**2-clause BSD license**.

## ⚠️ Trademark Notice

Android is a trademark of Google LLC.


## 📱 Our Text to Speech Application

**Text to Speech – TTS Offline**

Download from Play Store:  
https://play.google.com/store/apps/details?id=com.ideastocode.texttospeech&pcampaignid=web_share

Download from App Store:  
https://apps.apple.com/us/app/text-to-speech-tts-offline/id6759808824

> Note: This application does **not** use eSpeak NG.  

