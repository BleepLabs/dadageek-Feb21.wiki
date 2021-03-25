Here's an explanation of all the header i/o on the right of the Bleep Base.  
  
![](https://raw.githubusercontent.com/BleepLabs/dadageek-Feb21/main/docs/bleep_base_header.jpg)  
    
These should not be connected to any of the Teensy pins as it will damage them. They are just to for power out.   
+9V - Power straight from the battery if one is attached.  
+5V - Power from either the battery or USB. Can be used as a 5V power input for powering from another Teensy for example. 
  
3V3 - 3.3V from the Teensy    
GND - Ground connections     
   
D9, A13, A8 - [Pins](https://www.pjrc.com/teensy/card10a_rev1_web.png) from the Teensy that can be used for anything. D9 is digital read and write and analogWrite aka PWM. A13 is a misprint and means A3! It and A8 can do analog reading, digital read and write. A8 can do PWM.   
   
D2, D3, D4 mux. - These pins control the [multiplexers](https://github.com/BleepLabs/Dadageek-August20/wiki/Multiplexers-and-shift-registers) on the board that read the pots and buttons. They can be used along with one of the pins above to add more muxes.    
   
SDA, SCL - [I2C](https://github.com/BleepLabs/Dadageek-August20/wiki/SPI-and-I2C) pins for connecting peripherals like accelerometers.   
   
LED - WS2812 LED output. [Info here](https://github.com/BleepLabs/dadageek-Feb21/wiki/Using-LEDs-on-the-Bleep-Base).  
  
   
[Schematic](https://github.com/BleepLabs/dadageek-Feb21/blob/main/docs/Bleep%20base%20v1.dch) and [PCB](https://github.com/BleepLabs/dadageek-Feb21/blob/main/docs/Bleep%20base%20v1.dip) as a DIP trace files.   
[Schematic image](https://github.com/BleepLabs/dadageek-Feb21/blob/main/docs/Bleep-base-v1-schematic.jpg)