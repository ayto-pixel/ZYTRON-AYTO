# 🚀 ZYTRON - Free Fire Max Aimbot & ESP Hack Source Code

> **Official Release & Documentation**  
> Complete Android Native Cheat Source Code featuring Floating Overlay Menu, ESP, Aimbot, and Online PHP Web Authentication.

---

## 👑 Credits & Authors

- **Developers**: Power Cheats & Titoo
- **Developer Telegram**: [@heyIamtitoo](https://t.me/heyIamtitoo)
- **Owner Telegram**: [@Powercheatsowner](https://t.me/Powercheatsowner)
- **Official Telegram Channel**: [Power Cheat Official](https://t.me/PowerCheatsofficial)
- **Source Leak & Support Group**: [FF Code Community](https://t.me/ffcodecommunity)

---

## 📌 Project Overview

This repository contains the complete source code for **Free Fire Max Aimbot & ESP Cheat App**.  
It includes:
- **Android App (Java)**: Floating Window UI (Overlay), Web Login Activity, Permission Handlers.
- **Native C++ Engine (`jni`)**: High-performance Memory ESP Engine, Vector Mathematics, and Floating Menu Renderer (`libHexblades.so`).
- **Root Daemon (`dadtitoo`)**: High-speed memory reader running via Root privileges (`libsu`).
- **PHP Web Backend (`Connect.php`)**: License Key authentication and User Panel API.

---

## 🛠️ Step-by-Step Customization & Setup Guide

### 1. 🏷️ Changing Project & Package Name
To rebrand the project to your own custom name:
1. **App Name**:
   - File: `app/src/main/res/values/strings.xml`
   - Edit: `<string name="app_name">YourAppName</string>`
2. **Java Package Name**:
   - Update `namespace 'com.titoo.dad'` in `app/build.gradle`.
   - Update package declarations in `app/src/main/java/com/titoo/dad/` files.
3. **Native C++ Module Name**:
   - File: `app/src/main/jni/Android.mk`
   - Change `LOCAL_MODULE := Hexblades` to `LOCAL_MODULE := YourNativeLibName`.
   - Update `System.loadLibrary("YourNativeLibName");` in `MainActivity.java`.

---

### 2. 🌐 Setting Up Web Login Authentication (PHP Backend)

1. **Upload Backend API**:
   - Upload the included `Connect.php` file to your web server (e.g., `https://yourdomain.com/connect`).
2. **Update App Auth URL**:
   - File: `app/src/main/java/com/titoo/dad/MainActivity.java`
   - Locate line 51:
     ```java
     private static final String AUTH_URL = "https://yourdomin/connect";
     ```
   - Replace `"https://yourdomin/connect"` with your actual web server URL.

---

### 3. 🖼️ Changing Menu Logo & Floating Icon (Base64)

To change the floating menu icon logo:
- File: `app/src/main/java/com/titoo/dad/ImageBase64.java`  
  *OR*  
- File: `app/src/main/jni/src/Widgets/Images.h`
- Convert your custom PNG icon to **Base64 String** and replace the existing string data.

---

### 4. ⚙️ Building the APK

To clean and compile the project using Gradle:

```bash
# Clean project build cache
gradlew.bat clean

# Compile Debug APK
gradlew.bat assembleDebug
```

Output APK will be located at:
`app/build/outputs/apk/debug/app-debug.apk`

---

## 📜 License & Usage Notice

```text
/*
 * ============================================================
 *  Made by Power Cheats & Titoo | Date: 6/6/2026
 *  All credits belongs to Power Cheats and Titoo
 *  For any kind of software development job, cheat, website
 *  or panel development — contact Titoo: @heyIamtitoo
 *  Telegram: https://t.me/Powercheatsowner
 *  Official Channel: https://t.me/PowerCheatsofficial
 *
 *  More Src Leak Support for https://t.me/ffcodecommunity
 * ============================================================
 */
```
