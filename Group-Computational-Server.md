# Accessing the server for the first time

1. If you have an Ethernet connection in the Biochemistry buildings, connect with the instructions below and skip step 2.
2. To connect over WiFi or when off-campus, Phil needs to tell IT to add you to the biochem list. This is also required to access the Biochem file server.
3. Inform Sameer that you are a new user on the server, since he needs set up your account.


# Accessing the server

_Note_: You must be in a UW Biochemistry building connected via ethernet or Eduroam to access the group server. Use a VPN when off-campus to access.

## Mac users:
1. Open the terminal.
2. Type "ssh _username_@wisc.edu@128.104.116.149".
3. Enter your password at the prompt.

## Windows users:
1. Download PuTTy or enable the windows native ssh client.
2. Follow the instructions for the chosen ssh program, using "_username_@wisc.edu@128.104.116.149" as the username and "128.104.116.149" as the server address.


# General Guidelines
1. Python 3 via Miniconda is the default Python distribution. New users should run "conda init", exit the server, and re-enter the server. Run "conda activate py2" to use Python 2.
2. Keep your home directory smaller than 15 GB. Run "du -sh" in your home directory to see how much space you are taking up.
3. The file server can be accessed on the lab server at "/mnt/Groups/". Backup all data there (especially data on scratch).
4. Use the "nice" command with programs that may take up large amounts of server resources.
5. Most python packages can be installed via "conda install _package-name_".
6. Use the scratch directory for large datasets. It can be accessed at "/mnt/scratch". _DATA ON SCRATCH IS LIABLE TO BE DELETED WITHOUT WARNING IF SPACE ISSUES ARISE. BACK UP ALL DATA._ [More information](https://github.com/RomeroLab/tutorials/wiki/Scratch-Directory).


# Common commands
* "pwd": prints the current working directory
* "ls": lists the files in the current working directory
* "cd _dir_": changes currents directory to _dir_
* "python _script-name_": runs _script-name_ in python


# Moving files to server

## Mac users:
1. Open the terminal.
2. cd to the directory with your file.
3. Type "scp _filename_ _username_@wisc.edu@128.104.116.149:~".
4. _filename_ will appear in your home directory on the server.

## Windows users:
1. Download WinSCP.
2. Follow WinSCP instructions, using "_username_@wisc.edu@128.104.116.149" as     the username and "128.104.116.149" as the server address.
