The scratch directory can be accessed at "/mnt/scratch" on the group computational server. Place all large datasets there instead of in your home directory.

### Make a new directory
Users should make a new directory at "/mnt/scratch" when using it for the first time. Run "cd /mnt/scratch", then "mkdir _name_" where _name_ is your uncapitalized first name.

Backup all data you place in the scratch directory. Use the file server at "/mnt/Groups" for permanent storage. DATA ON THE SCRATCH DIRECTORY MAY BE DELETED WITHOUT WARNING.


### Tips on moving your data seamlessly
You can softlink your big files or folders in your home directory to their location on the scratch directory. This way you don't have to change any paths in your programs. 
 
Say you have a big folder or filename called `my_large_data` somewhere in your home directory. 
1. SSH into the group server.
1. Make sure you have a user directory in `/mnt/scratch` (or follow the instructions above) to create one. 
1. Use the `cd` command to change to the folder that contains `my_large_data`
1. Move the file or directory to /mnt/scratch. (Replace `my_name` below with your uncapitalized first name)
   ```shell
   mv my_large_data /mnt/scratch/my_name/
   ```
1. Create a softlink to the moved file or directory. (Replace `my_name` below with your uncapitalized first name)
   ```shell
   ln -s /mnt/scratch/my_name/my_large_data
   ```