Mpools have a name and associated configuration parameters.
The following examples demonstrate how to manage these mpool attributes.
These examples continue working with the mpools created in
[prior examples](Create-and-Destroy).

# Mpool Name

The `mpool rename` command renames the specified mpool.  An mpool must be
[deactivated](Activate-and-Deactivate) before it can be renamed.

    $ sudo mpool list
    MPOOL    TOTAL    USED   AVAIL  CAPACITY  LABEL    HEALTH
    mp1      1.00t   1.16g    972g     0.12%    raw   optimal
    mp2      1.20t    632m   1.13t     0.05%    raw   optimal

    $ sudo mpool deactivate mp2
    $ sudo mpool rename mp2 sensorDB
    $ sudo mpool activate sensorDB

    $ sudo mpool list
    MPOOL      TOTAL    USED   AVAIL  CAPACITY  LABEL    HEALTH
    sensorDB   1.20t    632m   1.13t     0.05%    raw   optimal
    mp1        1.00t   1.16g    972g     0.12%    raw   optimal


# Configuration Parameters

The following table defines the most commonly used mpool configuration
parameters.

| Parameter | Header | Description | Default | Modifiable |
| :-- | :-- | :-- | --: | --: |
| `capsz` | CAPSZ | Media block size for capacity media class | 32MB | No |
| `stgsz` | STGSZ | Media block size for staging media class | 32MB | No |
| `uid` | UID | Owner | 0 | Yes |
| `gid` | GID | Group owner | 0 | Yes |
| `mode` | MODE | Mode bits controlling access | 0600 | Yes |
| `label` | LABEL | String value to help identify an mpool | raw | Yes |
| `spare_pct_capacity` | STGSP | % of capacity media class designated as spare | 5 | Yes |
| `spare_pct_staging` | CAPSP | % of staging media class designated as spare | 5 | Yes |


Most mpool parameters can be modified at any time with the `mpool set`
command.  A notable exception is the media block (mblock) size for an
mpool media class, which is set when the mpool is created (`mpool create`)
or a media class is added (`mpool add`).


## Viewing Parameters

The `mpool get` command displays the current mpool parameter values.

    $ sudo mpool get
    MPOOL     LABEL      UID      GID  MODE   RA  STGSZ CAPSZ STGSP CAPSP
    mp1         raw     jdoe     jdoe  0600   32      0    32     0     5
    sensorDB    raw     jdoe     jdoe  0660   32      8    16     5     5



## Modifying Parameters

The `mpool set` command modifies the specified mpool parameter value.

    $ sudo mpool set sensorDB label=Weather_data

    $ sudo mpool get
    MPOOL            LABEL     UID     GID  MODE   RA  STGSZ CAPSZ STGSP CAPSP
    mp1                raw    jdoe    jdoe  0600   32      0    32     0     5
    sensorDB  Weather_data    jdoe    jdoe  0660   32      8    16     5     5


## Best Practices

The appropriate parameter values for an mpool are largely dictated by
the requirements of the application using mpool to store data.

For example, the [HSE](https://github.com/hse-project/hse) storage engine
specifies required mpool parameter values
for `capsz`, `spare_pct_capacity`, `stgsz`, and `spare_pct_staging`.
