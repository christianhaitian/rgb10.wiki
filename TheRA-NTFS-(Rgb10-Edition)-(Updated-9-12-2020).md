![](https://github.com/christianhaitian/rgb10/raw/master/rgb10_hotkeys.png)

For Drastic (NDS emulator)

- Minus (-): screen swap between upper and lower DS screens
- Plus (+): stylus tap
- Joystick: Move the stylus 
- Select: Drastic menu

To exit the emulator, do so through the Drastic menu.

For Pico-8

To exit the system, hit the Start button then Option then select Shutdown.

For PPSSPP (PSP emulator)

- R2: PPSSPP Menu

To exit the emulator, do so through the PPSSPP menu or hit Select and Start together to exit the emulator as well.

# TheRA NTFS RE custom rom for the Powkiddy RGB10 emulation gaming device

# Disclaimer:
**Although this image is based off the work of slaminger and his team, IT IS NOT SUPPORTED BY SLAMINGER OR HIS TEAM.  Do not seek assistance from slaminger as he will not and CAN NOT ASSIST you with this image as the rgb10 is not supported and this image has been customized enough that he CAN NOT ASSIST you with this image.  If you need assistance, get a Odroid Go Advance instead.  Your best possible avenue for support is on the Retro Game Handhelds discord server on the powkiddy-rgb10 channel.  My support for this image will be minimal as well.  I make no guarantee on support or capabilities of this image.  Use at your own risk!**

# Updates, Changes, and Tweaks to the image include the following:
-  The roms folder is on a separate NTFS partition for easy management of roms and bios files from a Windows XP or newer computer without needing a separate program.  Just pop the micro SD card into a card reader and look for the drive letter named EASYROMS and start loading and managing your roms and bios files there.
    - If you don't see a drive letter named EASYROMS when you plug the SD card into a card reader, it's most likely that Windows did not automatically assign a drive letter to that partition on your SD card.  This can be resolved by going to disk management (type disk management in the search bar in Windows 10 and select the first control panel app that comes up at the top as the best match), then going to the SD card with the EASYROMS partition label, then assign a drive letter to the EASYROMS partition by right clicking on the EASYROMS partition and selecting Assign Drive Letter or Change Driver letter and Path, then follow the directions from there.  Once completed, the drive should show up under My Computer.  You typically only need to ever do this once on the Windows machine.
-  Auto expansion of the NTFS partition to fill the rest of the micro SD card.  A 16GB micro SD card or larger is highly recommended for best experience.
-  Updated the global hotkey to the plus(+) button.
-  Remote access services (SSH and Samba) are disabled by default for security.  They can be enabled by going to **Odroid options** and selecting **Enable Remote Services** from the Emulationstation menu.
-  Stability tweak for RTL8812/RTL8811 and RTL8188 wireless chipsets.  (Disabled USB and wireless chip power saving in the respective drivers which causes wifi drops on this chip.  From my personal testing and use, SSH sessions are much more stable now.)
-  (Dreamcast) Flycast xtreme core is available and has it's own menu from named Dreamcast xtreme.  Some games run faster on this core.  The regular Flycast core is available as well as some games don't load on the xtreme core.
-  (Nintendo 64) Default N64 core is Parallel 64.
-  Added Pico-8 support.  Just add the contents of your purchased Raspberry Pi Pico-8 zip to /roms/bios/pico-8 folder and your .png game files to /roms/ports/pico-8 folder then start pico-8 from Ports in emulationstation menu.
- Added support for Quake.  Add add your own pak0.pak and pak1.pak files into the roms/ports/quake/quakepaks folder.
- Added ability to scroll through rom lists using L1 for page up and R1 for page down in Emulationstation.
- Updated PPSSPPSDL to allow exiting by hitting select and start buttons together.
- Moved PPSSPP and Drastic save locations to PSP and NDS roms folders respectively.
-  Added Safarikniv's repo for retroarch (32 bit and 64 bit) for core updates and downloads
- Updated retroarch to version [1.9.0](https://www.libretro.com/index.php/retroarch-1-9-0-released/)
- Disable various systemd services to minimize on stuttering due to unnecessary IO processing
  - rsyslog
  - logrotate
  - journald
  - journal-flush
  - ModemManager
  - polkit
-  Possibly some other tweaks I can't recall.

# Instructions for loading:

**DO NOT MANUALLY EXPAND THE EASYROM NTFS PARTITION AS THIS WILL BE DONE AT FIRST BOOT OF THIS IMAGE.  Manually expanding the NTFS partition prior to the first boot of this distro will cause the distro to hang and not complete the boot up process.  If the partition expansion fails for some reason, you can use tools such as Gparted for linux or Minitool Partition Wizard for Windows to expand the NTFS partition.**

**This image requires a minimum of an 8GB micro SD card.  A 16GB micro SD card or bigger is highly recommended for the best experience!  Do not use low quality or no name brand SD cards.  Those will most likely fail quickly, cause inconsistent emulation performance, or fail in booting up.**  

**It is recommended that you use a good name brand SD card such as Sandisk, Samsung, or PNY.  For a dependable list of good name brand cards, please check this [link](https://www.techradar.com/news/best-sd-and-microsd-memory-cards).**  

**Make sure to buy your SD cards from a trusted retail source.  In the United States of America, Wal-Mart, Best Buy, and Target are good sources.  Online, SD cards shipped and sold by Amazon are best.  Example of such is in this [link](https://www.amazon.com/Samsung-Electronics-microSDXC-Adapter-MB-ME256HA/dp/B08879MG33/ref=sr_1_1?dchild=1&keywords=evo%2Bselect&qid=1596658478&sr=8-1&th=1)**

-  Windows users:  (**Please be sure you do not have Paragon Linux File Systems for Windows installed.  It will cause issues with completing these steps and may corrupt the SD card in the process.**)
   -  Download the image from from one of the links at bottom of this page.        
   -  Uncompress the image with 7zip (Can be downloaded from https://www.7-zip.org/download.html)
   -  Use a program such as USB Image Tool by Alexander Beug (https://www.alexpage.de/usb-image-tool/download/) (Recommended) or Win32DiskImager (Works Fine) (https://sourceforge.net/projects/win32diskimager/) to flash to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
        - **DO NOT USE BALENA ETCHER WITH THIS IMAGE.**  There has been reports of various strange issues and inconsistent performance using Etcher for this image.
   -  Insert into rgb10 and power on the device.
   -  Device will reboot twice as it expands the NTFS partition to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS NTFS partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
   -  Insert the SD card back into rgb10 and power it on if you removed it to load your roms or reboot you device and enjoy!

-  Linux users (Instructions are based on Ubuntu 16.04 as this is the Linux OS I use):
   -  Download the image from from one of the links at bottom of this page.         
   -  Uncompress the image with 7zip (From terminal, you can install this by doing sudo apt-get install p7zip-full p7zip-rar)   
   -  For those with Ubuntu based systems, you can use the Disks app to image to a 8GB micro SD card or larger.  (16GB micro SD card or bigger highly recommended!)
       - If you're using some other flavor of Ubuntu like Xubuntu that doesn't have Disks installed by default, you can install the disks app by typing sudo apt install gnome-disks from terminal.
   -  Insert into rgb10 and power on the device.
   -  Device will reboot twice as it expands the NTFS partition to fill the rest of the micro SD card.
   -  Device is ready once the Emulationstation menu is displayed.
   -  Add the roms to their respective folders in the respective folders on the EASYROMS NTFS partition.
      - This can be accomplished by either using either network connectivity (samba share or ftp) or by shutting down the device (start + power) then inserting the SD card into the computer.
   -  Insert the SD card back into rgb10 and power it on if you removed it to load your roms or reboot you device and enjoy!

### Download Links
Mega - https://mega.nz/file/LVZSnQ4D#FINWI7UwqqHw7VOh9v0RltVMSbCLePqnLMCMADRhhxQ \
Gdrive - https://drive.google.com/file/d/1pdTn9bWW5OQkr8apGFqaPmeix1DTZUcP/view?usp=sharing \
OneDrive - https://1drv.ms/u/s!AmavN31ScHcitgFiHiY-mu7eul8e?e=FFzgW1