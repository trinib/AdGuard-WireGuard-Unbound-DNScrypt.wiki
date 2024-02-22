<p align="center">
 <img src="https://i.imgur.com/rbdy7w7.png" width=220px height=100px><br>Contains the command-line client for <a href="https://github.com/cloudflare/cloudflared"><b>Cloudflare Tunnel</b></a>, a tunneling daemon that proxies traffic from the Cloudflare network to your origins. This daemon sits between Cloudflare network and your origin (e.g. a webserver). Cloudflare attracts client requests and sends them to you via this daemon, without requiring you to poke holes on your firewall --- your origin can remain as closed as possible

### Download Cloudflared
_(Currently using package for [arm](https://www.google.com/search?q=What+are+ARM+processors+used+for%3F&client=firefox-b-d&sxsrf=ALiCzsaxd4GSi9LGkR6vHPYofk95Y6ivFw%3A1651827266261&ei=QuJ0YuPUD8O4qtsP0vqmoA4&ved=0ahUKEwjj_b2LwMr3AhVDnGoFHVK9CeQQ4dUDCA0&uact=5&oq=What+are+ARM+processors+used+for%3F&gs_lcp=Cgdnd3Mtd2l6EAMyBggAEBYQHjoHCCMQsAMQJzoHCAAQRxCwAzoHCAAQsAMQQzoKCAAQ5AIQsAMYAToVCC4QxwEQ0QMQ1AIQyAMQsAMQQxgCOhIILhDHARDRAxDIAxCwAxBDGAJKBAhBGABKBAhGGAFQlwJYlwJg1AhoAXABeACAAYIBiAGCAZIBAzAuMZgBAKABAqABAcgBE8ABAdoBBggBEAEYCdoBBggCEAEYCA&sclient=gws-wiz) platforms. If using [amd](https://www.google.com/search?q=what+is+amd+processor&client=firefox-b-d&sxsrf=ALiCzsbyn1nKhulclzmSToEgBNDZ2axZmA%3A1651827409751&ei=0eJ0Yp69LcisqtsPuqO62AI&oq=what+amd+processor&gs_lcp=Cgdnd3Mtd2l6EAEYADIGCAAQBxAeMgYIABAHEB4yBggAEAcQHjIGCAAQBxAeMgYIABAHEB4yBggAEAcQHjIGCAAQBxAeMgYIABAHEB4yBggAEAcQHjIGCAAQBxAeOgQIABANSgQIQRgASgQIRhgAUABYrRBghRxoAHABeACAAYYBiAH3BJIBAzAuNZgBAKABAcABAQ&sclient=gws-wiz) or a other platform, please download <b>correct</b> package)_<br>
(Check: `dpkg --print-architecture`)
<details><summary><b>For 32bit OS</b></summary>
<p>

Download Cloudflared ARM 32bit:
 
Go to https://github.com/cloudflare/cloudflared/releases , right click on `cloudflared-linux-arm` and copy link. In terminal type **"wget copiedlink"** . For example:
```bash
wget https://github.com/cloudflare/cloudflared/releases/download/2021.12.4/cloudflared-linux-arm
```
Rename and copy the cloudflared file to /usr/local/bin/ and update permissions:
```bash 
sudo cp cloudflared-linux-arm /usr/local/bin/cloudflared && sudo chmod +x /usr/local/bin/cloudflared
```
</p>
 </details>


<details><summary><b>For 64bit OS</b></summary>
<p>

Download Cloudflared ARM 64bit:
 
Go to https://github.com/cloudflare/cloudflared/releases , right click on `cloudflared-linux-arm64` and copy link. In terminal type **"wget copiedlink"** . For example :
```bash
wget https://github.com/cloudflare/cloudflared/releases/download/2021.3.0/cloudflared-linux-arm64
```
Rename and copy the cloudflared file to /usr/local/bin/ and update permissions:
```bash  
sudo cp cloudflared-linux-arm64 /usr/local/bin/cloudflared && sudo chmod +x /usr/local/bin/cloudflared
```

</p>
 </details>

#
Check version (after installing Cloudflared 64bit or 32bit):
```bash   
cloudflared -v
```
<p align="center">
 <img src="https://i.imgur.com/Qe3ho9r.jpg">

### Create a cloudflared user to run the daemon

Add user:
```bash
sudo useradd -s /usr/sbin/nologin -r -M cloudflared
```
Download and save the cloudflared config file to /etc/default:
```bash
cd /etc/default && sudo wget https://raw.githubusercontent.com/trinib/Adguard-Wireguard-Unbound-Cloudflare/main/cloudflared
```
Set correct permissions:
```bash
sudo chown cloudflared:cloudflared /etc/default/cloudflared && sudo chown cloudflared:cloudflared /usr/local/bin/cloudflared
```
Download the cloudflared service file and save it to /lib/systemd/system:
```bash
cd /lib/systemd/system && sudo wget https://raw.githubusercontent.com/trinib/Adguard-Wireguard-Unbound-Cloudflare/main/cloudflared.service && cd $h
```
 - Choose DNS provider[<a href="https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/wiki/DNS-Providers#cloudflared-tunnel"><b>click here</b></a>]

Enable the systemd service to run on startup, then start the service:
```bash
sudo systemctl enable cloudflared && sudo systemctl start cloudflared
```
Check status:
```bash
sudo systemctl status cloudflared
```
<p align="center">
 <img src="https://i.imgur.com/DTEPmy1.jpg">
 
 `ctrl + c` to exit status window
#
 
> [!IMPORTANT]
> The cloudflared tool will not receive updates through the package manager. However, you should keep the program update to date. You can either do this manually, or automatically with cron script.

Open cron file:
```bash
crontab -e
```
Paste command at end of file:
```bash
0 3 * * FRI sudo cloudflared update && sudo systemctl restart cloudflared
```
 Will run at 3am every Friday.
    
 
