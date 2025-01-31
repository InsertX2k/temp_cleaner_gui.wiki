# Information about the Android smartphone cleaner
This page shows necessary information you should be keeping in mind while using the Android smartphone cleaner feature in Temp_Cleaner GUI

## Supported Android smartphones
The Android phone cleaning function of Temp_Cleaner GUI requires your phone to meet at least these requirements to be able to clean your phone up.
* Must be running at least **Android 7.0** if using the **USB cleaning option**, if using the **Wi-Fi debugging cleaning option** your phone must be running at least **Android 11 or newer**.
* Must have the `pm` **binary** in **shell's PATH** <br>
**This binary is needed to actually send the command to clear all the caches of the packages/apps installed on your phone, without it this command won't work.** <br><br>
The best way to check for the existence of this binary is by connecting your phone to your PC, then launching an ADB shell window by: <br>
```bat
adb shell
``` 
then running the `pm` command. <br>

**Anyway if your phone doesn't meet any of these requirements chances are that your phone has an option in Storage settings in the Phone's Settings App to clear/delete all caches are very high.**

## Some important notes regarding this feature
**This feature may not work properly on some ROMs (firmwares) like Xiaomi's MIUI (as these ROMs usually have a second option called Secure ADB or something similar that needs to be turned on), Please, if the feature doesn't work on your device's ROM create an issue providing details such as your Phone's Android version and the ROM your phone is running at and it's model and manufacturer and the text in the output console of Temp_Cleaner GUI (without this I won't be able to debug the issue).**<br>
**Android is getting more restrictions every new update and I can't personally keep up with the latest in Android versions as that would require constantly changing phones.**

## Information regarding Windows version compatibility
**Since this feature uses [adb (Android Debug Bridge)](https://developer.android.com/tools/adb), I am still limited by the compatibility of this tool, and in the version of this tool that is included with Temp_Cleaner GUI v7.0-testing, while testing, I have noticed that it always crashes on Windows 7 SP1 64-bit, so while I'm trying to maintain compatibility for older versions of Windows, some functions of Temp_Cleaner GUI that are dependent upon 3rd party tools (like this feature) will be still limited by their manufacturer's compatibility rules.**

#### Of course, adb (Android Debug Bridge) and the Android Operating System are products of Google, inc., and the Open Handset Alliance, they aren't owned by me nor are maintained by.