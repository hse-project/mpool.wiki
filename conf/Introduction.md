The examples in this section demonstrate how to create and
manage mpool storage using the `mpool` CLI.  In addition to
these examples, the `mpool` CLI also contains embedded help.


# Volumes

Mpool implements an object storage device interface on SSD volumes.
The term *volume* is used generically here to refer to a

* Physical drive or drive partition
* Logical drive, such as a Linux LVM volume, a SAN array volume, or a
cloud storage volume

We recommend using logical volumes when configuring mpools.
Logical volumes provide greater flexibility in managing capacity
and performance, among other benefits.


# Media Classes

Mpool implements the concept of *media classes*, where each media
class corresponds to a different storage volume.
Clients specify a media class when creating an object in an mpool.

Mpool defines two named media classes.  The *capacity* media class is
required, and intended to store the bulk of the objects in an mpool.
The *staging* media class is optional, and intended to store objects
requiring lower latency or higher throughput access than is available
from the capacity media class.

For example, an mpool might be created with a capacity media class
using a volume backed by QLC SSDs, and a staging media class
using a volume backed by 3DXP SSDs.
Clients can take advantage of media classes to optimize performance
and endurance.


# Storage Used in Examples

The mpool examples presented throughout this section use LVM logical volumes.
Specifically, logical volumes created in one of the volume groups

* `vg_nvmeSSD` comprising two high-end NVMe TLC SSDs
* `vg_sataSSD` comprising two value-oriented SATA QLC SSDs

These volume groups were created as follows.

    $ sudo vgcreate vg_nvmeSSD /dev/nvme1n1 /dev/nvme2n1
    $ sudo vgcreate vg_sataSSD /dev/sdb /dev/sdc


# Administration

To execute `mpool` CLI commands you must be a member of sudo user.
