Mpool user-space components can be installed from release packages
in a few simple steps.

> Follow the [instructions](Install-from-Source) to install all dependencies
> for your platform, and to build and install the mpool kernel module from
> source,  **before** installing the mpool user-space components from
> release packages.

# Download mpool Packages

Download the latest `mpool` and `mpool-devel`
[packages](https://github.com/hse-project/mpool/releases)
for your distro, which contain the user-space API library, CLI, and header
files for the mpool kernel module.
RPM package names start with `mpool-X.Y.Z` and `mpool-devel-X.Y.Z`,
and Debian package names start with `mpool_X.Y.Z` and `mpool-devel_X.Y.Z`,
where `X.Y.Z` is the version.

# Install mpool Packages

Install the mpool packages for your platform as follows.

## RHEL 7

    $ sudo yum install mpool-X.Y.Z*.rpm
    $ sudo yum install mpool-devel-X.Y.Z*.rpm

## RHEL 8

    $ sudo dnf install mpool-X.Y.Z*.rpm
    $ sudo dnf install mpool-devel-X.Y.Z*.rpm

## Ubuntu 18.04

    $ sudo apt-get install mpool_X.Y.Z*.deb
    $ sudo apt-get install mpool-devel_X.Y.Z*.deb
