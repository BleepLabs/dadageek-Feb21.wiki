The Teensy audio adapter has a line an mic input. Only one can be used at a time.    

The mic input is located under the Teensy and is a 2 pin header. You an connect an [electret](https://upload.wikimedia.org/wikipedia/commons/5/57/Electret_condenser_microphone_capsules.jpg), [piezo](https://cdn.sparkfun.com//assets/parts/4/6/8/9/10293_01.jpg), dynamic, or even a small speaker. Polarity doesn't really matter. 
  
The line input is stereo and can be attached to a jack to accept most audio signals. This includes guitars but you might have to amplify the signal with a booster pedal or a simple mixer before sending it into the Teensy. 
Going over the 3.3 limit of the device will result in clipping but you won't damage the device UNLESS you send in a modular level signal.  
  
Modular audio is -5V to 5V which is above the safe level to send into it. You'll need to attenuate and buffer the signal first with a circuit like [this](https://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWEBmATNA7AhAOBjVIAWfbEfc8ycgUwFowwAoAdxADYjwxUQBOdt16QmADxB1UfcMgjIMMrlx4gAYgCcA9gFsAOgGcAJjQBuASwDGNJgHN+g1EWoCQqDMKhiQOXnwU8IMDgQZV4ggGsDAAdNABcmAENXSBxwdmpkZEEwdO8UaGQocHh4cGgnSD4qyAQs4jB5JDByyCCGyHZkBD4idgws4pLWZNSwIi5CVJcRNkn7FAHp4czBFxW06hELEfAMbPHdwU3YEtQw6D6nTt7UZCrOSAUYOGY2dZzqCo3PcTA+CHYchSHCU4F4AHkogltFEDAAbMzhGgGACyAGEAArpSCoLxEP7fIj9NKFUIgAAqmgM5JoNAAdvoAJ5eP4QPYLQoYaRkmIsGjqGiGAwAMy0en0NPpTIMyAKADUmAAlNJCCScVUZZLUJCbKDQBBMJyFLKpHCfFx-Dx8AD6nGtkGtTiq1oQ9pOcD87AQ7FQrodqGtNuQTHUOzA7Lmbg8QXgIZ2UfABwT1BjcDjkfcrkzycGabsYwmmYLKGIRREyoTlezTjLIQyBVrMANvwwqSk0mwvGQOJCYIpAAszPoDBYBQlYjRh-oEgY6TQWAZtGZDIY4cj9CZNHDYgkbOvhZp1AYzLEDLEqfpNPoLGY4XDx+uEloAK50oX6MwMicJd+aYUGGYUDCFR1UYYRhhyVU0A1Q1IEKOhoOcQR1WoM5bSIe1HUqHAXTdF5vV9TCAzQ4NQwtFQLXZFMhjI7J2RcRxdSJNM2Eo-ZlCopggA) can be used. Note that the signals will be flipped but this can easily be dealt with in code.  
   
   
The line and microphone inputs are AC coupled, meaning a constant level will not be transmitted. This means you can't send CV into it like you could into an analogRead pin. 
You can hack a audio adapter to make the line in and out DC coupled. The caps in the pink square AC couple the signals. You can use a soldering iron to heat them up and remove each cap then jump their pads together.    
![](https://raw.githubusercontent.com/BleepLabs/dadageek-Feb21/main/docs/audio-adapter-dc-couple.png)    
Then in the code you need to call `sgtl5000.adcHighPassFilterDisable()` to remove the input coupling.  
The input and output level are also controlled by the sgtl5000 object but they will max out around 3.3V. You'll need to use opamps to get them to the correct levels. Input can be done the same as above but output needs a modular power supply if you want to put out more than 0-3.3V. [Here's an example.](http://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWcMBMcUHYMGZIA4UA2ATmIxAWIosgoFMBaMMAKAHdxiUQ09PuUCQlBYBDfhOzZhYLiCphuTbmHjxw0bMy6ECGPAiJgZm7aXMXSfVWvYgpMuQ55CRAeXvSJAFjgTakCwASiCE3jz4IEzCvFD2yLRg0EhJSAHJLABO8jGRsgKRiXjwdmERfMS5fIG+2FHFPL4g3ny44bSEAPphnZCdvsR4nQi9sPBkhEKCvZ0o3Z3YLAAePLjg2EjY3nVg2HzhqiBuAA6iALbHADoAzgCW1zeXx8oAajfHAPZsdJl0ACZ2fLgRQSMAYYSBELGWgNSogBoBZq0NJxGAIFhgg6EGGJOSKaw0dQwHDgo4AMzJ1zoABcWABzcDY8DeA4gsAs1HLeJlVThQjkA60a7U0QAIwANnQbr8yT8AHYAYyl1wAbh9xSK6XQMRgDnJBDFXNg0OAImooNBvNjfGpbXA6gBBC7i25k24K0TU24fOV2A08PCtLwoQMiDjOENBw0Qli1ex4cIoJoIEFtOLYbreGYDIaqUZgGasFbSaz6ZreCBgPAQRPhADCb2uHwArrSVgwGsY6l5jMJayAACp0Ohy64ATxuLdpQA)  
      
[Here's](https://github.com/BleepLabs/Arduino-Light-And-Sound/wiki/Audio-adapter-board) more info about the audio adapter board.  
   
    
 



