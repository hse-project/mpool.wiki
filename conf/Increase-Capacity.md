You can increase the capacity of an mpool by increasing the size
of the volumes associated with its media classes.
It is not possible to reduce the capacity of an mpool.

The following example demonstrates increasing mpool capacity
using the mpools from [prior examples](Create-and-Destroy).
To increase the capacity of an mpool, the client application must be halted,
and the mpool must be [deactivated](Activate-and-Deactivate).


    $ sudo mpool list mp1
    MPOOL    TOTAL    USED   AVAIL  CAPACITY  LABEL    HEALTH
    mp1      1.00t   1.16g    972g     0.12%    raw   optimal

    $ sudo mpool deactivate mp1
    $ sudo lvextend -L+500GB /dev/vg_nvmeSSD/mp1_capacity
    $ sudo mpool activate --resize mp1

    $ sudo mpool list mp1
    MPOOL    TOTAL    USED   AVAIL  CAPACITY  LABEL    HEALTH
    mp1      1.49t   1.16g   1.41t     0.08%    raw   optimal


Note the use of the `--resize` option in the `mpool activate` command.
This is required to extend the capacity of the mpool into the capacity
added to the media class volume.  Without this option, the mpool will
be activated, but the additional capacity will not be accessible.
