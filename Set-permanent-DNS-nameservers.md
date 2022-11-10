_To regain temporary internet access for package installation, open `sudo nano /etc/resolv.conf` and add a DNS server for example `nameserver 8.8.8.8`_

Install the <a href="https://www.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8"><b>resolvconf</b></a> package:
```bash
sudo apt install resolvconf
```

Enable and start the resolvconf service:
```bash
sudo systemctl enable resolvconf.service && sudo systemctl start resolvconf.service
```

Open resolv.conf using head file and enter your nameservers:
```bash
sudo nano /etc/resolvconf/resolv.conf.d/head
```
_192.168.100.1 is my ISP default DNS/gateway address_<br>
![image](https://user-images.githubusercontent.com/18756975/196752880-68cf2720-d868-42a1-94b6-e3b1a2eb1e28.png)

Update resolv.conf nameservers:
```bash
sudo resolvconf -u
```

Open resolv.conf to confirm new nameservers have been written:
```bash
sudo nano /etc/resolv.conf
```
![image](https://user-images.githubusercontent.com/18756975/196957174-e5a11891-9af2-4639-b0fa-dc42d45748f5.png)

_Can reboot to confirm it remains_
