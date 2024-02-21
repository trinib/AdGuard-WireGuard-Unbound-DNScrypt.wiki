
<h1 align="center"><b>Dynamic DNS service</b></a></h1>

<p align="center">
<b>You can choose any of these websites:</b>
<p align="center">
<a href="https://www.dynu.com/"><img src="https://i.imgur.com/0MUVjFU.png" width=220px height=60px></a>
<p align="center">
<a href="https://freedns.afraid.org/"><img src="https://i.imgur.com/wu29VlI.pngg" width=220px height=60px></a>
<p align="center">
<a href="https://www.duckdns.org/"><img src="https://i.imgur.com/avh2ROy.png" width=220px height=60px></a>

#
> [!IMPORTANT]
> In this guide, logs and scripts(cron job) path are set to save in, or point at _**Pi's home directory**_`/home/pi`.<br>
> For examples, in:
> ```bash
> echo url="https://api.dynu.com/nic/update?username=USERNAME&password=PASSWORD" | curl -k -o /home/pi/dynu.log -K -
> ```
> ```bash
> */5 * * * * sudo /home/pi/dynu.sh >/dev/null 2>&1
> ```
> If using other OS, change the location - `/home/pi`. For example in Ubuntu is `home/YourUsername`.

> [!TIP]
> To check any system's home directory path, Simply type the following command:<br>
> ```bash
> echo $HOME
> ```


#        
# DYNUDNS 

1. Create account at https://www.dynu.com/en-US/ControlPanel/CreateAccount/

2. Go to https://www.dynu.com/en-US/ControlPanel/DDNS/ and select add domain

<p align="center">
 <img src="https://i.imgur.com/3RRTPBF.jpg" width=800px height=550px>

3. Enter any name in host and select a domain in top level options for example : `trinibvpn.freeddns.org`

<p align="center">
 <img src="https://i.imgur.com/I1wyqim.jpg" width=800px height=500px>
 
### IPv4

4. Need to install <a href="https://ddclient.net/"><b>DDclient</b></a> to update external **IPv4** address when it changes:
```bash           
sudo apt-get install ddclient -y
```
_It will show to a setup screen, keep pressing enter until installation is done._
        
5. Open DDclient configuration file:
```bash  
sudo nano /etc/ddclient.conf
```
6. Copy&Paste text below, just change to your username, password, domain name:
```bash    
# ddclient configuration for Dynu
#
# /etc/ddclient.conf
# Check every 5 minutes
daemon=600
# Log update msgs to syslog
syslog=no
# Record PID in file
pid=/var/run/ddclient.pid
# Get ip from server
use=web, web=checkip.dynu.com/, web-skip='IP Address'
# IP update server
server=api.dynu.com
protocol=dyndns2
# Your info
login=USERNAME
password=PASSWORD
DOMAINNAME
```
7. Put all the parameters in the configuration file before running DDclient:
```bash 
sudo /usr/sbin/ddclient -daemon 300 -syslog
```
8. Start DDclient daemon:
```bash
sudo systemctl restart ddclient && sudo systemctl start ddclient
```
Reboot router and check in dynu control panel to see if IPv4 updated. _(keep note on the last external IP you had or manually change it to something random in dynu settings before)_
 
### IPv6

Need to use a `update URL` command script method for IPv6 because DDclient can only update one record (A or AAA) at a time according to <a href="https://github.com/ddclient/ddclient/blob/master/docs/ipv6-design-doc.md#design-doc-ipv6-support"><b>docs</b></a>.
 
9. Need to create a script file to update dns service:
```bash
sudo nano dynu.sh
```
10. Copy&Paste this line but with your own username and passowrd:
```bash
echo url="https://api.dynu.com/nic/update?username=USERNAME&password=PASSWORD" | curl -k -o /home/pi/dynu.log -K -
```
11. Set permission to the file:
```bash
sudo chmod 700 dynu.sh
```
12. Run this command to check if dynudns updated. Go to https://www.dynu.com/en-US/ControlPanel/DDNS/ and under `LAST UPDATED`, you will see time updated.
```bash
sudo /home/pi/dynu.sh
```
13. Use a cron job to make the script run every 5 minutes:
```bash
crontab -e
```
  - Add the following at the bottom of crontab:
```bash
*/5 * * * * sudo /home/pi/dynu.sh >/dev/null 2>&1
```
      
DONE !
#     
# FREEDNS

1. Create account at https://freedns.afraid.org/

2. Click on “Add a subdomain” on the left and enter any subdomain name and pick any domain, but for destination put `0.0.0.0` to check if your external IP updates.

<p align="center">
 <img src="https://i.imgur.com/YHZC7J8.jpg">

3. Create a script to update external **IP** address when it changes:
```bash          
sudo nano free.sh
```    
4. Copy&Paste this line but with your token:
```bash
echo url="https://freedns.afraid.org/dynamic/update.php?YOURTOKEN" | curl -k -o /home/pi/free.log -K -
```       
 * To get token go to https://freedns.afraid.org/dynamic/ and click `direct url` at the botton.At the end of the link in address bar you will see token
    
 <p align="center">
  <img src="https://i.imgur.com/oR4Icyw.jpg">
        
5. Set permission to the file :
```bash    
sudo chmod 700 free.sh
```
6. Run this command to check if freedns updated. Go to https://freedns.afraid.org/subdomain/ and check if destination option changed to your external IP(both records are updated A and AAA).
```bash
sudo /home/pi/free.sh
```
7. Use a cron job to make the script run every 5 minutes
```bash
crontab -e
```
  - Add the following at the bottom of crontab:
```bash
*/5 * * * * sudo /home/pi/free.sh >/dev/null 2>&1
```
  
#        

### Optional:

- Use DDclient instead to update IP for freedns.afraid.org, copy&paste text below in /etc/ddclient.conf:
```bash    
daemon=5m
timeout=10
syslog=no # log update msgs to syslog
#mail=root # mail all msgs to root
#mail-failure=root # mail failed update msgs to root
pid=/var/run/ddclient.pid # record PID in file.
ssl=yes # use ssl-support. Works with
# ssl-library

use=if, if=eth0
server=freedns.afraid.org
protocol=freedns
login=YOUR FREEDNS LOGIN
password=YOUR FREEDNS PASSWORD
your.freedns.domain
```

- Use cron script 
<p align="center">
 <img src="https://i.imgur.com/oAtvCHB.png">

`New` Cron script(Update Interface v2) recently added [[click here](https://freedns.afraid.org/dynamic/v2/)]

<br>
DONE !

#       
# DUCKDNS

1. Create account at https://www.duckdns.org/

2. Verfy reCAPTCHA and add any domain name

<p align="center">
 <img src="https://i.imgur.com/K8m6Jhf.jpg">

3. Create a script to update DNS service:
```bash
sudo nano duck.sh
```
4. Copy&Paste this line but with your own domain name and token :
```bash
echo url="https://www.duckdns.org/update?domains=YOURDOMAIN&token=YOURVALUE" | curl -k -o /home/pi/duck.log -K -
```
 * Get token on the site main page

<p align="center">
 <img src="https://i.imgur.com/zG47ril.jpg">

5. Set permission to the file :
```bash
sudo chmod 700 duck.sh
```
6. Run this command to check if duckdns updated. Go to https://www.duckdns.org/ and under `CHANGED`, you will see time updated
```bash
sudo /home/pi/duck.sh
```
7. Use a cron job to make the script run every 5 minutes
```bash
sudo crontab -e
```
  - Add the following at the bottom of crontab:
```bash
*/5 * * * * sudo /home/pi/duck.sh >/dev/null 2>&1
```
DONE !