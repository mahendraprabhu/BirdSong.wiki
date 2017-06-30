# Welcome to the BirdSong wiki!

This is the place to document how I implement doing Audio analysis on Python. 

Create a dedicated directory from the root where you intend to place the audio files. 

    mkdir ~/home/pi/Audio
    cd Audio

**Command to record loop audio on rapsberry pi**

`sudo arecord -D plughw:0 --max-file-time 30 test.wav`

## Added additional comments to my project (updated on June 30th, 2017)

I have not been happy with the recording performances so I restarted the project with using Adafruit I2S MEMS Microphone Breakout - SPH0645LM4H and followed the commands as shown in the following site:
"https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-and-test"

I went back to using the Kinobo USB microphone (https://www.amazon.com/gp/product/B00IR8R7WQ/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1). Could record audio by executing the following command: 

Find where this device is located by issuing the following command:

     arecord -l

Find the device number. For example this outputs 
>**** List of CAPTURE Hardware Devices ****
>**card 1: Device [USB PnP Sound Device], device 0: USB Audio [USB Audio]**
**>  Subdevices: 1/1**
**>  Subdevice #0: subdevice #0**
>card 2: sndrpisimplecar [snd_rpi_simple_card], device 0: simple-card_codec_link snd-soc-dummy-dai-0 []
>  Subdevices: 1/1
>  Subdevice #0: subdevice #0

The device number that we have for this USB microphone is Card 1. This information goes into the following command:

     arecord -D plughw:1 -c1 -r 48000 -f S32_LE -t wav -V mono -v file11.wav

