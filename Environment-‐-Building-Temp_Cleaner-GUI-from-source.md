# Setting up the environment
This will be a precise step by step guide on how to prepare your work environment to build Temp_Cleaner GUI from source into a final executable that can be executed/ran on Computers without Python installed.

## Hardware Requirements
To be able to build Temp_Cleaner GUI from source, your PC has to meet at least these system requirements:

* If you are building for Windows:

    * CPU (Processor): An x86_64 (64-bit) Dual-Core CPU running at 2.3 GHz or higher.
    * RAM (System Memory): At least 4GB of RAM, although I recommend that you have at least 8 GB of RAM.
    * Free Space: At least 1 GB of free disk space for storing the cloned repository, build temporary files, and the compiled binary alongwith all its files.
    * Internet Access: You will need it to clone the repository, install Python 3.9+, download and install the required dependencies, and probably asking for help in case something goes wrong.
    * Screen Resolution: must be at least 1024x768

* If you are building for GNU/Linux:

    * CPU (Processor): An x86_64/arm64 (64-bit, or AArch64) Dual-Core CPU running at 2.3 GHz or higher.
    * RAM (System Memory): At least 4GB of RAM, although I recommend that you have at least 8 GB of RAM.
    * Free Space: At least 1.5 GB of free disk space for storing the cloned repository, build temporary files, and the compiled binary alongwith all its files.
    * Internet Access: You will need it to clone the repository, install Python 3.9+, download and install the required dependencies, and probably asking for help in case something goes wrong.
    * Screen Resolution: must be at least 1024x768

**TL;DR: Most PCs today will meet these requirements already.**

## Installing required dependenices
To build Temp_Cleaner GUI from source you have to install all of the following required dependencies (libraries, tools, and modules):

* Python 3.9 or newer
  
  * If you are on Linux that can be obtained by using your default package manager (for example on fedora it's `dnf`), chances are high that you will already have one pre-installed if you are running Linux.
  
  * If you are on Windows, [Download the "Windows Installer" for your appropriate architecture from the Python website](https://www.python.org/downloads/windows/) and **make SURE to enable Add Python to PATH** (THIS IS IMPORTANT, BECAUSE OTHERWISE BUILDING WILL DEFINITELY FAIL)

* Python3 pip (Python package manager)

   * Chances are really high that you already have that installed if you used the default configuration while installing Python on your Windows PC.

   * If you are running GNU/Linux, You may need to install the package `python3-pip` using your distro's default package manager, for example on ubuntu it is `sudo apt install python3-pip`

* Python's Tkinter UI Framework

   * If you are on Windows and you used the default install configuration this will come pre-installed by default.

   * If you are running GNU/Linux, You may need to install the package manually, it will be called `python3-tk` on ubuntu for example, use your distro's package manager to install that.

* [Pyinstaller](https://pyinstaller.org/en/stable/) (Required as a tool for building Temp_Cleaner GUI)

   * Can be obtained on Windows by running `pip install pyinstaller`, on GNU/Linux it can be installed by running `sudo pip3 install pyinstaller`
   
   * On some linux distributions you may find it as a normal package in your distro's package manager if you can't install it using `pip`.

   * You may also want to use [auto-py-to-exe](https://pypi.org/project/auto-py-to-exe/) if you prefer using a Graphical Interface instead of the default Command Line Interface that pyinstaller only provides.

* Some code editor or IDE
   
   You will need that later, just trust me.

* Some other dependencies that will be installed via `pip`

   ```
   pip install AwesomeTkinter colorama customtkinter darkdetect packaging pefile Pillow==9.5.0 psutil pyinstaller-hooks-contrib pywin32 requests tkinterweb urllib3 
   ```
   
   * If it says "Requirement already satisfied" or "Package not found" then the packages are already installed.
   * If you can't download then try disabling IPv6 on your Network Adapter settings.
   * You may have to replace `pip` with `pip3` if you are on GNU/Linux **(DO NOT use `sudo` in this case)**.

* [git](https://git-scm.com/)

   * Download it from the link provided if you are on Windows, if you are on GNU/Linux, then install the package `git` using your distro's package manager.


## Cloning the repository & Preparing the Working directory
* Create a folder to store the source code of Temp_Cleaner GUI in (for example we will create folder `tcg_src` in `C:\`
   ```bat
   C:
   cd \
   mkdir tcg_src
   cd tcg_src
   ```
   If you are on GNU/Linux, simply do: (This will create a folder called `tcg_src` in the **home directory**)
   ```sh
   cd ~
   mkdir tcg_src
   cd tcg_src
   ```

* Next, Clone the official repository for Temp_Cleaner GUI:
   ```sh
   git clone https://github.com/InsertX2k/temp_cleaner_gui .
   ```

   (This will clone the repository into the current directory)


* Now, it's time to test if the latest Temp_Cleaner GUI version will run or no:

   In this step you are going to run the Python source file of the latest version of Temp_Cleaner GUI to see if it will run fine without any errors or if it will run with errors (like missing dependencies, etc), THIS STEP IS IMPORTANT to make sure that you building doesn't fail.
   
   Run this command (assuming the latest source file is `temp_cleaner_gui_r8.0.py`)
   ```bat
   py temp_cleaner_gui_r8.0.py
   ```
   And test all functions to see if they all work or not.

* After testing all functions and confirming that they all work properly (or as intended), now its the time to start the actual building process, You can processed to the next steps if you want.