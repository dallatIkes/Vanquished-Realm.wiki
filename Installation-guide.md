# Installation guide

In order to install the project and build the game in yout VR headset, you need the game ``.apk`` file. To doo so, you have the choice between pulling the project and compiling the ``.apk`` file and building it on the VR headset with Godot or if you already have the ``.apk`` file, you can directly build it on the headset with the [Meta Quest Developer Hub](https://developers.meta.com/horizon/documentation/unity/ts-odh/) app.

# Contents

- [Build your own apk](#build-your-own-apk)
   - [Prerequisites](#prerequisites)
   - [Create the export preset](#create-the-export-preset)
   - [Building on your headset](#building-on-your-headset)
- [Use an already existing apk](#use-an-already-existing-apk)

## Build your own apk

### Prerequisites
- Install [Godot engine ``v4.3``](https://godotengine.org)
- Install [OpenJDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- Install [Android studio](https://developer.android.com/studio?hl=fr) and make sure to run it once in order to create all the configuration files :  
    - **Windows/MacOs :** simpy launch the Android Studio application
    - **Linux :** run the following commands :
        ```bash
        cd {installation home}/bin
        ./studio.sh
        ```

### Set the SDK paths
After installing the prerequisites, you need to configure the SDK paths in Godot's Editor settings :  
   
![image6](https://github.com/user-attachments/assets/54e1e9d0-0920-4cb0-bb3c-b4cce86f91ac)
  
Scroll down to the section where the Android settings are located : 
   
![image7](https://github.com/user-attachments/assets/9abfb0f1-d480-47d2-9792-dc02d0b3b43c)
  
Then you will need to set the right SDK paths, if you let the default ones during installation it should be :  
- **Windows :**
    - Java SDK Path : ``C:/Program Files/Eclipse Adoptium/jdk-17.0.13.11-hotspot``
    - Android SDK Path : ``C:/Users/{your_username}/appdata/Local/Android/Sdk ``
- **Linux :**
    - Java SDK Path : ``/usr/lib/jvm/jdk-17.0.12-oracle-x64``
    - Android SDK Path : ``~/Android/Sdk``
- **MacOS :**
    - Java SDK Path : ``/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home``
    - Android SDK Path : ``/Users/{your_username}/Library/Android/sdk ``

### Create the export preset
To be able to build the project into an apk file, we need to create an android runnable export preset :
  
![image](https://github.com/user-attachments/assets/92f15a41-69d6-400f-8600-73f5c2050090)
  
After that, the gradle build needs to be enabled :
  
![image1](https://github.com/user-attachments/assets/0b4e0e4b-0151-4488-817d-dcc0046b9685)
  
Then, OpenXR must be selected as XR Mode in the XR Features menu : 
   
![image2](https://github.com/user-attachments/assets/011b07ed-de38-482a-b0f3-b55595996e63)
  
Finally the Meta Plugin must be enabled :
  
![image3](https://github.com/user-attachments/assets/4cc974e6-05ce-4db7-b3fe-b879f29c578a)

### Building on your headset
Now that the preset has been configured, all you need to do is to build the game on your Meta Quest with the remote debug option :  
  
![image4](https://github.com/user-attachments/assets/12b467f3-a9d7-434c-892f-30b1e9e8c54d)
  
**Troubleshooting :** if you are on Linux and you get an error concerning adb, you need to delete the previous version by running the following command :   
```bash
adb uninstall {your_project}
# Example: adb uninstall com.example.metrovr
```



## Use an already existing apk
If you already have an apk file on your computer, you only need to launch the Meta Quest Developer Hub app and to add the build : 
  
![image5](https://github.com/user-attachments/assets/a195d304-410e-4b30-b546-218da67ff1cf)
