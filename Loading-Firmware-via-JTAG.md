### Hardware
In order to load the Model-T via JTAG, you will first need to solder a [5x2, 1.27mm pitch JTAG header](http://www.digikey.com/product-detail/en/GRPB052VWVN-RC/S9015E-05-ND/1786455) to the controller board. [See wiki page for Schematics, BOMs and Tracelayout.](https://github.com/brewbit/model-t/wiki/Model-T-Schematics,-BOMs-and-Trace-Layouts).

* A JTAG programmer. We currently support the following JTAG programmers (although any programmer supported by OpenOCD could be used with some small makefile tweaks):
  * [Olimex ARM-USB-TINY-H programmer](https://www.google.com/url?q=https%3A%2F%2Fwww.olimex.com%2FProducts%2FARM%2FJTAG%2FARM-USB-TINY-H%2F&sa=D&sntz=1&usg=AFQjCNGNjdJHqb-GwzHYF-kUyG39gzUgCA)
  * [USB-MiniJTAG J-Link](http://www.google.com/url?q=http%3A%2F%2Fwww.hotmcu.com%2Fusbminijtag-jlink-jtagswd-debuggeremula%25E2%2580%258Btor-p-29.html%3FcPath%3D3_25&sa=D&sntz=1&usg=AFQjCNHqLpKS-g6GyY1MHbpAwlwSiz5HFQ)
  * [ST-LINK/V2](http://www.st.com/web/catalog/tools/FM146/CL1984/SC724/SS1677/PF251168?sc=internet/evalboard/product/251168.jsp)
* A [JTAG 20 pin to 10 pin](http://www.google.com/url?q=http%3A%2F%2Fwww.digikey.com%2Fproduct-detail%2Fen%2FARM-JTAG-20-10%2F1188-1016-ND%2F3471401&sa=D&sntz=1&usg=AFQjCNHigrIouW4eEXn9kvwNsd24tzZ0Iw) adapter

You will need to set the `JTAG` environment variable to either `jlink`, `stlink`, or `olimex` in order to load code and debug.

### Ubuntu

1. Install OpenOCD 0.8.0 
  * `sudo apt-get install openocd`

2. Set up the permissions for the programmer and buspirate (from model-t directory):
  * `sudo groupadd usbusers`
  * `sudo usermod -a -G usbusers <your username>`
  * `newgrp usbusers` (This is required because new groups don't take effect until you completely log out and back in.  You only need to do this until your first log out and log in)
  * `sudo cp scripts/40-persistent-usb.rules /etc/udev/rules.d`
  * `sudo udevadm control --reload-rules`

### Windows

1. Download [OpenOCD 0.8.0](http://www.freddiechopin.info/en/download/category/4-openocd), extract, and add to path
2. Download [Zadig](http://zadig.akeo.ie/)
3. Connect the JTAG programmer to your computer. When Windows asks for drivers to be installed, cancel out of the dialog and do not install any recommended drivers. Run [Zadig](http://www.google.com/url?q=http%3A%2F%2Fzadig.akeo.ie%2F&sa=D&sntz=1&usg=AFQjCNFE0aZpbu3mGpWNbyh7P4kM9qBoAQ), and select your programmer from the drop down, there may be 2 listed. Select `WinUSB` for the driver and install for both of your devices in the dropdown.

### Download

You should now be able to connect the JTAG programmer to your Model-T and through the command line or Eclipse [load your custom firmware](https://github.com/brewbit/model-t/wiki/Building-and-Downloading-Firmware).