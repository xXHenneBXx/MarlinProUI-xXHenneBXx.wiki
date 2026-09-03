Welcome to the MarlinProUI-xXHenneBXx wiki!

To document some proof of a working workaround for GD32F303 until a COMPLETE working set of HAL's are built/fixed and proper board pins are made for the GD32.  That being said my workaround works similar to Maple variant, but not maple !! We use the updated native variant of STM32F1 !!

this is my output at USB serial 

--- Terminal on COM15 | 115200 8-N-1
--- Available filters and text transformations: debug, default, direct, hexlify, log2file, nocontrol, printable, send_on_enter, time
--- More details at https://bit.ly/pio-monitor-filters
--- Quit: Ctrl+C | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H
23:41:05.633 > This Boot use for GD32F30XX...
23:41:05.639 > System Boot Version:V1.0.0.2   
23:41:05.639 > System Boot Make Time: 11:25:19:Nov 14 2022   
23:41:05.642 > Contant us:www.creality.com

############
# gd32.ini #
############
For Dev USAGE

[env:GD32F303RE_creality]
extends                     = STM32F103RE_creality
board_build.offset          = 0x7000
board_upload.offset_address = 0x08007000
build_flags                 = ${STM32F103Rx_creality.build_flags}
							  -DMCU_GD32F103RE
                              #-DHXTAL_VALUE=8000000
                              #-DHXTAL_STARTUP_TIMEOUT=0x0500
                              -Os -Wall -ffunction-sections -fdata-sections
                              -Wno-deprecated-declarations
board_build.rename          = update_{date}_{time}.bin



Add env to pins header file 
##########
# pins.h #
##########

#elif MB(CREALITY_V422_GD32_MFL)
  #include "gd32f3/pins_CREALITY_V422_GD32_MFL.h"   // GD32F303RE                           env:GD32F303RE_creality_mfl env:GD32F303RE_creality

Set your configs and platformIO .ini and BUILD!

Confirmed to with with TJC, 
Serial Port  is set to 1
LCD serial port is set to 3