The bus pirate will allow you to place printf() statements into your code and easily debug what is going on using the bus pirate connected to your computer and viewed through a terminal program.

Purchase and install one of the following two Bus Pirates:
* [Original Bus Pirate](http://www.google.com/url?q=http%3A%2F%2Fwww.seeedstudio.com%2Fdepot%2Fbus-pirate-v36-universal-serial-interface-p-609.html&sa=D&sntz=1&usg=AFQjCNGfpRhnz6Izk67-FFWmXyINY9yYQQ)
* [Sparkfun version](https://www.google.com/url?q=https%3A%2F%2Fwww.sparkfun.com%2Fproducts%2F9544&sa=D&sntz=1&usg=AFQjCNG6eBsE5wqYiDARLVKKp5_srNBSFg)

* Install your favorite terminal program, I personally like [Realterm](http://realterm.sourceforge.net/).

In order to to see the data coming out of the Model-T you will need to perform the following steps:
* Connect Bus Pirate to your computer via USB
* Connect the Bus Pirate MISO (Master In Slave Out) to header pin PB10 (TX) on the Model-T controller board. 
    * _This will allow the Model-T to print data out to your computer terminal._
* Connect the Bus Pirate MOSI (Master Out Slave In) to header pin PB11 (RX) on the Model-T controller board. 
    * _This only needs to be done if you wish to send data from your computer to the Model-T._
* Connect the Bus Pirate GND (Ground) to a pin labeled GND on the Model-T controller board.
* Open your terminal program and configure it with the following settings:
    * Port - <Whatever your bus pirate initialized as> You can check your hardware device manager in windows to find out what it is if you are having issues.
    * Buad - 115200
    * Parity - None
    * Data Bits - 8
    * Stop Bits - 1
    * Hardware Flow Control - None
Once your terminal program is configured open the port
* In the terminal press the “Return” key
* You should now see a prompt appear
* At the prompt type the letter `m` and press enter
* Select the UART protocol by typing the number `3` and pressing enter.
* Set the baud rate to 115200 by typing `9` and pressing enter. 
* Set the parity to NONE by typing `1` and pressing enter
* Set the Stop bits to 1 by typing `1` and pressing enter
* Set the Recieve polarity to Idle 1 by typing `1` and pressing enter
* Set the output type to Normal by typing `2` and pressing enter

You will now be dropped to a prompt that says “UART”. At this prompt you will type the following commands hitting enter after each one in order to enable serial relay mode on the bus pirate.
* `(1)`
* `y`

You are now ready to debug the Model-T.