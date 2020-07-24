Mpool can be built and installed from source in a few simple steps.
These instructions cover both the `mpool` and `mpool-kmod` source repos.

When installing the packages built, use the package manager appropriate for
your distro, such as `yum` for RHEL 7, `dnf` for RHEL 8,
or `apt-get` for Ubuntu 18.04.
The examples below use `dnf`.

> Build and install from the `mpool-kmod` repo before the `mpool` repo.


# Prerequisites

To build mpool, you must first install all required prerequisites as specified
in the [release notes](Release-Notes).


# mpool-kmod repo

Clone the latest release tag from the `mpool-kmod`
[repo](https://github.com/hse-project/mpool-kmod/releases),
which contains the mpool kernel module source.
Releases are named `rX.Y.Z`, where `X.Y.Z` is the version.

For example

    $ git clone https://github.com/hse-project/mpool-kmod.git
    $ cd mpool-kmod
    $ git checkout rX.Y.Z

Build and install as follows:

    $ make package
    $ sudo dnf install builds/$(uname -n)/$(uname -r)/rpm/release/kmod-mpool-$(uname -r)-X.Y.Z*.rpm

> For release `r1.7.1` use package path `builds/release/`.

Validate that the kernel module loaded correctly by confirming that `mpool`
appears in the output of the `lsmod` command.  If it does not appear,
try manually loading the kernel module using `sudo modprobe mpool`.

If you update your kernel, you will need to re-build and install the
mpool kernel module.


# mpool repo

Clone the latest release tag from the `mpool`
[repo](https://github.com/hse-project/mpool/releases),
which contains the mpool user-space API and CLI source.
Releases are named `rX.Y.Z`, where `X.Y.Z` is the version.

For example

    $ git clone https://github.com/hse-project/mpool.git
    $ cd mpool
    $ git checkout rX.Y.Z

Build and install as follows:

    $ make package
    $ sudo dnf install builds/$(uname -n)/rpm/release/mpool-X.Y.Z*.rpm
    $ sudo dnf install builds/$(uname -n)/rpm/release/mpool-devel-X.Y.Z*.rpm

> For release `r1.7.1` use package path `builds/release*/`.
