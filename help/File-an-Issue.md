You can [file an issue](https://github.com/hse-project/mpool/issues)
to report a bug, make a feature request,
or provide feedback on how we can improve mpool or
this Wiki.

When reporting a bug, please attach the output of the following commands.

    $ uname -a
    $ modinfo mpool
    $ dnf list mpool mpool-kmod
    $ dmesg -T | grep -i mpool
    $ sudo mpool get -Tv
    $ sudo mpool list
    $ sudo mpool list -Yv

    