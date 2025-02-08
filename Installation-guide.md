# 🚀 Installation Guide  

This guide will help you **install and build** the game on your VR headset. To do so, you need the game’s `.apk` file. You have two options:  

1️⃣ **Build the `.apk` yourself** using Godot.  
2️⃣ **Use an existing `.apk`** and deploy it directly with the [Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unity/ts-odh/).  

---

## 📌 Table of Contents  
- [🛠️ Build Your Own `.apk`](#%EF%B8%8F-build-your-own-apk)  
   - [🔧 Prerequisites](#-prerequisites)  
   - [⚡ Set the SDK Paths](#-set-the-sdk-paths)  
   - [📦 Create the Export Preset](#-create-the-export-preset)  
   - [📲 Building on Your Headset](#-building-on-your-headset)  
- [📂 Use an Already Existing `.apk`](#-use-an-already-existing-apk)  

---

## 🛠️ Build Your Own `.apk`  

### 🔧 Prerequisites  
Make sure you have the following installed:  

- ✅ [Godot Engine `v4.3`](https://godotengine.org)  
- ✅ [OpenJDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- ✅ [Android Studio](https://developer.android.com/studio?hl=fr)

After installing Android Studio, **run it once** to generate the necessary configuration files:  

- 🪟/🍎 **Windows/macOS:** Simply launch **Android Studio**.  
- 🐧 **Linux:** Run the following command:  

```bash
cd {installation_home}/bin
./studio.sh
```

---

### ⚡ Set the SDK Paths  
After installing the prerequisites, configure the **SDK paths** in Godot:  

📀 Navigate to **Editor Settings > Android** and set the correct paths:  

#### 🪟 **Windows**  
- **Java SDK Path:** `C:/Program Files/Eclipse Adoptium/jdk-17.0.13.11-hotspot`  
- **Android SDK Path:** `C:/Users/{your_username}/AppData/Local/Android/Sdk`  

#### 🐧 **Linux**  
- **Java SDK Path:** `/usr/lib/jvm/jdk-17.0.12-oracle-x64`  
- **Android SDK Path:** `~/Android/Sdk`  

#### 🍎 **macOS**  
- **Java SDK Path:** `/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home`  
- **Android SDK Path:** `/Users/{your_username}/Library/Android/sdk`  

---

### 📦 Create the Export Preset  
To export the project as an **`.apk` file**, follow these steps:  

1️⃣ **Create an Android export preset** in Godot’s Export settings.  

2️⃣ **Enable Gradle build** in the export settings.  

3️⃣ **Select "OpenXR"** as the XR Mode in the **XR Features** menu.  

4️⃣ **Enable the Meta Plugin** for compatibility with Meta Quest devices.  

---

### 📲 Building on Your Headset  
Once the export preset is configured, build the game for your **Meta Quest** using **remote debugging**.  

💡 **Troubleshooting (Linux users)**: If you encounter an `adb` error, remove the previous version with:  

```bash
adb uninstall {your_project}
# Example: adb uninstall com.example.metrovr
```

---

## 📂 Use an Already Existing `.apk`  
If you already have a **precompiled `.apk` file**, you can install it using the **Meta Quest Developer Hub**:  

1️⃣ Open the **Meta Quest Developer Hub** app.  
2️⃣ Connect your headset via **USB**.  
3️⃣ Select **"Install APK"** and choose your `.apk` file.  
4️⃣ Deploy the game to your VR headset and start playing! 🎮  

---

Now you're all set to **build and install your game**! 🎉 If you run into issues, feel free to check Godot’s documentation or reach out for help! 🚀