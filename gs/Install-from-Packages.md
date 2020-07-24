Mpool user-space components can be installed from release packages
in a few simple steps.
Install using the package manager appropriate for your distro, such as
`yum` for RHEL 7, `dnf` for RHEL 8, or `apt-get` for Ubuntu 18.04.
The examples below use `dnf`.

> Build and install the mpool kernel module from [source](Install-from-Source)
> **before** installing the mpool user-space components from release packages.

# mpool packages

Download and install the latest `mpool` and `mpool-devel`
[packages](https://github.com/hse-project/mpool/releases)
for your distro, which contain the user-space API library, CLI, and header
files for the mpool kernel module.
Package names start with `mpool-X.Y.Z` and `mpool-devel-X.Y.Z`, where
`X.Y.Z` is the version.

For example

    $ sudo dnf install mpool-X.Y.Z*.rpm
    $ sudo dnf install mpool-devel-X.Y.Z*.rpm
