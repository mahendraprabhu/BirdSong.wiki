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

I went back to 
