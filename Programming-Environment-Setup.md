#### Linux (Ubuntu)

Install toolchain:
```
sudo apt-get install python-pystache libprotobuf-dev python-protobuf 
                     protobuf-compiler freetype* screen netcat
```

Download the GNU ARM compiler package for your OS from https://launchpad.net/gcc-arm-embedded/4.7/4.7-2013-q3-update.  Unpack it with tar using something like `tar -xvf gcc-arm-none-eabi-*`.  You'll need to update your path to include the path to the /bin directory within that directory you just unpacked.

[Install Pygame 1.9.2 (from source for now)](http://www.pygame.org/wiki/CompileUbuntu).  Note that ffmpeg is no longer widely available.  You can leave it out of the list of packages to install without problems since the model-t doesn't use this functionality.

Optional: Install Eclipse

1. Install Eclipse Kepler on your Ubuntu instance.  Solid instructions can be found at http://www.sysads.co.uk/2014/04/install-latest-eclipse-ide-ubuntu-14-04-13-10/.
2. Launch Eclipse and select whatever workspace location you want.
3. Go under Help->Eclipse Marketplace and search for and install "PyDev - Python IDE for Eclipse"
4. Edit your /etc/environment file and update the path to include the path to arm-none-eabi-gcc package.
5. Log out and log back in4. Download/clone the dependencies listed at the bottom of this wiki
6. Select File->Import, then select "Existing Projects into Workspace" under General.
7. Set the root directory to be the directory where you checked out all the dependencies.
8. Select all and click Finish.
9. Now you can run the make targets by right clicking on the model-t selecting Make Targets->Build... and then choosing a target such as "Build App"

#### Windows

1. [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded/+download) latest version
2. [Python 2.7](http://www.python.org/download/releases/2.7/)
3. [pygame 1.9.2](https://bitbucket.org/pygame/pygame/downloads/pygame-1.9.2a0.win32-py2.7.msi)
4. [pystache](https://s3.amazonaws.com/uploads.hipchat.com/49452%2F333814%2Fcj6PlPIo8F7mGhL%2Fpystache-0.5.3.win32.exe)
5. [Python-protobufs](https://s3.amazonaws.com/uploads.hipchat.com/49452/333815/EnIwDJuDwzL8I7u/protobuf-2.5.0.win32.exe)
6. [Cygwin](http://www.cygwin.com/) including the following packages:
  * Make (gcc)
  * Google protobufs (libprotobuf-devel)
  * screen
  * PGrep (procps)
  * Netcat (nc)
  * git
7. Eclipse (optional)
  * [Download & install Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
  * [Download Eclipse from](http://www.eclipse.org)
  * Extract and copy it to Program Files/Eclipse
  * Create a shortcut on your desktop to Eclipse
  * [Install CDT](http://www.eclipse.org/cdt/)
  * [Install EGit](http://eclipse.org/egit/)

#### OS X

1. [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded/4.7/4.7-2013-q3-update/+download/gcc-arm-none-eabi-4_7-2013q3-20130916-mac.tar.bz2)
2. Python Items
  * `brew install python && brew link python`
  * `brew install libpng SDL_image`
  * `pip install hg+http://bitbucket.org/pygame/pygame`
  * `pip install pystache`
  * `pip install pyprotobuf`
3. Protobuf stuff
  * `brew install protobuf`

If the build fails with an error about an image not being a Windows BMP then you need to troubleshoot getting pygame to use extended image formats.  This may require installing the PIL python package with `pip install PIL --allow-external PIL` and removing and re-adding pygame through pip so that it gets rebuilt.

If the build fails with the error about not being able to import descriptor_pb2 then take a look at [this discussion on StackOverflow](http://stackoverflow.com/questions/1828379/why-do-i-see-cannot-import-name-descriptor-pb2-error-when-using-google-protoco), specifically the answer that discusses downloading the protobuf source and running the python setup build, test, and install to create the pb2.

## Dependencies

* [ChibiOS/RT](https://github.com/ChibiOS/ChibiOS/tree/stable_2.6.x)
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