# Linux directory map

`/bin` holds the essential command binaries that the system needs to boot and to give you a working
shell, such as `ls`, `cp` and `bash`. `/etc` holds the configuration files for the system and its
services, which is why you find things like `/etc/hostname` there and why editing them changes how
the machine behaves. `/home` is where the personal directories of ordinary users live, one folder per
account, and it is where this lab was built. `/root` is the home directory of the root user, kept
separate from `/home` so the administrator's files sit behind root-only permissions. `/tmp` is scratch
space that any user can write to and that the system may clear on reboot, so nothing that matters
should be stored there.
