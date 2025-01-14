## COMMAND LINE OR GRAPHICAL USER INTERFACE (GUI)
- ./api_easicmd.py --> run the command line version
- ./api_gui_easicmd.py --> launch the GUI version

## First time running api_easicmd.py or api_gui_easicmd.py
**Fill in the irods configuration info** : 
The first time you run the script it will ask you to fill in the iRODS configuration information (host, port, user, zone) and the script will save it in a \~/.easicmd_config/.easicmd.info file. It will also ask you for your password, which can be saved (and encrypted) with a local key (\~/.easicmd_config/.easicmd.psw and \~/.easicmd_config/.easicmd.key) so that you can use it later without having to retype it (as icommands do) or not remember it and have to retype it each time you run the script. 


## If using legacy_version
**In any case activate irods before running the script --> iinit** no longer necessary if you use the api version (api_easicmd.py and api__gui_easicmd.py)

- ./easicmd.py --> run the command line version
- ./gui_easicmd.py --> launch the GUI version