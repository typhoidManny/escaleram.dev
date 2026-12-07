---
title: Recycling Old Smart Cards
description: A neat way to play around with 13.56MHz RFID/NFC.
slug: rfid
date: 2026-11-30 05:58:40+0000
image: Board.jpg
categories:
    - Embedded
    - ESP-32
    - CompSci
tags:
    - RFID
    - NFC
weight: 1       # You can add weight to some posts to override the default sorting (date descending)

cover:
    hidden: false
    hiddenInList: false
    hiddenInSingle: false
    
toc: true
---
## Intro

This is a project using high-frequency RFID to program smart cards for use with NFC on smartphones. 

The product is a handheld device that can read, program, wipe, format, and clone smart cards in the MIFARE Classic 1K/4K, MIFARE Ultralight, and NTAG213/215/216 protocols.

In this case, I program the smart cards to hold a URL to my website. 


## Hardware

    - adafruit PN532 RFID/NFC Shield
    - 128x64 SSD1306 I2C OLED Display
    - ESP32-WROOM-32
    - 13.56 MHz smartcard(s)

<div style="text-align: center">

### Wiring

</div>

Here I wire up the PN532 via SPI. I choose to do so because my OLED will use the I2C bus and I want to avoid competition for that line.

This should keep the card read/write operations smooth.

The table below shows how the SPI wiring of the PN532 shield to the ESP32:

| PN532 | ESP32 |
| :---: | :---: |
| MOSI | GPIO23 (VSPI MOSI) |
| SS | GPIO5 (VSPI SS) |
| MISO | GPIO19 (VSPI MISO) |
| SCK | GPIO18 (VSPI SCK) |
| 5V | VIN 5V |
| GND | GND |

![Wiring](./WIRING.png)

I2C wiring for the OLED is a bit simpler. The OLED needs a lower voltage, so youll need another power line.

| OLED | ESP32 |
| :---: | :---: |
| SCL | GPIO22 (I2C SCL) |
| SDA | GPIO21 (I2C SDA) |
| VCC | 3.3V |
| GND | GND |

## Software

<div style="text-align: center">

### Commands

</div>

 There are 5 main modes:

| Command | Description |
| --- | --- | --- |
| READ | Default mode for scanning cards. Parses the output to determine card type, data type, and displays it in the correct format.| ![READ_URL](./READ_URL.jpg) |
| WRITE | Send a raw text or URL style payload to the card.| ![WRITE_TEXT](./WRITE_TEXT.jpg) |
| FORMAT | Formats blank or improperly formatted cards for use with the right protocol.| ![FORMAT](./FORMAT.jpg)| 
| WIPE | Designed to wipe payloads and attempt to unlock proprietary cards via the most common lock configurations| ![WIPE](./WIPING.jpg)|
| COPY | Copies data from cards for writing to a new card | ![COPY](./COPY.JPG)|

The READ and FORMAT commands are smart in the sense that they recognize the card type to determine the correct headers for that particular card to work with smartphones.

#### Specific Content

This is a paragraph about something specific !

<div style="text-align: center">

### Wow, another center div !

</div>


<div style="text-align: center">

*'til next time!*

</div>
