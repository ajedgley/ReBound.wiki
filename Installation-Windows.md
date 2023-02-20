# Installation - Windows
## Install Python
Visit the homepage for Python to get the latest version of Python for Windows
[Python.org Windows Releases](https://www.python.org/downloads/windows/)

![python-installer](https://user-images.githubusercontent.com/35878041/220175121-a40117a5-5372-4be1-a269-588d69701992.png)
> **_NOTE:_** Python versions 3.6 - 3.8 are supported

> **_IMPORTANT_**: On the first page of installer, make sure to check "Add Python to PATH"

![python-installer-2](https://user-images.githubusercontent.com/35878041/220175223-b7a6d4a4-e703-4238-8c09-d1784948d106.png)

Make sure to add your python installation to your OS's PATH
## Install Git
Find the correct Git installation for your version of Windows:

[Git for Windows](https://git-scm.com/download/win)

### Launch Command Prompt

The rest of this tutorial assumes you are using the command prompt, gitbash would also work.

### Run the following command to clone our repository

```
git clone https://github.com/ajedgley/ReBound
```

### Navigate to src directory
```
cd ReBound\src
```
### Install pipenv
pip install pipenv
### Install LVT Dependencies
```
While in lidar/src directory
pipenv install
```
### Finished
Now that all dependencies are installed, you are ready to use the GUI application.

> **_NOTE:_** This tutorial only installs the base dependencies for the visualization application. To use conversion tools, you may need to augment your environment. Instructions to do this for each conversion tool are found in their section