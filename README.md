STEP 1: DOWNLOAD THE APK FILE 

STEP 2 : DECOMPILE THE APK FILE INTO CODE

  step one install JAVA : https://www.java.com/en/download/
  then install APKTOOL:
  As Windows is case-insensitive please adjust case sensitivity for correct operation.
  Download the Windows wrapper script (Right click, Save Link As apktool.bat) - (https://raw.githubusercontent.com/iBotPeaches/Apktool/master/scripts/windows/apktool.bat) 
  Download the latest version of Apktool- ( https://bitbucket.org/iBotPeaches/apktool/downloads )
  Rename downloaded jar to apktool.jar.
  Move both apktool.jar and apktool.bat to your Windows directory. (Usually C://Windows)
  If you do not have access to C://Windows, you can place the two files anywhere and add that directory to your Environment Variables System PATH variable.
  Try running apktool via the command prompt.

# 🔐 Android APK Security Testing Guide

> **⚠️ Disclaimer:** This guide is strictly for **educational purposes** and **authorized security testing** only. Only test apps you own or have explicit permission to test. Unauthorized reverse engineering of commercial apps is illegal and unethical.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Tool Installation (Windows)](#tool-installation-windows)
- [Step 1: Static Analysis](#step-1-static-analysis)
- [Step 2: Smali Code Modification](#step-2-smali-code-modification)
- [Step 3: Recompile & Sign](#step-3-recompile--sign)
- [Step 4: Dynamic Analysis with Frida](#step-4-dynamic-analysis-with-frida)
- [Step 5: Network Traffic Analysis](#step-5-network-traffic-analysis)
- [Pro Tips](#pro-tips)
- [Resources](#resources)

---

## Overview

This repository serves as a step-by-step guide for **ethical hackers**, **security researchers**, and **students** learning Android APK security testing. It covers static analysis, Smali modification, dynamic instrumentation with Frida, and network traffic interception.

---

## Prerequisites

- Windows 10/11 (or WSL2 recommended)
- Python 3.x installed → [python.org](https://python.org)
- Java JDK installed → [adoptium.net](https://adoptium.net)
- Android Studio (for emulator) → [developer.android.com](https://developer.android.com/studio)
- Basic understanding of Java/Android development

---

## Tool Installation (Windows)

### 1. apktool
```bash
# Download apktool.jar and apktool.bat
# Place both in C:\Windows\ or add to system PATH
apktool --version
```
> Download from: https://apktool.ibotpeaches.com

### 2. jadx (GUI recommended for beginners)
```bash
# Download jadx from GitHub
# Run jadx-gui.bat for visual interface
```
> Download from: https://github.com/skylot/jadx/releases

### 3. ADB (Android Debug Bridge)
```bash
# Comes with Android Studio Platform Tools
# Add to PATH so you can use it anywhere
adb version
```

### 4. Frida
```bash
pip install frida-tools
frida --version
```

### 5. Burp Suite (Community Edition - Free)
> Download from: https://portswigger.net/burp/communitydownload

---

## Step 1: Static Analysis

Decompile the APK to readable source code:

```bash
# Using apktool (gives Smali + resources)
apktool d target.apk -o output_folder

# Using jadx (gives readable Java code)
jadx -d output_folder target.apk

# Or use jadx-gui.bat for a visual interface
```

**What to look for:**
- Hardcoded credentials or API keys
- Premium/license check logic (e.g., `isPremium`, `isUnlocked`, `hasLicense`)
- API endpoints and authentication tokens
- Exposed components in `AndroidManifest.xml`

**Search for key strings:**
```bash
grep -r "premium" output_folder/
grep -r "license" output_folder/
grep -r "isPaid" output_folder/
grep -r "unlock" output_folder/
```

---

## Step 2: Smali Code Modification

APKtool decompiles to **Smali** — Android's bytecode language. You can modify logic checks:

**Example: Flipping a boolean check**

Original Smali (blocks premium):
```smali
invoke-virtual {v0}, Lcom/example/app/User;->isPremium()Z
move-result v1
if-eqz v1, :cond_deny   # if NOT premium, deny
```

Modified Smali (always allows):
```smali
invoke-virtual {v0}, Lcom/example/app/User;->isPremium()Z
move-result v1
if-nez v1, :cond_deny   # flip the condition
```

> **Tip:** Use VS Code to edit `.smali` files with syntax highlighting.

---

## Step 3: Recompile & Sign

After modifying Smali files, recompile and sign the APK:

### Recompile
```bash
apktool b output_folder -o modded.apk
```

### Generate a Keystore
```bash
keytool -genkey -v -keystore my.keystore -alias myalias -keyalg RSA -keysize 2048 -validity 10000
```

### Sign the APK
```bash
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my.keystore modded.apk myalias
```

### Verify
```bash
jarsigner -verify -verbose modded.apk
```

### Install on Device/Emulator
```bash
adb install modded.apk
```

---

## Step 4: Dynamic Analysis with Frida

Hook into running app functions to modify behavior at runtime — without recompiling:

### Basic Hook Example
```javascript
// script.js
Java.perform(function() {
    var TargetClass = Java.use("com.example.app.LicenseManager");
    
    // Override isPremium() to always return true
    TargetClass.isPremium.implementation = function() {
        console.log("[*] isPremium() hooked — returning true");
        return true;
    };
    
    // Override checkLicense() to bypass validation
    TargetClass.checkLicense.implementation = function(key) {
        console.log("[*] checkLicense() called with: " + key);
        return true;
    };
});
```

### Run the Script
```bash
# Attach to running app
frida -U -n com.example.app -l script.js

# Or spawn the app
frida -U -f com.example.app -l script.js --no-pause
```

### List Running Processes
```bash
frida-ps -U
```

---

## Step 5: Network Traffic Analysis

Use **Burp Suite** as a proxy to intercept API calls:

### Setup Proxy
1. Open Burp Suite → Proxy → Options → set listener to `0.0.0.0:8080`
2. On Android emulator: Settings → WiFi → Proxy → Manual → `10.0.2.2:8080`
3. Install Burp's CA certificate on the device

### What to Look For
- Premium validation API calls (e.g., `POST /api/validate-license`)
- Authentication tokens in headers
- Weak or missing SSL certificate pinning
- Sensitive data transmitted in plaintext

### Bypass Certificate Pinning with Frida
```javascript
// Frida script to bypass SSL pinning
Java.perform(function() {
    var array_list = Java.use("java.util.ArrayList");
    var ApiClient = Java.use('com.example.app.ApiClient');
    ApiClient.getCertificates.implementation = function() {
        return array_list.$new();
    };
});
```

---

## Pro Tips

| Tip | Description |
|-----|-------------|
| 🔍 Use jadx-GUI | More readable than raw Smali — great starting point |
| 🔑 Search keywords | Look for `premium`, `license`, `unlock`, `isPaid`, `trial` |
| 📡 Check manifest | `AndroidManifest.xml` reveals exported components and permissions |
| 🛡️ SSL Pinning | Many apps use it — Frida can bypass it dynamically |
| 🖥️ Use WSL2 | Some tools work better in Linux — WSL2 gives you both worlds |
| 📝 Take notes | Document every finding — important for competition writeups |

---

## Recommended Workflow

```
APK File
   │
   ├── Static Analysis (jadx / apktool)
   │       └── Read source code → find logic checks
   │
   ├── Smali Modification (apktool + VS Code)
   │       └── Flip boolean checks → recompile → sign → install
   │
   ├── Dynamic Analysis (Frida)
   │       └── Hook methods at runtime → no recompile needed
   │
   └── Network Analysis (Burp Suite)
           └── Intercept API calls → find validation endpoints
```

---

## Resources

- 📘 [Android Security Internals (Book)](https://nostarch.com/androidsecurity)
- 🛠️ [apktool Documentation](https://apktool.ibotpeaches.com/apktool/documentation/)
- 🔧 [jadx GitHub](https://github.com/skylot/jadx)
- 🐍 [Frida Documentation](https://frida.re/docs/)
- 🌐 [PortSwigger Web Academy (Free)](https://portswigger.net/web-security)
- 🏆 [CTFtime — Security Competitions](https://ctftime.org)
- 📱 [InsecureBankv2 — Practice Target](https://github.com/dineshshetty/Android-InsecureBankv2)

---

## ⚖️ Legal & Ethical Notice

This guide is intended **only** for:
- ✅ Apps you developed yourself
- ✅ Apps provided in authorized CTF/hackathon challenges
- ✅ Intentionally vulnerable practice apps (InsecureBankv2, DVJA, etc.)
- ✅ Apps where you have **explicit written permission** to test

**Never** use these techniques on:
- ❌ Commercial apps without authorization
- ❌ Apps belonging to others
- ❌ Production systems without consent

---

*Happy Hacking! 🚀 — For educational and authorized use only.*
