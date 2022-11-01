Please find it here:

https://files.seeedstudio.com/wiki/Grove-Laser_PM2.5_Sensor-HM3301/res/HM-3300%263600_V2.1.pdf

Notice that the I2C address it's wrong!

### It's not 0x80.

**It's 0x40** and you can easily discover it running any I2C scanner (Arduino, ESP32, whatever you have at hand)