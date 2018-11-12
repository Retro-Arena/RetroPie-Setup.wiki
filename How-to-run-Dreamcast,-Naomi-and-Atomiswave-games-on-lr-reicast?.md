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

Currently, CHDv4 files are supported. CHDv5 is supported with some audio looping issues.

# Atomiswave/Naomi

## Atomiswave/Naomi BIOS

### BIOS Instructions

Download the Mame BIOS pack. Inside the `naomi.zip` file:

* Extract `epr-21576g.ic27` and rename it as `naomi_boot_jp.bin`. This is the Japanese BIOS.
* Extract `epr-21577e.ic27` and rename it as `naomi_boot_us.bin`. This is the US BIOS.

Place your BIOS files in:

`/home/pigaming/RetroPie/BIOS/dc`

* naomi_boot_jp.bin
* naomi_boot_us.bin

| File | Region | md5sum | CRC32 | Comment |
| :--: | :--: | :--: | :--: | :--: |
| naomi_boot_jp.bin | Japan | 3bffafac42a7767d8dcecf771f5552ba | | |
| naomi_boot_us.bin | USA | 3aad8a5fbbd4f037306bba346a571241 | | |

For Mame style roms, in addition to the two bin files above, you will need:

* awbios.zip
* airlbios.zip
* f355bios.zip
* f355dlx.zip
* hod2bios.zip
* naomi.zip
* naomigd.zip

### BIOS Selector
The ORA v1.5 image has an automatic US or JP BIOS selector. Some games such as `Capcom vs. SNK - Millennium Fight 2000 Pro` will only boot with the JP BIOS. By default, the following filenames below will load the JP BIOS, otherwise it will load the US BIOS. To get the most recent list, update RetroPie-Setup script.

Long Name Format (.bin)
* Capcom vs. SNK - Millennium Fight 2000 Pro.bin
* Guilty Gear XX #Reload (Rev A).bin
* Guilty Gear XX Slash (Rev A).bin
* Jingi Storm - The Arcade.bin
* Kurukuru Chameleon.bin
* Mamonoro.bin
* Melty Blood Act Cadenza.bin
* Melty Blood Act Cadenza (Ver B).bin
* Melty Blood Act Cadenza (Ver B2).bin
* Moeru Casinyo.bin
* Psyvariar 2 - The Will To Fabricate.bin
* Senko No Ronde.bin
* Senko No Ronde (Rev A).bin
* Senko No Ronde Special.bin
* Shooting Love 2007.bin
* Street Fighter Zero 3 Upper.bin
* Trigger Heart Exelica (Rev A).bin
* Trizeal.bin

Mame Format (.bin or .zip for actual Mame roms)
* ausfache
* azumanga
* bdrdown
* chocomk
* cvsgd
* derbyoc
* derbyoc2
* dybb99
* dybbnao
* ggram2
* ggxxac
* ggxxrl
* ggxxrlo
* ggxxsla
* ikaruga
* inunoos
* jingystm
* kurucham
* lupinsho
* luptype
* mamonoro
* marstv
* mbaa
* mbaao
* meltyb
* meltybld
* meltyblo
* meltybo
* moeru
* psyvar2
* qmegamis
* quizqgd
* radirgy
* radirgyn
* radirgyo
* rhytngk
* senko
* senkoo
* shangril
* shikgam2
* sl2007
* ss2005
* ss2005o
* starseek
* suchie3
* takoron
* tduno
* tetkiwam
* trgheart
* trghearto
* trizeal
* undefeat
* usagiym
* zunou

### Force JP BIOS

If you want to force the JP BIOS, append the BIN filename to include `(Japan)`. It's important to note that `Karous (Japan).bin` will load the JP BIOS while `Karous Japan.bin` will load the US BIOS as its missing `(` and `)` around `Japan`. Do not rename your `.zip` Mame roms as they will not load.

## Atomiswave/Naomi Roms

### Rom Formats

With the most recent update to the core via binary or source, `.lst` files are **no longer required**. Direct loading of `.bin` or `.dat` files is supported.

For cleanliness, from your atomiswave or naomi roms folder, delete all `*.lst` files and delete all `*.nvmem` files. To ensure previous game assignments will continue to work, rename all `*.lst.eeprom` files to `*.bin.eeprom` or `*.dat.eeprom` or `*.zip.eeprom` (depending on the file extension of your rom).

Mame roms are supported if you update the core from source. Mame roms that uses `chd` files are **not yet supported.**

Place your `.bin`, `.dat`, or `.zip` files in:

`/home/pigaming/RetroPie/roms/naomi` for Naomi 

And

`/home/pigaming/RetroPie/roms/atomiswave` for Atomiswave

If you prefer not to split your roms between Naomi and Atomiswave, either folder will work and launch the game without issue.

## Error Codes

If you get an error code during boot, you will need to enter TEST mode. To do this, go to RetroArch RGUI Quick Menu then `Options` and enable `Allow Naomi service buttons`. You can enter TEST mode via L3 button and R3 to cycle thru menu items.

### ERROR 02

Display: THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD.

Resolution: The game isn't compatible with US BIOS, either rename the BIN file in the table above or append it with `(Japan)`
****
### CAUTION 51

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Cabinet Type` -> `1Player(s)`

### CAUTION 54

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Monitor Type` -> `Vertical`

## Atomiswave/Naomi Compatibility List

[Click here for the Atomiswave-Naomi Compatibility list for the XU4 only!](https://docs.google.com/spreadsheets/d/1DAFY-dUV4UgJVQ7_f3c-xo9gKSroeOID-f6rQksi0p0)