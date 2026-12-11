<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

A 16-bit synchronous SPI ALU using 4 inputs (`enable`, `sck`, `cs_n`, `mosi`) and 4 outputs (`miso`, `carry_out`, `overflow`, `zero`). All logic runs on `posedge sck` over a 50-pulse frame: pulses `0..34` shift in a 3-bit opcode (`ADD`, `SUB`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SRA`) and two 16-bit operands (`A`, `B`), pulse `34` computes the result and status flags (`carry_out`, `overflow`, `zero`) while driving the MSB (`bit 15`) onto `miso`, and pulses `35..49` shift out the remaining 15 result bits (`bits 14..0`).

## How to test

1. Connect the ESP32 controller, 2.42" 128×64 I2C OLED display (SSD1309), four pushbuttons (`0`, `1`, `SEND`, `BACK`), and common ground to the 8 SPI and flag pins, or use another ALU-compatible SPI Master device.
2. Enter the 3-bit opcode, 16-bit operand `A`, and 16-bit operand `B` via pushbuttons (operand `B` is skipped automatically for unary operations `NOT`, `SHL`, and `SRA`), then press `SEND` to transmit the 50-pulse frame.
3. Read the 16-bit binary, signed decimal, hexadecimal result, and `C`/`V`/`Z` flags on the 128×64 OLED display or serial monitor (115200 baud).

## External hardware

* ESP32 DevKit microcontroller or ALU-compatible SPI Master device
* 2.42" 128×64 I2C OLED display (SSD1309)
* Four pushbuttons (`0`, `1`, `SEND`, `BACK`) and jumper wires with common `GND`
