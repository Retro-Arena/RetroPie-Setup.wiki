## Recommended Steps
1. Format the USB drive using FAT32
2. On the root of the USB drive, create a new folder `retropie-mount`
3. Use WinSCP or other SSH tool to transfer all the folders and files from `/home/pigaming/RetroPie` to your Windows PC
4. Use Windows Explorer to transfer all the contents of `RetroPie` to `retropie-mount`. There should be four folders in `retropie-mount` - `BIOS`, `roms`, `retropiemenu`, and `splashscreens`
5. Use Windows Explorer to transfer the rest of your files to the USB drive in their respective folders
6. Safely eject your USB drive and plug in to the Odroid XU4. If it's a USB 3.0 drive, use one of the blue USB ports out front.
7. Reboot the system and it will automatically mount and use the files on the USB drive instead of the SD card.

[Refer to this page for additional information](https://github.com/RetroPie/RetroPie-Setup/wiki/Running-ROMs-from-a-USB-drive)

## Using an NTFS formatted USB Drive
Mounting an NTFS drive has severe performance issues due to the `sync` flag. This flag can be disabled using the command below in the terminal. By disabling the `sync` option, the performance will return to normal.

**Please be advised that this command may cause data loss to your drive in the event of sudden power loss. Proceed with caution.**

Login as `pigaming` then run

`sudo wget -O /etc/usbmount/usbmount.conf https://pastebin.com/raw/9pf9RZez && sudo dos2unix /etc/usbmount/usbmount.conf`

To revert back to original configuration, login as `pigaming` and run

`sudo wget -O /etc/usbmount/usbmount.conf https://pastebin.com/raw/P9TcKGBN && sudo dos2unix /etc/usbmount/usbmount.conf`