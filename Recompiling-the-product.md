## **Recompiling Guide for Temp_Cleaner GUI Program (Windows Only)**

We all know that **Temp_Cleaner GUI** program is completely an open-source project, which means you are allowed to modify it and recompile it to resolve problems and add more features to it when needed.

And in this guide, I rather be telling you some basics which will help you to add new features to the program, or modify the program working pathes.

Must have before you go:

* A 64-bit Windows-based PC (a 32-bit one can work, although not recommended, except when on a VM)
* Visual Studio Code or equavilant code editor (Notepad++ can do the same matter, although VS Code is strongly recommended)
* Python 3.x.x (the latest version) installed on the computer and must have the (Add Python 3.x.x to PATH  option enabled during the installation)
* `PyInstaller` and `auto-py-to-exe` installed through/using Python pip (I will be explaining how do you get this, so don't worry)

## **How to install `Pyinstaller` and `auto-py-to-exe` on **Windows**?**

In order for your device/PC to meet the requirements for recompiling the **Temp_Cleaner GUI** Program, you will have to install `Pyinstaller` and `auto-py-to-exe` through Python PIP, and this chapter of guide is intended to show you how to do so.

 
In first of all, You must have Python 3.x.x (Or the latest version of it installed) before you go, which you can download from python.org/downloads

then after downloading the appropriate executable/installer (Make sure the option to add Python to PATH is checked) then click on Install Now, When Administrative privileges are required, accept them.

When you are done, Open Python IDLE as you would write a simple command in Python (but you won't be doing that so, you will be just making sure it runs properly or no)

Once it opens, close it.

 

Run **Windows Command Prompt** (cmd.exe) as Administrator then write all of the following commands :

 
```
pip install pyinstaller
pip install auto-py-to-exe 
```
 

And then follow on screen instructions til the installation of both of them is done.

Once done, you are right now ready to go.
How to add new features to Temp_Cleaner GUI?

Adding new features to this program is actually much easier than writing a new batch program, but it requires a bit of a working brain, but don't worry, I will be explaining everything necessary for that to go!

Open the file : temp_cleaner_gui_console0.py using either Notepad++ or Visual Studio Code or Python IDLE editor (Visual Studio Code is strongly recommended)

Once you are done, You have to decide what will be the code of the new feature you would like to add to the Temp_Cleaner program, for an example the code ` erase /s /f /q "D:\\MyProgram.Files\\Temp" ` (Please note that I doubled the \ 'slashes' because of Python language limitations, so you should have to do the same when the same character is found in your code to avoid syntax errors)

In first of all, if you want to add a new feature to the program, you should add it to the program's menu, how? (Sure, I will be explaining how do you do that right now)

Go to the line 425 and then add an enter and then write your new feature as in the following syntax :

 
```py
executioncode- Explaining what your feature does.\n
```
 

`\n` – Don't forget to add this in the line shown in the syntax and after you add your new function in the menu too, as this is used to describe a new line in Python.

Don't forget to replace `executioncode` with the execution code of your function (e.g. 0f, 0k, 2k), Please take a look at other functions so you know how does this really work.

for an example :

 
```py
\n
x2- Clean MyProgram Temporary Directory\n
\n
```
 

Once you are done with defining your function code and description, please press enter and then write another \n (Of course to make your function as similar as standard program's functions) then save your code.

 

Once you are done with all that, You will right now have to define the new function to the combobox as a new value, Don't worry as I will be explaining this right now.

 

Go to the line 435 then go before the `,0` and add the following code :

 
```py
 ,"executioncode"
```
 

You should only do that example above only when the `executioncode` of your new function is a string value (e.g. a text, a text with an integer, avoid floats please).

If you want to make your new function an integer, add the following code before the ,0 :

 
```py
 ,executioncode  
```
 

While of course replacing the `executioncode` with the new execution code of your new function (e.g. 1, 12, 34, 69)

 

If you don't understand anything, Please take a quick look at this example, I hope it helps you to understand everything clearly.

 
```py
 ,12
```
 

Only do the above example when trying to do an execution code that is an integer (e.g. a number,  a group of numbers that aren't separated by commas or spaces)

If you want it to be a string (e.g. a text with a number, a text only), take a quick look at this example.

 
```py
,"x2"
```
 

When you are done with defining the execution code of your program in the combobox values, and in the program's menu, you should then processed to the next step (Adding the event when the execution code is executed).

 

### How to add such event?

 

In first of all, Please go to the last line after the definition code of the program.

 
```py
def exec_confirm():
```


Then write the event code in the following syntax :

 
```py
    if choice == "[executioncode]":
        WINTCMD.term('[functioncode]')
```
 

Don't forget to replace `[executioncode]` with the execution code of your program (as clearly clarified above)

and `[functioncode]` with the code of your function (as clearly clarified above)

 

If you want to make a dialog box with no questions to the user to notify them that the process is done, please add the following code after your code (Simply press enter and add that code) :

 
```py
        messagebox.showinfo("Message Title","Message Content")
```
 

While replacing Message Title with the title of the message box (e.g. Clean MyProgram Temp) and Message Content with the content of the message box (e.g. Done cleaning MyProgram Temp)

 

If you don't understand anything, Please take a quick look at this example :

 
```py
    if choice == "x2":
        WINTCMD.term('erase /s /f /q "D:\\MyProgram\\Temp"')
        messagebox.showinfo("Clean MyProg Temporary Directory","Done Cleaning my program temporary directory")
```
 

When you are done with adding your new feature, you might want to recompile the program, Please make sure you have `auto-py-to-exe` installed before you go.
How to recompile the program **Temp_Cleaner GUI** using `auto-py-to-exe` ?

 

The recompiling process is pretty easy, just don't worry and keep reading!

 

Open a **Command Prompt (Windows Command Prompt)** (cmd.exe) Window with normal privileges (not running as **Administrator** for short), and then write the following command :

 
```
auto-py-to-exe
```


Once done and the page has finished loading, choose the script file : **temp_cleaner_gui_console0.py** as the script file

then click on Icon file (Or Icon) button and choose the icon file as : icon0.ico

Click on add additional files and all all of the following files :

 
```
temp_cleaner_gui_console0.py
icon0.ico
WINTCMD.py
```
 

Please make sure to select the option `--clean` or Click the Clean button and click on Window based (Hides the console window), and click on the button One Directory (Avoid choosing the option One File please)

Such of these options can be found on Advanced Options (Simply click on Advanced button to show all advanced options, that button with an arrow.)

Once you are done with doing all that, Press the button "Convert" then wait for everything to be done.

Once done, you are done, Congratulations!, You've made your own first distribution of the program **Temp_Cleaner GUI** for yourself!

Feel free to modify other codes (although not recommended to do for a beginner, but you are premitted to do so as needed by you).

## How to resolve issues/problems on the program Temp_Cleaner GUI :

 

Most problems that occur can occur because of incorrect pathes (e.g. The **RAMMap** by **Sysinternals** doesn't function properly, The **WinXPE** Cleaner doesn't function), may be manually fixed.

All what you have to do is just opening the file : temp_cleaner_gui_console0.py using your code editor (Visual Studio Code, Notepad++, or even Python IDLE Editor)

then modify the line of the executable path (e.g. the line that contains the full path of the executable path, Do not modify the arguments please).

Replace the old path of the executable with the new path of the executable.

If you don't understand, Please take a quick look at this example :
 
```py
     WINTCMD.term('D:\\RAMMap\\RAMMap.exe -Ew')
```

This is the current code of the executable of the **RAMMap** by **Sysinternals** as passed by the **Temp_Cleaner GUI** tool, all what you have to do is just replacing the path of the executable with path of where the **RAMMap** tool by **Sysinternals** is stored in.

The final fix code will be :
```py
     WINTCMD.term('C:\\Software\\RAMMap-By-Sysinternals\\RAMMap.exe -Ew')
```
 

Please keep in mind that the same example can be applied to all functions (not limited to those who executes such programs using a command line arguments.

Take a quick look at this example :

Here in this code, I have got a problem with erasing MS EDGE temporary folders, This is the current code of the ms edge temporary folders in the default file :

```py
     WINTCMD.term('erase /s /f /q "%localappdata\\Microsoft\\Edge\\Profiles\\Default\\Webcache"')
```
 

And it looks like the path where MS EDGE stores it's cache is not stored in such directory, simply replace it with the correct path then recompile the code.

Here is will be the code after the fix :
```py
     # Here in this example I just used to erase the code cache data of the ms edge.
     WINTCMD.term('erase /s /f /q "%localappdata%\\Microsoft\\Edge\\User Data\\Default\\Code Cache"')
```
 

Please keep in mind that you will have to note the Python path limitations. (Simply when \ presents, just double it, as shown in the example above)

Please also keep in mind that multi-line codes must be executed with & or && depending on the code you wish to execute, please take a quick look at this example :
```py
     WINTCMD.term('erase /s /f /q "%localappdata%\\Microsoft\\Edge\\User Data\\Default\\Code Cache"&erase /s /f /q "%windir%\\Temp"&erase /s /f /q "%userprofile%\\Desktop\\MyProgram\\Temp"')
```
 
Once you are done, Please don't forget to recompile the script as a program, and then Congratulations, You've made your own distribution of the **Temp_Cleaner GUI** Program!


**If you still can't understand anything shown in this guide, or you got some problems in your code, feel free to contact me as much as your wish (But please don't misuse such feature, ok?)**