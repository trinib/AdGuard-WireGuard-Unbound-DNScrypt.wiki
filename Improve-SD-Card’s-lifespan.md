### Install [Log2Ram](https://github.com/azlux/log2ram)

One of the most significant advantages of offloading your RAM is that it improves your **SD Card’s potential lifespan**.
Log files are one of the things written to most by the various pieces of software you install.
By pushing the files to your RAM, you can control how often they are written to the SD Card. You will still be able to access these files on the RAM as if they sat on your SD Card.

#### Add repo source(auto update)(recommended)
```bash
echo "deb [signed-by=/usr/share/keyrings/azlux-archive-keyring.gpg] http://packages.azlux.fr/debian/ bullseye main" | sudo tee /etc/apt/sources.list.d/azlux.list
sudo wget -O /usr/share/keyrings/azlux-archive-keyring.gpg  https://azlux.fr/repo.gpg
sudo apt update
sudo apt install log2ram
```
 
or

#### Manually
```bash
wget https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/Log2Ram-Script.sh -O Log2Ram-Script.sh && sudo chmod +x Log2Ram-Script.sh && sudo ./Log2Ram-Script.sh
```

Check status
```bash
systemctl status log2ram
```
![p](https://i.imgur.com/ZPR9JhP.png)

`Warning:`for now current version of log2ram outputs error `ERROR: RAM disk for "/var/hdd.log/" too small. Can't sync` on Raspberry Pi OS.<br>
To fix, open:
```bash
sudo nano /etc/log2ram.conf 
```
and change `SIZE=40M` to 80 or higher