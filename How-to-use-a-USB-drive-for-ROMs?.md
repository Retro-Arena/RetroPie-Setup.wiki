## Recommended Steps
1. Format the USB drive using FAT32
2. On the root of the USB drive, create a new folder `retropie-mount`
3. Use WinSCP or other SSH tool to transfer all the folders and files from `/home/pigaming/RetroPie/roms` to your Windows PC (if you already don't have them there)
4. Use Windows Explorer to transfer all the contents of `RetroPie\roms` to `retropie-mount\roms`. There should be only the `roms` folder in `retropie-mount`
5. Use Windows Explorer to transfer the rest of your files to the USB drive in their respective folders
6. Safely eject your USB drive and plug in to the Odroid XU4. If it's a USB 3.0 drive, use one of the blue USB ports out front.
7. Reboot the system and it will automatically mount and use the files on the USB drive instead of the SD card.

[Refer to this page for additional information](https://github.com/RetroPie/RetroPie-Setup/wiki/Running-ROMs-from-a-USB-drive)

## Using an NTFS formatted USB Drive
Mounting an NTFS drive has severe performance issues and is not supported at this time.