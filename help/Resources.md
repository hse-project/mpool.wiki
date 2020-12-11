Resources are available to report a bug, ask a question, or provide feedback
on how we can improve mpool or this Wiki.

# Report a Bug

You can file an [issue](https://github.com/hse-project/mpool/issues)
to report an mpool bug.

When reporting a bug, please attach the output of the following commands.
For package information, use the package manager appropriate for your
distribution, such as `yum` for RHEL 7, `dnf` for RHEL 8, or `apt-get` for
Ubuntu 18.04.  The example below uses `dnf`.

    $ uname -a
    $ modinfo mpool
    $ dnf list | grep mpool
    $ dmesg -T | grep -i mpool
    $ dmesg | egrep '(WARN|BUG|mpc_ioctl)'
    $ sudo mpool get -Tv
    $ sudo mpool list
    $ sudo mpool list -Yv


# Ask a Question

You can ask a question in the
mpool [discussions](https://github.com/hse-project/mpool/discussions)
forum using the **Q&A** category.


# Participate in Discussions

You can discuss all aspects of mpool in the
mpool [discussions](https://github.com/hse-project/mpool/discussions)
forum using the following categories.

* **Q&A** to ask a question
* **Ideas** to recommend a feature or enhancement
* **Show and tell** to talk about your experiences with mpool
* **General** to discuss all other aspects of the project
