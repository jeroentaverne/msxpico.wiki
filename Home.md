👋 Hi, I’m Jeroen Taverne.

If someone wants to start selling or producing MSX Pico cartridges, please send me an email: msxpico@gmail.com

I have created a multipurpose cartridge for MSX computers.
This cartridge is completely software defined; no FPGA or CPLD is involved.
It's based on a Raspberry Pi Pico (RP2040) clone with 16MB FLASH memory and 256kB RAM.

<img alt="MSX Pico cartridge" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_1.jpg" height="150"/>
<img alt="multi color cartridges" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_9.jpg" height="150"/>

**Firmware releases: https://github.com/jeroentaverne/msxpico/releases**

**Release notes: https://github.com/jeroentaverne/msxpico/blob/main/ReleaseNotes.txt**

**For demos running on real hardware check: https://www.youtube.com/@MSXPico**

💡 See also another project of mine, the [MSX USB keyboard interface](https://github.com/jeroentaverne/msx_keyboard_interface).  

# MSX Pico cartridge features

- 3D printed cartridge case in available colors
- PCB with gold-plated contacts.
- Built-in menu
- 16MB FlashROM
- Stereo 3.5mm audio output
- FM-PAC sound & SRAM emulation
- Konami SCC/SCC+ sound emulation
- Dual PSG sound emulation
- MP3 player
- Volume (all devices) & mono/stereo (MP3/WAV) setting
- MicroSD card slot
- USB-C connector for software update
- RGB status LED
- Optional MIDI output (connector and cable not included)
- Nextor 2.1.2 built in
- up to 224kB RAM mapper
- ROM files up to 15MB supported
- DSK files up to 720kB supported (multi disk support is in development)
- ASCII 8/16, Konami 4/5/Ultimate & NEO mapper support, with mapper detection
- For MSX2, MSX2+, Turbo-R computers
- Works on most MSX1 computers (VG8020/00 has an issue)
- [Sony XV-T550](https://www.msx.org/wiki/Sony_XV-T550) support
- Basic-Kun _or_ Wi-Fi

**Features can be enabled/disabled in the configuration screen of the built-in menu**

**For questions, ideas and orders please contact: msxpico@gmail.com**

# Known issues
* 7MHz not guaranteed to work
* does not work properly on VG8020/00
* SCC+ detection not supported for MegaRAM

# Operation
Never insert or remove the cartridge when the MSX is powered on!

In many configurations, MSX Pico uses an internal slot expander.
The built-in menu will notify you if MSX Pico is inserted into a physical slot expander but must instead be inserted into a main slot.

## Built-in menu
After inserting the cartridge and power up a selection menu is shown on screen. 
All these items can be started without a SD card inserted. 
For help with Nextor please check the [Nextor user manual](https://github.com/Konamiman/Nextor/blob/v2.1/docs/Nextor%202.1%20User%20Manual.md).

By pressing the right cursor key the SD card contents is shown.
Press the left cursor key or <BS> to go back to the selection menu.

<img alt="Selection menu" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_4.jpg" height="150"/>

## SD card contents screen
In this screen the following file types can be started:

-	.ROM files (support for standard ROMs, ASCII 8, ASCII 16, Konami without SCC and Konami with SCC sound)
-	.DSK single disk files up to 720kB (for multi disk support please use Nextor together with Sofarun)
-	.MP3 and .WAV files (48 kHz max)

💡 Pro tip: create a file `startdir.txt` in the root directory with as contents the full name of a directory to select by default. 

<img alt="SD menu" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_5.jpg" height="150"/>

## Controls
* Page up/down using shift+up/down
* Search by pressing first letter of name
* Select an item with Enter or Space
* Press \<ESC> key to continue normal booting
* Press W key to save settings
* Press Home to show the help screen
* Press SHIFT+Home to enter configuration screen
* Press SHIFT+E to erase ROM catalog (after confirmation)
* Press \<INS> key to reboot to enable select sound device configuration

A joystick is also supported: button A=space, button B=ESC.

SD menu only:
* Files can be deleted with \<DEL> (after confirmation)
* Press \<BS> key to go one directory up
* Press \<SELECT> key to switch file and size sorting
* Press '1'-'9','0' to select partition number 1 through 10

## Game start screen
When starting a ROM, the mapper type is auto detected (best effort). 
It is possible to override the selected mapper.
Frequency 50 or 60Hz can be selected.

<img alt="MSX Pico cartridge" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_7.jpg" height="150"/>

## Starting ROMs larger than 6MB
By default, maximum 6MB is available in the FlashROM for starting ROMs from the SD card.

To run larger ROMs, press E in the built-in menu and confirm.
This erases 9MB of predelivered ROM catalog.
ROMs up to 15MB can then be started.
(The remaing 1MB contains MSX Pico firmware and system ROMs, e.g., Nextor.)
Only the [NEO Mapper](https://aoineko.org/msxgl/index.php?title=NEO_mapper) supports ROMs this large.

To regain the ROM catalog, reflash a new `.uf2` Release.
💡 Doing this too often will wear down the FlashROM.

## Help screen
Help page is shown by pressing the <HOME> key.

<img alt="MSX Pico cartridge" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_6.jpg" height="150"/>

The latest firmware also shows versions of MSXPico hardware ("HW") and firmware ("SW"), and main cartridge slot.

## Configuration screen
Configuration screen is shown with SHIFT+Home.

The following items can be configured:
* Built in Konami Gamemaster2: enable/disable
* Frequency: 50Hz, 60Hz, default
* Sound device enable/disable:
  * MIDI
  * PSG1
  * PSG2
  * FM-PAC (requires reboot)
* SCC+ detection enable/disable
* MP3 mono mixing on/off
* Volume control:
  * PSG1 and PSG2
  * SCC+
  * FM-PAC
  * MP3
* Show sound level with RGB LED on/off
* Front RGB LED on/off
* Show flashROM entries or SD files at start
* Exit with <SHIFT>+<ESC> or <ESC>
* Turbo-R mode on/off
* Speed improvement on/off (experimental!)
* Sony XV-T550 support on/off
* Wi-Fi on/off (experimental; requires new hardware)

## Sorting
Switch between alphabetic and size sorting with SELECT key.

## Extra RAM
With some options, e.g., Nextor, an extra RAM memory mapper is available.
The size depends on whether SCC+ and/or FM-PAC are enabled in the configuration screen.

## RGB LED
The RGB LED can be enabled or disabled in the configuration screen.

* Purple when connected via USB-C for software update
* Green steady when software update is finished
* Green blink when SD card is accessed when Nextor is used
* Red blink when MSX is reset
* Blue blink when MIDI data is sent
* White fading when audio is playing

## MIDI output
The MIDI output is optional; an additional connector needs to be soldered into the cartridge. 
When the MSX Pico supports MIDI out, it needs to be enabled in the configuration screen.

The _connector pinout_ is compatible with Midi PAC. See [instructions for soldering a cable](midicable.jpg).
The _hardware (I/O) interface_ is implemented equal to OCM-PLD; a subset of MSX-MIDI.

Midry v1.06 can be used to play MIDI files.
Select MSX-MIDI (`/I5`).

💡 Tip: in the built-in menu, press M to start a MIDI test.

## Dual PSG emulation
Dual PSG is supported.
Vgmplay and some games can use this feature.
The second PSG is connected to I/O ports $10 and $11.
It does not support detection - enabling IN support from Pi Pico would slow down the Z80.

## FM-PAC emulation
The FM-PAC emulation needs to be enabled in the configuration screen.
When the FM-PAC is enabled, it's also possible to use the load/save feature of the FM-PAC in games started from SD card.
SRAM data will be saved to SD using the `.sav` file extension. It is not possible to use it with real disks.

## SCC+ emulation
The SCC+ emulation currently involves the sound chip only.
Konami ROMs will work without any modifications.
VGMPLAY and SOFARUN can detect the SCC+ without any issues.
To be able to detect the SCC+ properly by for instance SD Snatcher, a modified version of game needs to be used.
This might also apply to other games or demos.

## MP3 & WAV playback
MP3 & WAV files in mono or stereo with a maximum sample rate of 48kHz can be played back.

When music is playing, the following keys are supported:
* BS or ESC: stop music & go back
* Space or Enter: next song
* Tab: normal boot; music will continue playing

<img alt="music playback" src="https://github.com/jeroentaverne/msxpico/blob/main/media/msxpico_8.jpg" height="150"/>

## Audio DAC
The 8-bit audio DAC is connected to I/O ports $0A (Music Module) and $91 (printer port).

## Mono/Stereo
All MSX audio devices produce mono audio, i.e., the same signal on left and right channel on the 3.5mm audio jack.

MP3/WAV playback can be set to mono or stereo.
Mono is recommended when connecting your speaker to the MSX (and not the cartridge's audio jack); 
only the right channel is fed back from the MSX Pico cartridge to the MSX.

## Konami Gamemaster 2
The Gamemaster 2 implementation can be used to set stage and players (lives). Saving games can currently only be done to a real floppy disk, not to SD card.

## MGSPICO
MSX Pico supports being inserted in an [https://github.com/cliffgraph/MGSPICO](MGSPICO) for music playback.

## Wi-Fi
MSX Pico with Wi-Fi option supports all Wi-Fi tools that are written using the [UNAPI specification](https://github.com/Konamiman/MSX-UNAPI-specification). 
Examples are `telnet`, `hubg` and `wget`.
For more information about UNAPI tools please check [MSX HUB](https://msxhub.com/start).

Select 'Wi-Fi Setup' in the menu to connect to a Wi-Fi access point. 
It's also possible to change the clock settings, so the internal RTC is synchronized with a NTP server.

Select the 'Wi-Fi telnet' menu item to directly start a telnet client.

Also check the [Wi-Fi/internet related videos from Oduvaldo](https://www.youtube.com/@ducasp/videos), who helped me to integrate Wi-Fi in MSX Pico.

<img alt="Wi-Fi setup" src="https://github.com/jeroentaverne/msxpico/blob/main/media/wifi1.jpg" height="150"/>
<img alt="Wi-Fi setup" src="https://github.com/jeroentaverne/msxpico/blob/main/media/wifi2.jpg" height="150"/>
<img alt="Wi-Fi setup" src="https://github.com/jeroentaverne/msxpico/blob/main/media/wifi3.jpg" height="150"/>
<img alt="Hubg" src="https://github.com/jeroentaverne/msxpico/blob/main/media/hubg.jpg" height="150"/>
<img alt="Telnet" src="https://github.com/jeroentaverne/msxpico/blob/main/media/telnet.jpg" height="150"/>

## Software update
This flashes max 10MB of FlashROM, including the firmware, built-in menu, Nextor and ROM catalog.

- Download [latest .uf2 update file](https://github.com/jeroentaverne/msxpico/releases)
- Turn off MSX
- Remove MSX Pico from MSX, or keep it inserted - both options are safe
- Connect MSX Pico to a Windows/macOS/Linux computer using a USB-C cable
- RGB LED should turn PURPLE
- An extra USB drive shows up in explorer/finder
- Copy the .uf2 update file to the USB drive
- Updating will start - this takes a few minutes
- After updating the RGB LED will turn GREEN

## Creating a bootable SD card
- Insert MSX Pico into MSX
- Power on the MSX
- Select Nextor
- Insert new SD card into MSX Pico
- In BASIC type: `call fdisk`
- Select the SD card
- Delete all partitions by pressing D key
- Create at least one new partition by pressing A key
- Write the partition(s) by pressing W key
- Power off the MSX
- remove SD card and insert it into a Windows/macOS/Linux computer
- Copy the contents of [`msxpico_sd.zip`](https://github.com/jeroentaverne/msxpico/blob/main/msxpico_sd.zip) to the first partition of the SD card

💡 Nextor supports FAT12 and FAT16 partitions - maximum 32MB and 4GB respectively.
FAT32, exFAT or other formats are _not_ supported.

## Slot expander details
In most configurations, MSX Pico enables an internal slot expander.

Subslot usage:
* 0 (page 1, A8 mapper): Nextor
* 0 (page 2, K5 mapper): SCC+
* 1 (page 1): FM-PAC
* 2 (page 1): Basic-Kun or Wi-Fi BIOS depending on menu selection
* 2 (page 2): Telnet ROM when selected in menu
* 3 (all pages): RAM mapper

Note: 
* Depending on the selected configuration, some of these functions might be disabled. Assigned subslot is always the same.
* Nextor and SCC+ share subslot 0!
* When _only_ Nextor and SCC+ are enabled, the slot expander is disabled.
