# Using lr-reicast on ORA Image
The ORA v1.5 image has lr-reicast as the default emulator for Dreamcast, Naomi and Atomiswave systems. Here's how you can get it running.

# Dreamcast
## Dreamcast BIOS
Place your BIOS files in:

`/home/pigaming/RetroPie/BIOS/dc`

* dc_boot.bin
* dc_flash.bin

[Click here for more information on Dreamcast BIOS and rom setup however remember the username is pigaming for the Odroid and not pi](https://github.com/RetroPie/RetroPie-Setup/wiki/Dreamcast)

| File | Region | md5sum | CRC32 | Comment |
| :--: | :--: | :--: | :--: | :--: |
| dc_boot.bin | World | e10c53c2f8b90bab96ead2d368858623 | 89f2b1a1 | |
| dc_flash.bin | USA | 0a93f7940c455905bea6e392dfde92a4 | c611b498 | |
| dc_flash.bin | Europe | 23df18aa53c8b30784cd9a84e061d008 | b7e5aeeb | |
| dc_flash.bin | Japan | 69c036adfca4ebea0b0c6fa4acfc8538 | 5f92bf76 | |
| dc_flash.bin | Clock Fixed | 2f818338f47701c606ade664a3e16a8a | Hack |
| dc_boot.bin | World | d552d8b577faa079e580659cd3517f86 | |
| dc_boot.bin | Free | d407fcf70b56acb84b8c77c93b0e5327 | 61d5613f | Hack |
| dc_flash.bin | Free | 93a9766f14159b403178ac77417c6b68 | e0d202a2 | Hack |
| dc_boot.bin | Free | d552d8b577faa079e580659cd3517f86 | 558f456e | atreyu187 Hack |
| dc_flash.bin | Free | 74e3f69c2bb92bc1fc5d9a53dcf6ffe2 | bda0e9aa | atreyu187 Hack |


## Dreamcast Roms
Place your `.cdi`, `.gdi`, or `.chd` files in:

`/home/pigaming/RetroPie/roms/dreamcast`

Currently, CHDv4 files are supported. CHDv5 works with some performance issues.

# Atomiswave/Naomi

## Atomiswave/Naomi BIOS

### BIOS Instructions

Download `naomi.zip` BIOS pack that is used for Demul emulator.

Extract `epr-21576g.bin` and rename it as `naomi_boot_jp.bin`. This is the Japanese BIOS. In the same zip file, extract `epr-21577e.bin` and rename it as `naomi_boot_us.bin`. This is the US BIOS.

Place your BIOS files in:

`/home/pigaming/RetroPie/BIOS/dc`

* naomi_boot_jp.bin
* naomi_boot_us.bin

| File | Region | md5sum | CRC32 | Comment |
| :--: | :--: | :--: | :--: | :--: |
| naomi_boot_jp.bin | Japan | 3bffafac42a7767d8dcecf771f5552ba | | |
| naomi_boot_us.bin | USA | 3aad8a5fbbd4f037306bba346a571241 | | |

### BIOS Selector
The ORA v1.5 image has an automatic US or JP BIOS selector. Some games such as `Capcom vs. SNK - Millennium Fight 2000 Pro` will only boot with the JP BIOS. Other games such as `Cannon Spike` will load the US region version with English localization if the US BIOS is used.

By default, the following LST filenames below will load the JP BIOS, otherwise it will load the US BIOS. To get the most recent list, update RetroPie-Setup script. You can choose to use either the long name or Mame naming format for your LST files.

| Long Name | Mame Format |
| :--: | :--: |
| Capcom vs. SNK - Millennium Fight 2000 Pro.lst | cvsgd.lst |
| Chaos Field.lst | cfield.lst |
| Guilty Gear XX #Reload (Rev A).lst | ggxxrl.lst |
| Guilty Gear XX Slash (Rev A).lst | ggxxsla.lst |
| Jingi Storm - The Arcade.lst | jingystm.lst |
| Kurukuru Chameleon.lst | kurucham.lst |
| Mamonoro.lst | mamonoro.lst |
| Melty Blood Act Cadenza.lst | meltybld.lst |
| Melty Blood Act Cadenza (Ver B).lst | meltyb.lst |
| Melty Blood Act Cadenza (Ver B2).lst | meltyba.lst |
| Moeru Casinyo.lst | moeru.lst |
| Psyvariar 2 - The Will To Fabricate.lst | psyvar2.lst |
| Senko No Ronde.lst | senko.lst |
| Senko No Ronde (Rev A).lst | senkoo.lst |
| Senko No Ronde Special.lst | senkosp.lst |
| Shooting Love 2007.lst | sl2007.lst |
| Street Fighter Zero 3 Upper.lst | sfz3ugd.lst |
| Trigger Heart Exelica (Rev A).lst | trgheart.lst |
| Trizeal.lst | trizeal.lst |

### Force JP BIOS

If you want to force the JP BIOS, append the LST filename to include `(Japan)`. It's important to note that `Karous (Japan).lst` will load the JP BIOS while `Karous Japan.lst` will load the US BIOS as its missing `(` and `)` around `Japan`.

## Atomiswave/Naomi Roms

### Rom Formats

You will need roms that worked on nullDC Naomi. These will typically be `.lst`/`.bin` or `.lst`/`.dat` pairs.

Place your `.lst`/`.bin` or `.lst`/`.dat` pairs files in:

`/home/pigaming/RetroPie/roms/naomi` for Naomi 

And

`/home/pigaming/RetroPie/roms/atomiswave` for Atomiswave

If you prefer not to split your roms between Naomi and Atomiswave, either folder will work and launch the game without issue.

**Note:** Mame roms are not supported. Atomiswave to Naomi GD-Rom converted roms are supported.

### LST Files
- [Libretro Official](https://github.com/libretro/reicast-emulator/tree/master/lst)
- [Verified Atomiswave](https://github.com/Retro-Arena/xu4-bins/tree/master/lst-atomiswave)
- [Verified Naomi](https://github.com/Retro-Arena/xu4-bins/tree/master/lst-naomi)
- [Mame Format (Untested)](https://github.com/Retro-Arena/xu4-bins/tree/master/lst)

## Error Codes

If you get an error code during boot, you will need to enter TEST mode. To do this, go to RetroArch RGUI Quick Menu then `Options` and enable `Allow Naomi service buttons`. You can enter TEST mode via L3 button and R3 to cycle thru menu items.

### ERROR 02

Display: THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD.

Resolution: The game isn't compatible with US BIOS, either rename the LST file in the table above or append it with `(Japan)`
****
### CAUTION 51

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Cabinet Type` -> `1Player(s)`

### CAUTION 54

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Monitor Type` -> `Vertical`

## Atomiswave/Naomi Compatibility List

We are working on a compatibility list. In the meanwhile, [refer to this page](https://github.com/libretro/reicast-emulator/issues/136)

### Games with Known Issues
- 18 Wheeler Standard (missing textures)
- 18 Wheeler Deluxe (missing textures)
- Lupin The Third - The Shooting (no audio)
- Melty Blood Actress Again (black screen)
- Outtrigger (control panel issue)
- Sega Clay Challenge (controls issue)
- Spikers Battle (unstable)
- Sports Shooting USA (controls issue)
- The King of Fighters NeoWave (black screen)
- Virtua Tennis (unstable)
- World Series Baseball (unstable)