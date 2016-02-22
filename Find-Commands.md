# Important-Redhat-CentOS-commands wiki!

***

## Find Commands

To find all files that contain a particular text e.g. all files containing the word oracle

find . -type f | xargs grep -i **oracle** -m 1

To find all files that are larger than 100 MB

du -ah | egrep "^[0-9]{3}M" | more

To find all files that are larger than 1 GB

du -ah | egrep "^[0-9]{1,5}G" | more