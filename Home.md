Welcome to the bin wiki!

Thank you for the kind welcome!

Below are Linux bash or perl programs in my bin directory that I find useful
### backup

**Usage**:  `backup filename`

this will make a copy of a file named `filename-timestamp` in the same directory using cp -p. Useful for when you make a change to a script and it breaks everything and you forgot exactly what you changed. I suppose using github prevents that but the backup command is a simple way to revert. This description took longer than it took to write the backup script.

### backupdir

**Usage**: `backupdir directory`

this script will tarball a directory and send it to $HOME/tarballs. If $HOME/tarballs does not exist the script will fail until you make it manually with mkdir.  Could have made it automatically but chose not to.

Useful for backing a directory quickly without having to write the tar command and think of a name and where to store it. I always have the directory ~/tarballs as part of scheduled backups.

### ipstatus

`ipstatus`

This script simply does this: `cat /proc/sys/net/ipv4/ip_forward`

Much easier than typing that out and I always forget where that file is.

### ipon

This script turns ip forwarding on.

### ipoff
 
This script turns ip forwarding off. These three scripts probably could have been in one with arguments but whatever.

### chkconfig

The old chkconfig Linux command because I still haven't gotten used to systemctl but probably should get with the program because resistance is futile.

### clean
**Usage:**  `clean filename`

This script converts all Unicode characters in a file to simple ASCII. The filename gets clobbered so be careful. Unicode characters complicate text searching.




***

That is all for now.
__
[this is a link](baseball-handbook.com)
# this is a header 1
## header 2
### header 3