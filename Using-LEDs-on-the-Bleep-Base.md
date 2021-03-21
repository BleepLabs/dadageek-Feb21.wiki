Using the LEDs installed onthe board is easy.  
`set_LED(ned number, Hue, Saturation, Brightness)` HSB are all 0-1.0  
Hue stars at green then goes through the rainbow and back to green at 1.0.  
Saturation at 0 is white light while 1 is fully colorful.  
Brightness at 0 is off while 1 is the max setting. You can change what the max is at the top of bleep_base.h [here](https://github.com/BleepLabs/dadageek-Feb21/blob/c02b27ae01960749bdfd0d1704a743cd57dea51c/Class-3/Audio_basic_code/bleep_base.h#L3).   

'LEDs.show' must be called to actually send the data to the LEDS.  
You only need to do this as fast as you can see so putting it in a timing if going at 33ms makes it run at about 30 frames per second.   
You only need to `show` when the light change though. The LEDs will stay on their last setting until they get new data.  
  
More LEDs can be added using the LED socket at the bottom of the header on the right but a few considerations must be made.  

**Type of lights** - Any WS2812, WS2812b, or [neopixel](https://www.adafruit.com/category/168) can be used.   
  
**Connection** - For small amounts of lights, say 32 or so, connect the data pin to LED, ground to ground and power to 5V. DONT use 9V.  
   
**Power** - Each light can pull 33 milliamps when fully bright white.  But when a light is set to just one color and is only at the .1 max brightness we're using it's less than 5mA.   
The voltage regulator of the Teensy4 can provide 250Ma but the Teensy, audio adapter, and everything else take over 150 mA.  
It's easy to add more power though. A 5V power supply like [this](https://www.adafruit.com/product/1466) with a connector like [this](https://www.adafruit.com/product/368) could run about 120 lights at crazy brightens or 800 at reasonable levels. 
  
Connections:   
LED data - LED socket  
LED ground - Bleep Base ground  
LED power - 5V adapter positive   
5V adapter ground - Bleep Base ground   
  
You can also power the Bleep Base with it, just connect the positive from the 5V adapter to the 5V on the Bleep Base. Make very sure the polarit and voltage is correct though, otherwise it will probably all be damaged.   





