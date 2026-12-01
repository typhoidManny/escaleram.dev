---
title: 13.56 MHz RFID/NFC Smartcards
description: Recycling old smartcards and programming them with links to my website!
slug: rfid
date: 2026-11-29 05:58:40+0000
image: 
categories:
    - Post
tags:
    - Tutorial
weight: 1       # You can add weight to some posts to override the default sorting (date descending)

cover:
    hidden: false
    hiddenInList: false
    hiddenInSingle: false
    
toc: true
---
## Intro

This is a project using high-frequency RFID to program smart cards for use with NFC on smartphones. In this case, I program the smart cards to hold a URL to my website! With a few more steps you can have these cards hold on to things like Spotify playlists, passwords, or program them to activate a smart lock.

The end product is a handheld device that can read, program, wipe, format, and clone smart cards in the MIFARE Classic 1K/4K, MIFARE Ultralight, NTAG213/215/216, and similar cards

## Hardware

    - adafruit PN532 RFID/NFC Shield
    - 128px64p I2C OLED Display
    - ESP32-WROOM-32
    - 13.56 MHz smartcard(s)

<div style="text-align: center">

### Wiring

</div>

I chose to wire up the PN532 via SPI, since my display is using I2C. This way theres no competition for the I2C bus while reading or writing data to cards.

The table below shows how the SPI pins should be wired up between the PN532 and ESP32:

| PN532 | ESP32 |
| :---: | :---: |
| MOSI | GPIO23 (VSPI MOSI) |
| SS | GPIO5 (VSPI SS) |
| MISO | GPIO19 (VSPI MISO) |
| SCK | GPIO18 (VSPI SCK) |
| 5V | VIN 5V |
| GND | GND |

The OLED is only 4 pins which is great, just make sure not use the 3.3V line on the ESP32 instead of the 5V line like the PN532. If you do mess up the voltage, don't fret. These are super cheap displays :)

| OLED | ESP32 |
| :---: | :---: |
| SCL | GPIO22 (I2C SCL) |
| SDA | GPIO21 (I2C SDA) |
| VCC | 3.3V |
| GND | GND |

## Software

<div style="text-align: center">

### PC Environment

</div>

#### Docker

Frigate runs on [Docker](https://docs.docker.com/get-started/docker-overview/). Some experience here will go a long way, but it's doable for a beginner and Frigate thorough [documentation](https://docs.frigate.video/frigate/installation/#docker).

Make sure you're comfortable with creating containers with a docker-compose.yaml config file, bind mounting, port mapping, and reading the build time logs. These skills will be helpful if things go south.

#### Operating System

My flavor of Linux is [CachyOS](https://cachyos.org/about/). I find Linux a bit more compatible with Docker, but I've also spun up Frigate containers in Windows no problem. 
![CachyOS](./cachy.png)

#### Storage

You're gonna want a good amount of storage reserved for the detections and recordings. It all depends on what you choose to record/detect. I have 500GB reserved, but I only save recordings for 72 hours so I rarely cross 200GB of utilization.e

#### Tailscale

Spinning up a container on your home PC is great for keeping your data local, but it's not very useful if you can't deploy outside your home network.

That's where [Tailscale](https://tailscale.com/docs/concepts/what-is-tailscale) comes in!

Tailscale lets me set up a private network, aka [Tailnet](https://tailscale.com/docs/concepts/tailnet), where I can control who gets in through a convenient desktop or mobile app. That way I can route my home network traffic through a [Zero Trust](https://tailscale.com/docs/concepts/zero-trust) connectivity platform to devices pretty much anywhere.

I won't bother going over set up of Tailscale; it's quite painless. Just make sure you read up on [security](https://tailscale.com/docs/reference/best-practices/security) and understand the risks.

<div style="text-align: center">

### Cameras

</div>

The Tapo cameras require you to create an account for setup. After the initial setup, the cameras stream directly to TP-Links proprietary cloud platform. 

I dont love that... 

I opted to configure RTSP streams and route them locally, while preventing the cameras from directly accessing the internet.

**NOTE: TP-Link does not make it easy to keep the camera streams isolated from external servers. If it were up to me this would be a toggle switch.** 

In order to prevent camera streams from reaching Tapo servers, you must configure each camera with a static IP and a bad gateway. You should do so only after you've set up the RTSP streams in Frigate. 

![Gateway Configuration](./Gateway.jpg)

**Configuring a bad IP will immediately kick the cameras "offline", but you can keep tapping into the RTSP streams.**

Now you have camera streams a wireless camera stream, and the data stays right on your network!

<div style="text-align: center">

### Object Detection

</div>

<div style="text-align: center">

**Note:** In order to use object detection you must also configure motion detection.

</div>

The quality of your object detections is going to be dependent on a few key parameters:

    - Model Choice
    - Input Resolution
    - Variant Size (if using YOLOv9 models)

I'm using the *small* variant of YOLOv9 with an input resolution of 320x320. You might think running larger input resolution would produce better results, [but this is not the case](https://docs.frigate.video/configuration/object_detectors/#choosing-a-model-size).

320x320 is better shot at detecting small objects than a 640x640 input; the model is only able to fit more objects into a single detection if the camera resolution is increased.

Once you've configured motion detection and object detection, Frigate will start handing over detections for review.

The categories of object Frigate will shows depend on a few things:
    - Limitations of your model 
    - The labels file (provides annotations)
    - What you configure Frigate to show you

### Semantic Search

One of my favorite features available on Frigate is Semantic Search.

This feature takes object detections and runs them through another Local AI model from Jina AI, [jina-clip-v1](https://huggingface.co/jinaai/jina-clip-v1#intended-usage--model-info), which adds embeddings to your detections. A more digestable blog post on the model lives [here](https://jina.ai/news/jina-clip-v1-a-truly-multimodal-embeddings-model-for-text-and-image/).

You should also check out this awesome [video on embeddings](https://www.youtube.com/watch?v=rw1YfQQttfo) to learn more.

jina-clip-v1 embeds both images and text into the same embedding space, which basically means I can do text→image and image→image search on my detections. For example, here I search my detection database for the term "white shirt":

![Semantic Search](./SemanticSearch.jpg)

Pretty cool, right? Another feature let's me quickly compare a current detection to the database of historical detections (image→image). 

### Face Recognition

Setting up facial recognition is super intuitive. Simply add some clear images of the subjects face and Frigate will start classifying people detected with sub_labels based on their face.

You can also train these facial detections easily and directly in the user interface. It is crucial you train based on a set of high quality images with diverse lighting, orientation, etc.

Training on a poor dataset will quickly degrade the quality of your classifications.

You also want to avoid training on images that were already classified with a relatively high score. This could lead to overfitting.

## Outro

So that's a brief write-up on how I'm using Frigate. There are still plenty of features I want to try out (object states, zones, license plate recognition, and more).

If I get the sense enough people care I may end up creating a full tutorial and sharing my anonymized configuration file and Docker Compose file.

I want more people I know to get into this. I'd like some nerds to talk this stuff over with!

<div style="text-align: center">

*'til next time!*

</div>
