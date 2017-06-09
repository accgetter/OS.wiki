# OS X El Captain
Version 10.11.6 (15G31)

# du
```
$ man du
```

* find big size files by command.
example;
```
$ cd 'dir you want to know each file size follow'
$ du -sh | grep G           # display dir and size more than Gbyte
$ du -ah | grep '^[0-9.]*G' # display file and size more than Gbyte
``` 