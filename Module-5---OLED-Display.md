# 1. OLED Display

Until now you have relied on the serial port to provide you feedback on the operation of the robot.  While we provide a long cable, during the midterm competition I am sure you found the need to tether your robot inconvenient.  All teams should incorporate a display in their final robot.

In the first part of this mini-module, we will provide the details you need to connect an Organic LED (LED) display up to your robot.

## 1.1 Hardware

You will need an SSD1306 OLED display module.  These come in two main sizes:  128 by 64 pixel, and 128 by 32 pixel.     These displays can also talk to to the microcontroller using one of two serial buses: SPI or I2C.

We will be using the 128 by 32 pixel I2C version in the class.

## 1.2 I2C basics

I2C is a half-duplex (can only transmit or receive at once, it cannot do both) serial protocol that is very popular because it only requires four wires to operate: Vcc, Ground, SDA, and SCL.  It is a master/slave protocol where the microcontroller create the clock and sends all commands to the slave device.   Every I2C device has a unique address (0x3C for our screen) allowing for up to 128 devices and sensors to be connected onto a single bus with only 4 wires!   The downside of this protocol is that it is relatively slow, with clocks normally at 400kHz.

SDA - or data, is the wire used for data transfer
SCL - or clock, is the wire for the clock signal.

The other protocol does not use addresses, but instead adds a "chip select" line for each sensor, and has full-duplex data in (MISO) and data out (MOSI) lines, which means more wires, but it is much faster.

Note:  Many I2C and SPI devices you can buy may only work for 3.3V or 1.8V, while some popular microcontrollers work at 5v.  To use them, you will want to include/build a level shifter circuit to ensure you don't fry your chip!.

##  1.3 Wiring up your display.

The first thing you will need to do is to wire up your display.   This board is 5V tolerant, so you can connect VCC to 5V.  You should use the Pololu pin map to locate the SDA and SCL connections. [https://www.pololu.com/file/0J1261/romi-32u4-control-board-pinout-power.pdf](https://www.pololu.com/file/0J1261/romi-32u4-control-board-pinout-power.pdf)

## 1.4 Getting the software working.

#### 1.4.1 Modifying platform.ini

You will need to add several libraries to your ini file to include the diplay.  Add the following libraries
    Adafruit SSD1306
    Adafruit BusIO
    Adafruit GFX Library

#### 1.4.2 Example program

Here is a [link to an example program](https://github.com/UTEP-EE4935-5390-Robotics/Class-Modules/blob/main/wiki%20media/ssd1306_128x32_i2c.ino) for an Arduino included for the SSD1306 using the display you are using.    Use this code as a starting point to incorporate the display into your project.  Here is a tool for converting bitmaps to CPP code: [http://javl.github.io/image2cpp/](http://javl.github.io/image2cpp/)
