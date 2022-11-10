<p align="center">
 <img src="https://i.imgur.com/KjijPQJ.png" width=300px>

<p align="center">
The new firewall for the modern Internet. <a href="https://nextdns.io/"><b>NextDNS</b></a> protects you from all kinds of security threats, blocks ads and trackers on websites and in apps and provides a safe and supervised Internet for kids — on all devices and on all networks. <br>You can sign up for a free account with a limited quota of network queries<i>(300,000 queries/month)</i>

#

Can only use one DNS security protocol at a time (DoH or DoT)

### DNS over TLS

Unbound configurations forward-zone:

```
forward-addr: 45.90.28.0#xxxxxx.dns1.nextdns.io
forward-addr: 2a07:a8c0::#xxxxxx.dns1.nextdns.io
forward-addr: 45.90.30.0#xxxxxx.dns2.nextdns.io
forward-addr: 2a07:a8c1::#xxxxxx.dns2.nextdns.io
``` 
_xxxxxx is NextDNS [account ID](https://my.nextdns.io/login)_

### DNS over HTTPS

[NextDNS CLI Client](https://github.com/nextdns/nextdns)

### Using Installer
```bash
sh -c "$(curl -sL https://nextdns.io/install)"
```
_If installer fails, manually install it_

select **no** for:
- Setup as a router
- Enable caching
- Automatically setup local host DNS


### Manual Install

Install the binary:
```bash
sudo wget -qO /usr/share/keyrings/nextdns.gpg https://repo.nextdns.io/nextdns.gpg
echo "deb [signed-by=/usr/share/keyrings/nextdns.gpg] https://repo.nextdns.io/deb stable main" | sudo tee /etc/apt/sources.list.d/nextdns.list
sudo apt install apt-transport-https # only necessary on Debian
sudo apt update
sudo apt install nextdns
```

Open NextdDNS configuration file and replace port `53`(using by Unbound) to `5335`:
```bash
sudo nano /etc/nextdns.conf
```
```bash
control /var/run/nextdns.sock
cache-max-age 0s
detect-captive-portals false
hardened-privacy false
auto-activate true
listen localhost:5335
listen ip6-localhost:5335
forwarder mycompany.com.=https://dns.nextdns.io/XXXXX   ## optional
forwarder mycompany2.com.=https://dns.nextdns.io/XXXXX  ## optional
cache-size 100MB
discovery-dns
timeout 5s
max-ttl 10s
mdns all
use-hosts true
setup-router false
config XXXXX  ## your ID account in NEXT-DNS
log-queries false
report-client-info true
bogus-priv true
max-inflight-requests 256
```
Add to AdGuard servers:
```bash
127.0.0.1@5335
```

Commands:
 - `nextdns install` or `nextdns start`

 - `systemctl status nextdns.service`

 - ` nextdns log `
  
 -  `nextdns cache-keys`
 


### With DNScrypt-proxy : [Discussion#37](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/discussions/37)

## Test : https://test.nextdns.io/