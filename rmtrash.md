## Safe deleting via rmtrash

[`rmtrash`](https://github.com/PhrozenByte/rmtrash) and [`trash-cli`](https://github.com/andreafrancia/trash-cli) are installed in the two romeroroot conda distributions *(base)* and *(py2)*. Files are not really deleted when using these commands but moved to a _Trash_ directory that can be cleared later. 

### System Modification
By default `rm` is disabled and replaced with an echo message asking you to use `rmtrash` or the full path `/bin/rm`. This is done by default for all users in `/etc/profile.d/rm.sh`. Individual users can override this behavior by setting their own alias for rm in `~/.bashrc`. 

### Usage
You can also use `del` instead of `rmtrash` if you want to type fewer characters.

```shell
> rmtrash filename  # will delete your file by moving it to the Trash
> trash-list  # will list out everything in the Trash directory
> trash-rm \*  # will clear out the Trash directory (Note: you need the backslash)
> /bin/rm filename  # use the old rm command
```

Example
```shell
> touch somefile  # create a new file
> ls somefile
somefile
> rm somefile 
As a safety precaution use rmtrash, or del, or the full path i.e. /bin/rm somefile
> rmtrash somefile  # this works
> trash-list  # See all files in the trash
2019-09-17 07:12:33 /home/dcosta2@ad.wisc.edu/somefile
> trash-rm somefile  # Clear somefile from the trash
> trash-list  # See if this file was cleared from the trash
```

### Maintenance

Remove all files from the trashcan:
```shell
> trash-empty
```
Remove only the files that have been deleted more than *\<days\>* ago:
```shell
> trash-empty <days>
```

### Caveats
When deleting files from `/mnt/scratch`, `rmtrash` will move the files over to your Trash directory. If these files are large, then this process is slow and it results in large files from `/mnt/scratch` being stored in your home directory. In this case, it is better to use `/bin/rm` and be extra careful. 

### Reverting back to the default behavior
If you like living on the edge and do not want to use `rmtrash`, then in your `~/.bashrc` file add the line
```
unalias rm
```