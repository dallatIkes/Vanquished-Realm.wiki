# Installation Guide

To install the project and build the game on your VR headset, you need the game's `.apk` file. You can either:

1. Pull the project, compile the `.apk` file, and build it on the VR headset using Godot, or  
2. Use an already existing `.apk` file and deploy it directly on the headset using the [Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unity/ts-odh/) app.

# Contents

- [Build your own apk](#build-your-own-apk)
   - [Prerequisites](#prerequisites)
   - [Create the export preset](#create-the-export-preset)
   - [Building on your headset](#building-on-your-headset)
- [Use an already existing apk](#use-an-already-existing-apk)

## Build Your Own `.apk`

### Prerequisites
- Install [Godot Engine `v4.3`](https://godotengine.org).
- Install [OpenJDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).
- Install [Android Studio](https://developer.android.com/studio?hl=fr) and run it once to generate configuration files:
  - **Windows/MacOS:** Simply launch the Android Studio application.
  - **Linux:** Run the following commands:
      ```bash
      cd {installation_home}/bin
      ./studio.sh
      ```

### Set the SDK Paths
After installing the prerequisites, configure the SDK paths in Godot's Editor settings:
   
![image6](https://github.com/user-attachments/assets/54e1e9d0-0920-4cb0-bb3c-b4cce86f91ac)
  
Scroll down to the Android settings section:
   
![image7](https://github.com/user-attachments/assets/9abfb0f1-d480-47d2-9792-dc02d0b3b43c)
  
Set the appropriate SDK paths. If you used the default paths during installation, they should be:

- **Windows:**
  - Java SDK Path: `C:/Program Files/Eclipse Adoptium/jdk-17.0.13.11-hotspot`
  - Android SDK Path: `C:/Users/{your_username}/appdata/Local/Android/Sdk`
- **Linux:**
  - Java SDK Path: `/usr/lib/jvm/jdk-17.0.12-oracle-x64`
  - Android SDK Path: `~/Android/Sdk`
- **MacOS:**
  - Java SDK Path: `/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home`
  - Android SDK Path: `/Users/{your_username}/Library/Android/sdk`

### Create the Export Preset
To build the project as an `.apk` file, create an Android runnable export preset:
  
![image](https://github.com/user-attachments/assets/92f15a41-69d6-400f-8600-73f5c2050090)
  
Next, enable the Gradle build:
  
![image1](https://github.com/user-attachments/assets/0b4e0e4b-0151-4488-817d-dcc0046b9685)
  
Then, select **OpenXR** as the XR Mode in the XR Features menu:
   
![image2](https://github.com/user-attachments/assets/011b07ed-de38-482a-b0f3-b55595996e63)
  
Finally, enable the Meta Plugin:
  
![image3](https://github.com/user-attachments/assets/4cc974e6-05ce-4db7-b3fe-b879f29c578a)

### Building on Your Headset
Once the preset is configured, build the game on your Meta Quest with the remote debug option:  
  
![image4](https://github.com/user-attachments/assets/12b467f3-a9d7-434c-892f-30b1e9e8c54d)
  
**Troubleshooting:** If you are on Linux and encounter an error with `adb`, remove the previous version by running:

    adb uninstall {your_project}
    # Example: adb uninstall com.example.metrovr

---

## Use an Already Existing `.apk`
If you already have an `.apk` file, use the Meta Quest Developer Hub app to deploy it on your headset:
  
![image5](https://github.com/user-attachments/assets/a195d304-410e-4b30-b546-218da67ff1cf)
