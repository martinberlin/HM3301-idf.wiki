Reading the [Seeed HM3301 product description](https://wiki.seeedstudio.com/Grove-Laser_PM2.5_Sensor-HM3301) you can see that apart of the Grove I2C connector, the PCB has two extra pins:

![HM3301 pin_out](https://user-images.githubusercontent.com/2692928/199663281-36ef6b5b-33fc-4c61-b86b-cb5b6ae42405.jpg)

* SET on HIGH at 3.3V is normal operation, on LOW is sleep mode
* RESET on HIGH is normal operation, on LOW resets the device

I understand then that there is no way to send an I2C command to send the device to sleep. You need to connect a third wire if you want to use this with batteries and make a low consumption sensor.
When this device is powered on it has a fan so there is a small buzzing sound if you put your ear close and we definitively do not want to hear that when our device sleeps.

### SLEEP mode issues

It's possible then to connect this SET pin to any ESP32 output GPIO and set it to low and "hold it" while deepsleep to keep the HM330x sleeping also. But there is a problem:
On wake up, I2C works strange, many times the readings go nuts and you will get crazy numbers if you show them.

Why it's that happening I don't really know. But it just wakes up in a dumb mode when you toggle SET to HIGH after some seconds of sleep.
Thinking about possibilities on how to solve this I had two ideas:

1. If a RESET pin is provided, maybe is because the thing needs to be RST after wake up? Or even waked up with a RST?  Tried to toggle RST pin HIGH -> LOW -> HIGH which makes absolutely no difference. I wonder what is the real function of this one
2. Maybe the thing just needs some seconds after sleep to calibrate something?  I added a 10 seconds quite long wait and it also does not change anything

Soon I will add here some extra measurements of the I2C port / SET pin to show some more evidence.
But unless there is any feasible solution the only one is to take property of the 3.3V Groove power pin and just toggle it off after the readings. A hardware reset is always the best possible reset if the provided options do not work.

### The solution

For this gpio "hold" to work and to be released we need to implement this in our code.
Initial GPIO setup:

```C
// Important: SET pin on low put's sensor to sleep
// If you don't do this it will keep consuming after reading values
#define HM3301_SET_GPIO GPIO_NUM_48

void app_main() {
  gpio_set_direction(HM3301_SET_GPIO, GPIO_MODE_OUTPUT);
  gpio_set_level(HM3301_SET_GPIO, 1);

  // READ values per I2C
  // RESET and initialize HM3301
    uint8_t sensor_data[30];

    if (sensor.init(&dev, I2C_NUM_0, (gpio_num_t) CONFIG_SDA_GPIO, (gpio_num_t)CONFIG_SCL_GPIO) != ESP_OK)
    { 
        ESP_LOGE(TAG, "Could not init device descriptor.");
        while (1) { vTaskDelay(1); }
    } else {
        // Let the particle sensor and fan start
        vTaskDelay(1500 / portTICK_PERIOD_MS);
        sensor.read_sensor_value(&dev, sensor_data);
        ESP_LOGI(TAG, "Dust sensor initialized");
        // Debug RAW buffer to check that data is coming fine
        ESP_LOG_BUFFER_HEX("RAW HEX", sensor_data, 29);
    }
  // Go to sleep:
  gpio_set_level(HM3301_SET_GPIO, 0);
  // HOLD IO low in deepsleep
  gpio_hold_en(HM3301_SET_GPIO);
  gpio_deep_sleep_hold_en();
}
```

From [Espressif documentation on GPIO & RTC](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/gpio.html):

> The state of digital gpio cannot be held during Deep-sleep, and it will resume the hold function when the chip wakes up from Deep-sleep. If the digital gpio also needs to be held during Deep-sleep, gpio_deep_sleep_hold_en should also be called. Power down or call **gpio_hold_dis** will disable this function.

But remember that deep-sleep is **not power down!**
If you wake up the HM3301_SET_GPIO is still going to be hold in LOW state after deep-sleep. And won't even react when you try to switch state!
The solution is to add that also before setting the pin to HIGH state again

```C
gpio_hold_dis(HM3301_SET_GPIO);
```

### I2C sniffing

![Pulseview take 1 200Khz sample](https://user-images.githubusercontent.com/2692928/199679148-9960cf3b-6e6e-4846-8fff-a670bffcd197.png)


