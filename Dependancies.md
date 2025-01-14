## Dependancies

- **tkinter** (Linux : sudo apt-get install python3-tk | windows : during the installation process of Python ensure that you select the option to install Tcl/Tk and Tkinter  )
- **git** (https://git-scm.com/)

All the other dependencies are listed in the requirements.txt file.

You can also create a python virtualenv with the following command line (on windows it will be create when using the .bat):
```
python -m venv env_easicmd
source env_easicmd/bin/activate
pip install -r requirements.txt
```
This will create a virtualenv with all the dependencies installed and not interact with your main environement/installation

**For Windows users** : You can double click on **gui_easicmd_windows_launcher.bat** it will create the virtual environement and run the graphical version of easicmd using the api. You now have a clikable launcher for the graphical version of easicmd.(It's possible that when you double click on the bat it open notepad, you need to associate the opening of a .ps1 file with powershell or just close the notepad, which will trigger execution of the script ).