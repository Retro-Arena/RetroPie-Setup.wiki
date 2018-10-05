# Using lr-reicast on ORA Image
The ORA v1.5 image has lr-reicast as the default emulator for Dreamcast, Naomi and Atomiswave systems. Here's how you can get it running.

# Dreamcast
## Dreamcast BIOS
Place your BIOS files in:

`/home/pigaming/RetroPie/BIOS/dc`

* dc_boot.bin
* dc_flash.bin

[Click here for more information on Dreamcast BIOS and rom setup](https://github.com/RetroPie/RetroPie-Setup/wiki/Dreamcast)

## Dreamcast Roms
Place your `.cdi`, `.gdi`, or `.chd` files in:

`/home/pigaming/RetroPie/roms/dreamcast`

Currently, CHDv4 files are supported. CHDv5 works with some performance issues.

# Atomiswave/Naomi

## Atomiswave/Naomi BIOS
Download `naomi.zip` BIOS pack that is used for Demul emulator.

Extract `epr-21576h.bin` and rename it as `naomi_boot_jp.bin`. This is the Japanese BIOS. In the same zip file, extract `epr-21577e.bin` and rename it as `naomi_boot_us.bin`. This is the US BIOS.

Place your BIOS files in:

`/home/pigaming/RetroPie/BIOS/dc`

* naomi_boot_jp.bin
* naomi_boot_us.bin

## Atomiswave/Naomi Roms
You will need roms that worked on nullDC Naomi. These will typically be `.lst`/`.bin` or `.lst`/`.dat` pairs.

Place your `.lst`/`.bin` or `.lst`/`.dat` pairs files in:

`/home/pigaming/RetroPie/roms/naomi` for Naomi 

And

`/home/pigaming/RetroPie/roms/atomiswave` for Atomiswave

If you prefer not to split your roms between Naomi and Atomiswave, either folder will work and launch the game without issue.

**Note:** Mame roms are not supported. Atomiswave to Naomi GD-Rom converted roms are supported.

## Automatic US/JP BIOS Selector
The ORA v1.5 image has an automatic US or JP BIOS selector.

Some games such as `Capcom vs. SNK - Millennium Fight 2000 Pro` will only boot with the JP BIOS. Other games such as `Cannon Spike` will display English localized text if the US BIOS is used.

To ensure the automatic BIOS selector works, ensure your `.lst` file is using Mame rom file naming standards. For example, the `.lst` filename for Capcom vs. SNK - Millennium Fight 2000 Pro should be `cvsgd.lst`. The selector will use the US bios by default unless a JP bios is required for specific roms.

[You can find existing .lst files here](https://github.com/Retro-Arena/xu4-bins/tree/master/lst)

**Note:** These files already follow the Mame rom file naming standards