I guess power to LEDs will impact unnecessary electricity and heat 🤷😅. No need for it anyways if just using it as a network server. Open cron file by entering in command line `crontab -e`, copy&paste job command line below at the bottom of cron file and save.

Green _(needed for showing system usage)_ 
```
@reboot echo none | sudo tee /sys/class/leds/led0/trigger
 ```   
Red _(needed for showing power/voltage issue)_
```
@reboot echo none | sudo tee /sys/class/leds/led1/trigger
```
Reboot Pi.



 