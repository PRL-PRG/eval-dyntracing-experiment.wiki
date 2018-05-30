# Testbed Setup

This page describes the setup of the environment to run the eval-tracing related experiment.

## Server

All is set on `prl3` which is available in FIT VPN.
The machine is administered using [Ansible](https://www.ansible.com/).
The configuration is in [prg-cluster-config](https://github.com/PRL-PRG/prg-cluster-config).

### Access

If you do not have an access, please a PR updating the [prl3 host variables](https://github.com/PRL-PRG/prg-cluster-config/blob/master/host_vars/prl3).

To access add the following into your `~/.ssh/config`:

```
Host prl3
  User <username>
  Hostname 10.200.14.53
```

### Environment

#### Disks

The machine has 4 disks:

```
Filesystem             Size  Used Avail Use% Mounted on
/dev/sda4              2.2T  1.2T  876G  58% /
/dev/nvme0n1           1.9T   38G  1.8T   3% /mnt/nvme0
/dev/nvme1n1           1.9T   33M  1.9T   1% /mnt/nvme1
/dev/mapper/ele_prl_3  5.0T   33M  5.0T   1% /mnt/array
```

- `/mnt/array` is a network storage - should be used for backup.
- `/mnt/nvme{0,1}` are super-extra fast nvme disks - should be the experiments
- `/` is a SSD disk with root filesystem - should not be used

Ideally create a folders:
- `/mnt/array/<username>`
- `/mnt/nvme0/<username>`

as symlinks to your home. For example for the local `~/R` folder.

The `/mnt/nvme0/R` is shared:
- `/mnt/nvme0/R/CRAN/src/contrib` - contains rsynced mirror of CRAN
- `/mnt/nvme0/R/CRAN-extracted` - contains untared packages - their source code
- `/mnt/nvme0/R/x86_64-pc-linux-gnu-library` - contains installed version of a subset of these packages

Since it is shared, we need to make sure we do not step on each others toes with permissions. Everyone shall be in the `r` group (`in_r: yes` in `hosts_vars/prl3`). If you need to create a new directory that shall be shared, **please assign it the `r` group and set the group sticky bit (`chmod g+s <dir>`) so the group permissions gets propagated**. 

#### Running R with all packages

If you just run R (either the installed one or the one with dyntracer) you only get default R packages (with tidyverse and covr -- cf. [r role](https://github.com/PRL-PRG/prg-cluster-config/blob/master/roles/r/tasks/main.yml#L44)).

```R
> .libPaths()
[1] "/usr/local/lib/R/site-library" "/usr/lib/R/site-library"
[3] "/usr/lib/R/library"
> dim(installed.packages())
[1] 119  16
```

To get all, you have to set the `R_LIBS` variable:

```sh
R_LIBS="/mnt/nvme0/R/x86_64-pc-linux-gnu-library/3.5:/usr/local/lib/R/site-library:/usr/lib/R/site-library:/usr/lib/R/library" R
```

which gives the rest:

```R
> .libPaths()
[1] "/mnt/nvme0/R/x86_64-pc-linux-gnu-library/3.5"
[2] "/usr/local/lib/R/site-library"
[3] "/usr/lib/R/site-library"
[4] "/usr/lib/R/library"
> dim(installed.packages())
[1] 10955    16
```

_Note: Eventually we shall move to docker, but not yet._