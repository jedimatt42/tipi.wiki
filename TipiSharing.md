# Sharing the TIPI filesystem with multiple Raspberry PIs

To share the TIFILES between multiple TIPIs in your home network, you will need to mount the TIPI share from one PI onto another over the network. The TIPI sd-image shares the `/home/tipi/tipi_disk` folder as the share `TIPI` automatically.

## Setting up automatic mount of network share

We only have to configure the PI that will the source filesystem. In the example, the PI connected to my primary TI-99/4A with the files I want to share has the hostname `tipi4a`. In the examples below, it is referred to as `tipi4a.local`. You can change the hostname of a PI with `raspi-config`.

The mount of a network share requires credentials or the mount process will stall. Create the credentials file as `/home/tipi/.smb` with the following contents:

```
user=tipi
password=tipi
```

Configure the system to mount the network share overtop the local filesystem. Add the following line to `/etc/fstab`:

```
//tipi4a.local/TIPI     /home/tipi/tipi_disk    cifs    credentials=/home/tipi/.smb,uid=0,iocharset=utf8,noperm 0 0
```

Alternatively, if you prefer to add the remote filesystem as a sub-directory within you might create the target directory such as:

```bash
mkdir /home/tipi/tipi_disk/TIPI4A
```

And then use that as the destination folder in the `/etc/fstab` mount information such as:

```
//tipi4a.local/TIPI     /home/tipi/tipi_disk/TIPI4A    cifs    credentials=/home/tipi/.smb,uid=0,iocharset=utf8,noperm 0 0
```

