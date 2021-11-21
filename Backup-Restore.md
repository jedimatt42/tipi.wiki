# Backup and Restore

## Manual

Generally, you have user files in the `\\tipi.local\TIPI` and `\\tipi.local\PDFS` network shares hosted by the
TIPI's Raspberry PI. Copy the contents of these shares to another device (like your laptop)
and then to restore them, copy them back to the respective shares on after flashing a 
fresh SD card image, and configuring your TIPI for network access.

## (unreleased, still in testing) WebUI

In the Tools menu of the `http://tipi.local:9900/` web-ui you can navigate to the
`Backup & Restore` page. 

From here you can create a single archive that will preserve all the files in
your `\\tipi.local\TIPI` and `\\tipi.local\PDFS` shares. It also will backup your wifi configuration, all of
the settings configured in `PI.CONFIG` (typically via `CALL TIPI`) and your myti99.com settings for things
like `CHATTI`.

This will create backup files, and then you can download them to your local PC. You may also re-upload them
to for restore.

To restore, after uploading, select the listed backup's radio button, and then click the restore button.
The button will remain disabled while restore is in progress. 

Restoring will add and replace files, but it will not remove files.

### (unreleased, still in testing) Restoring from first boot

This mode of Restore presumes you have established network access to the PI after flashing the SD Image. 
There is however another mode of restore, provided your backup fits in the 100Meg headroom you have on
the /boot partition of the sd card. 

After flashing an SD Card for TIPI, you will find there is a boot partion. Copy your `tipi-backup*.tar.gz`
file to this drive (do not rename). When the PI boots, if it sees a tipi backup in /boot, it will 
cosume it, restoring the data in the backup, along with the tipi configuration and the wifi configuration, 
and then reboot the PI. 

