## Portable version

This option is perfect for those who don't want to bother with installation. Simply launch and enjoy automatic updates with just one click! [Download the archive](https://github.com/Em1tSan/NeuroGPT/releases/download/v1.4.3/NeuroGPT-portable-installer.zip) and unpack it into a folder whose path does not contain Cyrillic. To start, open `start_portable_webui` file. Wait for the necessary components to load, the program will automatically open in your default browser.

> When using Mozilla Firefox, an error related to the profile occurs. In this case, type localhost:7860 manually in the browser's address bar.

Next, we will consider the installation versions.

## Windows
This project only supports Python language version up to 3.10. That is, it is NOT COMPATIBLE with Python 3.11 and above. Moreover, its operation is not guaranteed on Python 3.9 and 3.8. This guide only considers x64-bit versions of Windows 10 and 11.

**1. Install Git For Windows**
* [Download](https://git-scm.com/download/win) and start installing git.
  
  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-01.png?raw=true)
* If unsure, choose default settings.
 
  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-02.png?raw=true)
* In the PATH entry window, choose the middle option to call git commands from any terminal.

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-03.png?raw=true)

**2. Install Visual Studio Community**
* [Download](https://visualstudio.microsoft.com/ru/downloads/) and install Visual Studio Community. Nothing complicated; default settings offered will suffice.

**3. Install Python 3.10.x Windows**
* [Download](https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe) and start the Python installation [3.10.11](https://www.python.org/downloads/release/python-31011/).

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/py-01.png?raw=true)

* Be sure to add it to the environment variables (in PATH).

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/py-02.png?raw=true)

**4. Download the repository.**

* To do this, open the command prompt in the folder where you want to place NeuroGPT.

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/repo_1.png?raw=true)

* And type the command:
`git clone https://github.com/Em1tSan/NeuroGPT.git`

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/repo_02.png?raw=true)


* Open `NeuroGPT` folder and run `start` file. It will create a virtual environment, install dependencies, and launch the program. NeuroGPT automatically checks for updates with each launch.

**Running API endpoint**
* Open `NeuroGPT` folder and run `start_endpoint` file. 

* API endpoint will be available at: `http://127.0.0.1:1337/`


## Linux

## MacOS