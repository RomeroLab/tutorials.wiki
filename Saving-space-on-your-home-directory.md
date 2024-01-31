Here are a few tips to declutter your home directory and remove files and directories that are not being used. 


### Find out how much space you are using

This command below tells you how much space you are using in your home directory
```shell
du -sh ~
```

This command below tells you which directories in the home directory are taking up space
```shell
du -sh *

# if we want the directories sorted we can pipe the du output to the sort command
du -sh * | sort -h
```

### Hidden directories

Sometimes there are hidden directories taking up space and they will not show up in the commands above. Some of the common ones can be found below
```shell
du -sh ~/.cache ~/.conda ~/.local/share/Trash
```

If your `Trash` directory is taking up space find out what is in it using the commands
```shell
# list all files in the trash directory
trash-list

# delete trashed files older than seven days
trash-empty 7

# or empty your entire trash directory using
trash-empty
```

If your `.cache` and `.conda` directories are taking up space, then follow the [instructions here](Scratch-Directory#saving-space-on-the-home-directory-advanced-users). 

If you want to find out all the hidden directories taking up space use the command
```shell
du -sh ~/.[^.]* | sort -h
```

### Looking for large files

If you want to find out which individual files are the largest in your home directory, run the command

```shell
find ~ -type f -exec du -ah {} + | sort -h
``` 