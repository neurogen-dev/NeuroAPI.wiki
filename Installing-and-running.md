## Portable version

This option is perfect for those who don't want to bother with installation. No need to download Python, etc. It's all included in the archive. Simply launch and enjoy automatic updates with just one click! [Download the archive](https://github.com/Em1tSan/NeuroGPT/archive/refs/heads/portable.zip) and unpack it into a folder whose path does not contain Cyrillic. To start, open start_portable_webui file. Wait for the necessary components to load, the program will automatically open in your default browser.

> When using Mozilla Firefox, an error related to the profile occurs. In this case, type localhost:7860 manually in the browser's address bar.

Next, we will consider the installation versions.

# Windows
NeuroGPT requires the installation of Python version 3.10.X. Other versions are NOT supported. This guide only considers x64-bit versions of Windows 10 and 11.

<details>
<summary>Git installation</summary>

* [Download](https://github.com/git-for-windows/git/releases/download/v2.42.0.windows.2/Git-2.42.0.2-64-bit.exe) and start installing git
  
  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-01.png?raw=true)
* If unsure, choose default settings
 
  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-02.png?raw=true)
* In the PATH entry window, choose the middle option to call git commands from any terminal

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/git-03.png?raw=true)
</details>

<details>
<summary>VS installation</summary>

* [Download](https://visualstudio.microsoft.com/ru/downloads/) and install Visual Studio Community. Nothing complicated; default settings offered will suffice
</details>

<details>
<summary>Python installation</summary>

* [Download](https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe) and start the Python installation 3.10.11

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/py-01.png?raw=true)

* Be sure to add it to the environment variables (in PATH)

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/py-02.png?raw=true)
</details>

<details>
<summaryDownloading and launching</summary>

* Open the command prompt in the folder where you want to place NeuroGPT

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/repo_1.png?raw=true)

* And type the command:
`git clone https://github.com/Em1tSan/NeuroGPT.git`

  ![Screenshot](https://github.com/NealBelov/screenshots/blob/main/repo_02.png?raw=true)


* To start, run the start file in the NeuroGPT folder. Updates will be checked automatically every time you launch it.
</details>

<details>
<summary>Endpoint</summary>

* Open NeuroGPT folder and run start_endpoint file

* API endpoint will be available at: `http://127.0.0.1:1337/`
</details>

# Linux

### Automatic installation

Debian-based versions of Linux (Debian, Ubuntu, Mint, etc.)

In the terminal, run the command:

* `sudo curl -sS https://raw.githubusercontent.com/Em1tSan/NeuroGPT/main/autoinstall_linux.sh | bash`

After that, enter your password.

After the installation is completed, the program will launch, and the chat will be available at http://127.0.0.1:7860

### Manual installation

NeuroGPT requires the installation of Python version 3.10.X. Other versions are NOT supported. This guide only considers x64-bit versions of Windows 10 and 11. In this guide, only x64-bit versions of Debian-based Linux will be discussed.

First, open the terminal (ctrl+alt+t) and run the commands `sudo apt update` and `sudo apt upgrade` to update the list of packages

<details>
<summary>Python installation</summary>

**Install the necessary packages to compile the source code**
* `sudo apt install wget build-essential libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev`

**Download and unzip Python 3.10.13**
* Download`wget https://www.python.org/ftp/python/3.10.13/Python-3.10.13.tgz`

* Unzip `tar xzf Python-3.10.13.tgz`

**Configure the source code for compilation and installation**

* Go to the extracted directory `cd Python-3.10.13`

* Prepare the code `./configure --enable-optimizations`

**Python installation**

* Run the command `make altinstall`

* Check the version of `python3.10 --version`
</details>

<details>
<summary>Git installation</summary>

* Run the command `sudo apt install git` to obtain the latest stable version for your release

* Enter the command to check the version `git --version`
</details>

<details>
<summary>Downloading and launching</summary>

* Download the repository `git clone https://github.com/Em1tSan/NeuroGPT.git`

* Open the `NeuroGPT` folder

* Perform the installation of the necessary packages using `pip install -r requirements.txt`

* Run the command `python webui_ru.py`

* Open `http://localhost:7860/` in your browser
</details>

<details>
<summary>Endpoint</summary>

* Run the command `python endpoint.py`

* API endpoint will be available at: http://127.0.0.1:1337/
</details>

# MacOS

To use NeuroGPT, it is necessary to install Python version 3.10.X. Other versions are **not supported**.

<details>
<summary>Homebrew installation</summary>

* We will need the Homebrew package manager. During the installation, you will be prompted to enter your password. Open the terminal and run the command:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
</details>

<details>
<summary>Python and Git installation</summary>

* In the terminal, run two commands: `brew install git` and `brew install python@3.10`
</details>

<details>
<summary>Downloading and launching</summary>

* Run the command `git clone https://github.com/Em1tSan/NeuroGPT`

* Go to the directory `cd NeuroGPT`

* Install the necessary packages:

`python3 -m pip install -U pip`

`pip3 install -U setuptools`

`pip3 install -r requirements.txt`

`python3 -m spacy download en_core_web_sm`

`python3 -m spacy download zh_core_web_sm`

`python3 -m spacy download ru_core_news_sm`

* Now run NeuroGPT `python3 webui_ru.py`

* Open your browser and go to the `http://localhost:7860/` link