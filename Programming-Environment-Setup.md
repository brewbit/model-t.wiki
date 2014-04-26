### Eclipse Install

1. [Download & install Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
2. [Download Eclipse from](http://www.eclipse.org)
3. Extract and copy it to Program Files/Eclipse
4. Create a shortcut on your desktop to Eclipse
5. [Install CDT](http://www.eclipse.org/cdt/)

### Software Tools

Download and install the following while also adding them to your [PATH](http://publib.boulder.ibm.com/iseries/v5r2/ic2924/books/5445775168.htm):

#### Windows

1. [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded/+download) latest version
2. Python Items
  * [Python 2.7](http://www.python.org/download/releases/2.7/)
  * [pygame 1.9.2](https://bitbucket.org/pygame/pygame/downloads/pygame-1.9.2a0.win32-py2.7.msi)
  * [pystache](https://s3.amazonaws.com/uploads.hipchat.com/49452%2F333814%2Fcj6PlPIo8F7mGhL%2Fpystache-0.5.3.win32.exe)
  * [Python-protobufs](https://s3.amazonaws.com/uploads.hipchat.com/49452/333815/EnIwDJuDwzL8I7u/protobuf-2.5.0.win32.exe)
3. [Cygwin](http://www.cygwin.com/) Include the following packages:
  * Make (gcc)
  * Google protobufs (libprotobuf-devel)
4. [OpenOCD](https://s3.amazonaws.com/uploads.hipchat.com/49452/333814/DhJFwW8L6t0xG3d/openocd-0.8.0.zip)
5. [Zadig](http://zadig.akeo.ie/)

#### OS X

1. [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded/4.7/4.7-2013-q3-update/+download/gcc-arm-none-eabi-4_7-2013q3-20130916-mac.tar.bz2)
2. Python Items
  * `brew install python && brew link python`
  * `pip install pygame pystache`
  * `pip install pyprotobuf`
3. Protobuf stuff
  * `brew install protobuf`
  
#### Linux (Ubuntu)
1. GNU Tools for ARM Embedded Processors
	* `sudo apt-add-repository ppa:terry.guo/gcc-arm-embedded`
	* `sudo apt-get update`
	* `sudo apt-get install gcc-arm-none-eabi`
2. Python Items
	* `sudo apt-get install python-pip`
	Pystache
	* `sudo pip install pystache`
	Pygame
	* [Compile and install](http://www.pygame.org/wiki/CompileUbuntu)
	Protobufs
	* `sudo apt-get install python-protobuf`	
	* `sudo apt-get install libprotobuf-dev`
3. OpenOCD 0.8.0 
	* [Compile and install](https://sourceforge.net/projects/openocd/files/openocd/)
	* In order to use with jlink:
	    * `sudo apt-get install libusb-1.0.0-dev`
	    * `./configure --enable-jlink`
4. Install drivers for J-Link and buspirate (from model-t directory):
	* `sudo groupadd usbusers`
	* `sudo usermod -a -G usbusers <your username>`
	* `sudo cp scripts/40-persistent-usb.rules /etc/udev/rules.d`
	* `sudo udevadm control --reload-rules`
	

## Dependencies

* [ChibiOS/RT](https://github.com/brewbit/ChibiOS-RT/branches/stable_2.4.x)
* [protobufs](https://github.com/brewbit/brewbit-protobuf-messages)
* [nanopb](http://koti.kapsi.fi/~jpa/nanopb/download/nanopb-0.2.4.tar.gz)

* Download and extract all dependencies along side the Model-T sources. Your source tree should look like:
```
<MODEL_T_BUILD_DIR>
|-- model-t
|-- ChibiOS-RT
|-- nanopb
|-- brewbit-protobuf-messages
```

* Alternatively, you can edit `deps.mk` and point to your dependencies.