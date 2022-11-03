Reading the [Seeed HM3301 product description](https://wiki.seeedstudio.com/Grove-Laser_PM2.5_Sensor-HM3301) you can see that apart of the Grove I2C connector, the PCB has two extra pins:

![HM3301 pin_out](https://user-images.githubusercontent.com/2692928/199663281-36ef6b5b-33fc-4c61-b86b-cb5b6ae42405.jpg)

* SET on HIGH at 3.3V is normal operation, on LOW is sleep mode
* RESET on HIGH is normal operation, on LOW resets the device

I understand then that there is no way to send an I2C command to send the device to sleep. You need to connect a third wire if you want to use this with batteries and make a low consumption sensor.
When this device is powered on it has a fan so there is a small buzzing sound if you put your ear close and we definitively do not want to hear that when our device sleeps.

### Using the sleep mode issues

It's possible then to connect this SET pin to any ESP32 output GPIO and set it to low and "hold it" while deepsleep to keep the HM330x sleeping also. But there is a problem:
On wake up, I2C works strange, many times the readings go nuts and you will get crazy numbers if you show them.

Why it's that happening I don't really know. But it just wakes up in a dumb mode when you toggle SET to HIGH after some seconds of sleep.
Thinking about possibilities on how to solve this I had two ideas:

1. If a RESET pin in provided, maybe is because the thing needs to be RST after wake up? Or even waked up with a RST?  Tried to toggle RST pin HIGH -> LOW -> HIGH which makes absolutely no difference. I wonder what is the real function of this one
2. Maybe the thing just needs some seconds after sleep to calibrate something?  I added a 10 seconds quite long wait and it also does not change anything

Soon I will add here some extra measurements of the I2C port / SET pin to show some more evidence.
But unless there is any feasible solution the only one is to take property of the 3.3V Groove power pin and just toggle it off after the readings. A hardware reset is always the best possible reset if the provided options do not work.