# How to make a portable version of Temp_Cleaner GUI
This page shows you how you can actually create your own portable version of Temp_Cleaner GUI just out of the provided installers that you can get from [downloads page here](https://insertx2k.github.io/temp_cleaner_gui/downloads.html).

## Steps
* Download the latest version of Temp_Cleaner GUI
* Run the provided installer, agree to license agreement and before installation notes
* When the select folder stage comes, click Browse... and choose a different folder (just create a folder in the desktop and name it `Temp_Cleaner GUI portable` and choose it)
* Click Next and processed with installation as usual.
* Click Finish, now congratulations, you have created your own portable version of Temp_Cleaner GUI that you can carry around with you on a USB stick for example.

## How does that work???
**Temp_Cleaner GUI by itself only needs to access a certain set of folders, those folders are actually stored in the same directory as the executable of it, and the settings are stored in a file named `Config.ini` in the same directory/folder as the executable too so by design Temp_Cleaner GUI is portable.** <br>
**the reason why I ship Temp_Cleaner GUI binaries in installers is just to make it very easy to install it as most PC users prefer installability over portability.** <br>
**You may then delete all the registry values and keys created by the Inno setup installer, Temp_Cleaner GUI by itself doesn't use registry at all.**