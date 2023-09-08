# Getting access to the lab server

1. If you have an Ethernet connection in the Biochemistry buildings, connect with the instructions below and skip step 2.
2. To connect over WiFi or when off-campus you need to get access to the Biochem VPN (and not the Wisc VPN). Someone in your lab will need to request Biochem IT to give you VPN access. The Biochem VPN  is also required to access the Research drive file server. See the [Biochem IT help page](https://uwprod.sharepoint.com/sites/biochem/IT/SitePages/Remote-Access-VPN.aspx) if you need help figuring out how to configure and connect the the Biochem VPN.
3. If you are on campus Wifi you must use the `eduroam` wifi to access the group server

# Accessing the server

**Note 1**: You must be in a UW Biochemistry building connected via ethernet or using the `eduroam` wifi network. Use the BioChem VPN when off-campus to access. 

**Note 2**: 1. Once you are logged in for the first time type `conda init` and then exit the server by typing `exit`. This command does a one time setup for your account. Then you can log in again and use the server

## Mac users:
1. Open the terminal.
1. Type `ssh username@wisc.edu@128.104.116.149` where _username_ is your UW Madison NetID.
1. Enter your password at the prompt.

## Windows using SecureCRT:
*Note - This is the UW-Madison recommended software to connect to the terminal.
1. Download and install SecureCRT (under Utilities -> Vandyke) from the UW-madison software library (https://software.wisc.edu/cgi-bin/ssl/csl.cgi).
2. Under the `File` tab, click Quick connect (Or Alt+Q). In the open wizard (shown below), Enter Hostname `128.104.116.149` or `romero-1.biochem.wisc.edu` for the CPU server and `128.104.116.148` or `romero-2.biochem.wisc.edu`for the GPU server. Enter `username@wisc.edu` under username and click connect.
3. You are now connected and can access this server from your sessions anytime opening up SecureCRT in the future.   

<img src="https://github.com/RomeroLab/tutorials/blob/master/images/SecureCRT.jpg" alt="PuTTy image" width="400">

## Windows using PuTTY:
1. Download PuTTy or enable the windows native ssh client.
2. Follow the instructions for the chosen ssh program, using `username@wisc.edu` as the username and `128.104.116.149` as the server address. A combined username and server address would be `username@wisc.edu@128.104.116.149`. For PuTTy you have to type the combined username and server address in the red box as shown below 

<img src="https://github.com/RomeroLab/tutorials/blob/master/images/putty.png" alt="PuTTy image" width="200">

# General Guidelines
1. Python 3 via Miniconda is the default Python distribution. New users should run `conda init`, exit the server, and re-enter the server. 
1. Keep your home directory smaller than 15 GB. Run `du -sh ~` in your home directory to see how much space you are taking up.
1. The file server can be accessed on the lab server at `/mnt/rdrive/`. Backup all data there (especially data on scratch).
1. Use the `nice` command with programs that may take up large amounts of server resources.
1. Use the `screen` command to run programs in the background
1. Most python packages can be installed via "conda install _package-name_".
1. Use the temporary storage scratch directory for large datasets. It can be accessed at `/mnt/scratch`. _DATA ON SCRATCH IS LIABLE TO BE DELETED WITHOUT WARNING IF SPACE ISSUES ARISE. BACK UP ALL DATA._ [More information](https://github.com/RomeroLab/tutorials/wiki/Scratch-Directory).


# Common commands
* `pwd`: prints the current working directory
* `ls`: lists the files in the current working directory
* `mkdir dir`: make a new directory called _dir_
* `cd dir`: changes currents directory to _dir_
* `python script.py`: runs a python file named script.py in python
* `du -sh ~`: finds current home directory usage


# Moving files to server

## Mac users:
1. Open the terminal.
2. cd to the directory with your file.
3. Type `scp filename username_@wisc.edu@128.104.116.149:` (Don't forget the colon at the end of the command)
4. filename will appear in your home directory on the server.

## Windows users:
1. Download WinSCP.
2. Follow WinSCP instructions, using `username@wisc.edu@128.104.116.149` as the username and `128.104.116.149` as the server address.
