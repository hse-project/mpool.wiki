# Hardware Requirements

Hardware requirements are largely dictated by the mpool client
application and the amount of data stored.
The following are guidelines based on experience with the
[HSE](https://github.com/hse-project/hse) storage engine.

* **CPU**: x86_64; 3.0 GHz or higher; 16 threads or more
* **Memory**: 32 GB or more
* **Storage**: SSD volumes *only*; use NVMe for best performance

For systems with multiple direct-attached SSDs, performance can be
**significantly** improved by configuring the SSDs to be balanced
across NUMA nodes.
Tools like [`lstopo`](https://linux.die.net/man/1/lstopo) can
be helpful in creating and verifying a balanced configuration.


# Operating System Requirements

Linux&reg; 64-bit operating system distribution

* Red Hat&reg; Enterprise Linux&reg; 8.2 (RHEL 8.2)
* Red Hat&reg; Enterprise Linux&reg; 8.1 (RHEL 8.1)
* Red Hat&reg; Enterprise Linux&reg; 7.7 (RHEL 7.7)
* Ubuntu&reg; 18.04.4 LTS

Mpool may build and run on other Linux 64-bit distributions, but
only those listed above have been tested.


# Version Requirements

You must install a supported combination of releases
from the `mpool` and `mpool-kmod` repos.  Please review the
[release notes](Release-Notes) for details.

To further simplify deployment, we are collaborating with the Linux community
to get mpool upstream and into popular distributions.
