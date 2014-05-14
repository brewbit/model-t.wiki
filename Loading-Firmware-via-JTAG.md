### Hardware
In order to load the Model-T via JTAG, you will first need to solder a [5x2, 1.27mm pitch JTAG header](http://www.digikey.com/product-detail/en/GRPB052VWVN-RC/S9015E-05-ND/1786455) to the controller board. [See wiki page for Schematics, BOMs and Tracelayout.](https://github.com/brewbit/model-t/wiki/Model-T-Schematics,-BOMs-and-Trace-Layouts).

Use either of the following two JTAG programmers (or any other JTAG programmer supported by OpenOCD) and a [JTAG 20-10](http://www.google.com/url?q=http%3A%2F%2Fwww.digikey.com%2Fproduct-detail%2Fen%2FARM-JTAG-20-10%2F1188-1016-ND%2F3471401&sa=D&sntz=1&usg=AFQjCNHigrIouW4eEXn9kvwNsd24tzZ0Iw) adapter: 
* [Olimex ARM-USB-TINY-H programmer](https://www.google.com/url?q=https%3A%2F%2Fwww.olimex.com%2FProducts%2FARM%2FJTAG%2FARM-USB-TINY-H%2F&sa=D&sntz=1&usg=AFQjCNGNjdJHqb-GwzHYF-kUyG39gzUgCA)
* [USB-MiniJTAG J-Link](http://www.google.com/url?q=http%3A%2F%2Fwww.hotmcu.com%2Fusbminijtag-jlink-jtagswd-debuggeremula%25E2%2580%258Btor-p-29.html%3FcPath%3D3_25&sa=D&sntz=1&usg=AFQjCNHqLpKS-g6GyY1MHbpAwlwSiz5HFQ)

You'll need to have the Model-T open and powered on in order to program the device.

### Ubuntu

1. Install OpenOCD 0.8.0 
  * [Download the OpenOCD 0.8.0 Source](https://sourceforge.net/projects/openocd/files/openocd/)
  * Configure OpenOCD to one of the two programmers
    * In order to use with the Olimex ARM-USB-TINY-H programmer:
      * `sudo apt-get install libftdi-dev libftdi1`
      * `./configure --enable-ftdi`
    * In order to use with USB-MiniJTAG J-Link:
      * `sudo apt-get install libusb-1.0.0-dev`
      * `./configure --enable-jlink`
    * In the unlikely event you have both programmers:
      * `sudo apt-get install libftdi-dev libftdi1`
      * `sudo apt-get install libusb-1.0.0-dev`
      * `./configure --enable-jlink --enable-ftdi`
  * Build the project with `make`
  * Install the OpenOCD build you just completed with `sudo make install`

2. Set up the permissions for the programmer and buspirate (from model-t directory):
  * `sudo groupadd usbusers`
  * `sudo usermod -a -G usbusers <your username>`
  * `newgrp usbusers` (This is required because new groups don't take effect until you completely log out and back in.  You only need to do this until your first log out and log in)
  * `sudo cp scripts/40-persistent-usb.rules /etc/udev/rules.d`
  * `sudo udevadm control --reload-rules`

### Windows

1. Download [OpenOCD](https://s3.amazonaws.com/uploads.hipchat.com/49452/333814/DhJFwW8L6t0xG3d/openocd-0.8.0.zip), extract, and add to path
2. Download [Zadig](http://zadig.akeo.ie/)
3. Connect the JTAG programmer to your computer. When Windows asks for drivers to be installed, cancel out of the dialog and do not install any recommended drivers. Run [Zadig](http://www.google.com/url?q=http%3A%2F%2Fzadig.akeo.ie%2F&sa=D&sntz=1&usg=AFQjCNFE0aZpbu3mGpWNbyh7P4kM9qBoAQ), and select your programmer from the drop down, there may be 2 listed. Select `WinUSB` for the driver and install for both of your devices in the dropdown.

### Download

You should now be able to connect the JTAG programmer to your Model-T and through the [command line or Eclipse load your custom firmware](https://github.com/brewbit/model-t/wiki/Building-and-Downloading-Firmware).