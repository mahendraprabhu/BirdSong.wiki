#Maintain

### Find and delete files that are old

```
cd Audio
sudo find /home/pi/Audio/ -type f -mtime +1 -name '*.wav' -execdir rm -- {} \;

```