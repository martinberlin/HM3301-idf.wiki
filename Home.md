Welcome to the HM3301-idf wiki!
![hm3301](https://user-images.githubusercontent.com/2692928/199354622-72c09356-7dbc-43ad-882c-4306de36ace9.jpg)

This was created since I searched for a component for ESP32 IDF and found nichts!
But it is inspired in Seeeds own library, that I first tested on a small Arduino Nano, putting the small ventilator of the HM330x sensor in my ear to check that it rotates...

And then I adapted this for ESP32 IDF framework. 

Please notice that this does not have i2cdev.h / i2cdev.c library inside. Please refer to this repository, otherwise is just dump to include an I2C wrapper in everything you do. Will copy contents below. 

**i2cdev.c**

```C
#include <string.h>
#include <time.h>

#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

#include "driver/i2c.h"
#include "esp_log.h"

#include "i2cdev.h"

#define TAG "I2CDEV"

esp_err_t i2c_master_init(i2c_port_t port, int sda, int scl, int clk_speed)
{
        i2c_config_t i2c_config = {
                .mode = I2C_MODE_MASTER,
                .sda_io_num = sda,
                .scl_io_num = scl,
                .sda_pullup_en = GPIO_PULLUP_ENABLE,
                .scl_pullup_en = GPIO_PULLUP_ENABLE,
                .master.clk_speed = clk_speed
        };
        i2c_param_config(port, &i2c_config);
        return i2c_driver_install(port, I2C_MODE_MASTER, 0, 0, 0);
}

esp_err_t i2c_dev_read(const i2c_dev_t *dev, const void *out_data, size_t out_size, void *in_data, size_t in_size)
{
    if (!dev || !in_data || !in_size) return ESP_ERR_INVALID_ARG;

    i2c_cmd_handle_t cmd = i2c_cmd_link_create();
    if (out_data && out_size)
    {
        i2c_master_start(cmd);
        i2c_master_write_byte(cmd, (dev->addr << 1) | I2C_MASTER_WRITE, true);
        i2c_master_write(cmd, (void *)out_data, out_size, true);
    }
    i2c_master_start(cmd);
    i2c_master_write_byte(cmd, (dev->addr << 1) | 1, true);
    i2c_master_read(cmd, in_data, in_size, I2C_MASTER_LAST_NACK);
    i2c_master_stop(cmd);

    esp_err_t res = i2c_master_cmd_begin(dev->port, cmd, I2CDEV_TIMEOUT / portTICK_PERIOD_MS);
    if (res != ESP_OK)
        ESP_LOGE(TAG, "Could not read from device [0x%02x at %d]: %d", dev->addr, dev->port, res);
    i2c_cmd_link_delete(cmd);

    return res;
}

esp_err_t i2c_dev_write(const i2c_dev_t *dev, const void *out_reg, size_t out_reg_size, const void *out_data, size_t out_size)
{
    if (!dev || !out_data || !out_size) return ESP_ERR_INVALID_ARG;

    i2c_cmd_handle_t cmd = i2c_cmd_link_create();
    i2c_master_start(cmd);
    i2c_master_write_byte(cmd, (dev->addr << 1) | I2C_MASTER_WRITE, true);
    if (out_reg && out_reg_size)
        i2c_master_write(cmd, (void *)out_reg, out_reg_size, true);
    i2c_master_write(cmd, (void *)out_data, out_size, true);
    i2c_master_stop(cmd);
    esp_err_t res = i2c_master_cmd_begin(dev->port, cmd, I2CDEV_TIMEOUT / portTICK_PERIOD_MS);
    if (res != ESP_OK)
        ESP_LOGE(TAG, "Could not write to device [0x%02x at %d]: %d", dev->addr, dev->port, res);
    i2c_cmd_link_delete(cmd);

    return res;
}

esp_err_t i2c_dev_delete(const i2c_dev_t *dev) {
  esp_err_t delete_driver = i2c_driver_delete(dev->port);
  return delete_driver;
}

```

**i2cdev.h**

```C
#pragma once

#ifdef __cplusplus
extern "C" {
#endif

#include "driver/i2c.h"

#define I2C_FREQ_HZ 400000
#define I2CDEV_TIMEOUT 1000

typedef struct {
    i2c_port_t port;            // I2C port number
    uint8_t addr;               // I2C address
    gpio_num_t sda_io_num;      // GPIO number for I2C sda signal
    gpio_num_t scl_io_num;      // GPIO number for I2C scl signal
        uint32_t clk_speed;             // I2C clock frequency for master mode
} i2c_dev_t;

esp_err_t i2c_master_init(i2c_port_t port, int sda, int scl, int clk_speed);
esp_err_t i2c_dev_read(const i2c_dev_t *dev, const void *out_data, size_t out_size, void *in_data, size_t in_size);
esp_err_t i2c_dev_write(const i2c_dev_t *dev, const void *out_reg, size_t out_reg_size, const void *out_data, size_t out_size);
inline esp_err_t i2c_dev_read_reg(const i2c_dev_t *dev, uint8_t reg,
        void *in_data, size_t in_size)
{
    return i2c_dev_read(dev, &reg, 1, in_data, in_size);
}

inline esp_err_t i2c_dev_write_reg(const i2c_dev_t *dev, uint8_t reg,
        const void *out_data, size_t out_size)
{
    return i2c_dev_write(dev, &reg, 1, out_data, out_size);
}

esp_err_t i2c_dev_delete(const i2c_dev_t *dev);

#ifdef __cplusplus
}
#endif

```