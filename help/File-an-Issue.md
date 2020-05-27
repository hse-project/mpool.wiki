You can [file an issue](https://github.com/hse-project/mpool/issues)
to report a bug, make a feature request,
or provide feedback on how we can improve mpool or
this Wiki.

When reporting a bug, please attach the output of the following commands.
For package information, use the package manager appropriate for your
distribution, such as `yum` for RHEL 7 or `dnf` for RHEL 8.

    $ uname -a
    $ modinfo mpool
    $ dnf list mpool kmod-mpool
    $ dmesg -T | grep -i mpool
    $ sudo mpool get -Tv
    $ sudo mpool list
    $ sudo mpool list -Yv

    