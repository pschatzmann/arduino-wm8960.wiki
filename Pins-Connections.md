Func   | Module     | ESP32 Audio Tools
-------|------------|-----------------------------------
5V     | 5V  	    | 
GND    | GND	    | GND
SDA    | GPIO 2/SDA | GPIO 19  
SCL    | GPIO 3/SCL | GPIO 21 
CLK    | GPIO 18    | GPIO 14
LRCLK  | GPIO 19    | GPIO 15
DAC    | GPIO 21    | GPIO 22
ADC    | GPIO 20    | GPIO 32
Button | GPIO 17    | -

I suggest to use Wire.begin(19,21); to avoid any conflicts with the I2S pins used by the AudioTools


__Rasperry PI Zero Module Pins__

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/12/Screen-Shot-2022-12-21-at-12.06.52.png" width="200">