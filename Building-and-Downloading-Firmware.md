In order to download firmware to your Model-T you will need to refer our [JTAG loading page](https://github.com/brewbit/model-t/wiki/Loading-Firmware-via-JTAG).

If you are using the Olimex ARM-USB-TINY-H edit the Makefile in the model-t project and change line 8 to read: `JTAG ?= $(OLIMEX_JTAG)`.  This ensures that the scripts use the driver for the Olimex instead of the J-Link.

**Build / Load Model-T Firmware from Eclipse**
* Open Make Target dialog
* Select model-t drop down

Targets:
* app_mt	
    * builds just the application
* bootloader	
    * builds just the bootloader
* clean               
    * cleans all built files
* download	
    * builds both the application and bootloader and downloads to the model-t via JTAG
* download_app_mt	
    * builds only the application and downloads to the model-t via JTAG
* download_bootloader 
    * builds only the bootloader and downloads to the model-t via JTAG (only need to do once)

**Build / Load Model-T Firmware via Command Line**
* Run `make` to build the software and pass it one of the targets defined above: