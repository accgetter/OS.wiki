Linux version 2.6.32-642.3.1.el6.centos.plus.x86_64 (mockbuild@worker1.bsys.centos.org) (gcc version 4.4.7 20120313 (Red Hat 4.4.7-16) (GCC) ) #1 SMP Tue Jul 12 18:28:07 UTC 2016



# tar
display disk usage statistics  

> Linux version 2.6.32-642.3.1.el6.centos.plus.x86_64 (mockbuild@worker1.bsys.centos.org) (gcc version 4.4.7 20120313 (Red Hat 4.4.7-16) (GCC) ) #1 SMP Tue Jul 12 18:28:07 UTC 2016

```
$ man tar
```

## Example; 
### Compress large file
* first

    ```
    $ cd 'dir you want to know each file size follow'
    ``` 
* display dir and size more than Gbyte

    ```
    $ du -sh | grep G
    ``` 
* display file and size more than Gbyte

    ```
    $ du -ah | grep '^[0-9.]*G'
    ``` 