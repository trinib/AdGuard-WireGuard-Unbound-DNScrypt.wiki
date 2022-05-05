<p align="center">
 <img src="https://raw.githubusercontent.com/DNSCrypt/dnscrypt-proxy/master/logo.svg"><br><a href="https://github.com/DNSCrypt/dnscrypt-proxy"><b>DNScrypt</b></a> is a flexible DNS proxy, with support for modern encrypted DNS protocols such as DNSCrypt v2, DNS-over-HTTPS, Anonymized DNSCrypt and ODoH (Oblivious DoH)



### Installation

#### Ubuntu

DNSCrypt-Proxy 2.x is included in Ubuntu 18.10+ repositories:
```
sudo apt install dnscrypt-proxy
```

#### Debian

Add debian testing repository:
```
echo "deb https://deb.debian.org/debian/ testing main" | sudo tee /etc/apt/sources.list.d/testing.list
```

Pin Repository

This step is required so that you don't pull in packages that don't follow your system version. Create file `sudo nano /etc/apt/preferences.d/pinning.pref` and add the following:

```
Package: *
Pin: release a=stable
Pin-Priority: 900

Package: *
Pin: release a=testing
Pin-Priority: 500

Package: *
Pin: release a=unstable
Pin-Priority: 100
```

Install DNSCrypt-Proxy:
```
sudo apt install -t testing dnscrypt-proxy
```

<h3>Disable <a href="https://github.com/DNSCrypt/dnscrypt-proxy/wiki/systemd#disable-systemd-socket-activation"><b>systemd socket activation</b></a></h3>
Main Developer - Mr Frank Denis suggests to not using systemd socket at all.

<br>
<br>

Disable socket:
```
sudo systemctl stop dnscrypt-proxy.socket
sudo systemctl disable dnscrypt-proxy.socket
```
Comment all `systemd socket` related options (e.g. Also=dnscrypt-proxy.socket) found in both files.
```
sudo nano /lib/systemd/system/dnscrypt-proxy.service
sudo nano /lib/systemd/system/dnscrypt-proxy-resolvconf.service
```
Restart systemd and DNSCrypt-Proxy:
```
sudo systemctl daemon-reload && sudo systemctl restart dnscrypt-proxy.service
```
#
### With Unbound
If using with **_Unbound_**, run DNScrypt-proxy as a forwarder for a local DNS cache if not using dnscrypt-proxy's cache feature, otherwise, every single query will make a round-trip to the upstream resolver which is redundant caching. 

In order to forward queries from a local DNS cache, dnscrypt-proxy should listen on a port different from the default 53, since the DNS cache itself needs to listen on 53(using by Unbound) and query dnscrypt-proxy on a different port.

#### Edit DNSCrypt-Proxy configuration file
Open dnscrypt-proxy config file `sudo nano /etc/dnscrypt-proxy/dnscrypt-proxy.toml` and add in:

```
listen_addresses = ['127.0.0.1:53000', '[::1]:53000']
server_names = ['cloudflare', 'cloudflare-ipv6']
```

#### Configure Unbound to forward address
Open `sudo nano /etc/unbound/unbound.conf.d/unbound.conf` and add the following to forward-zones:
```
  forward-addr: 127.0.0.1@53000
  forward-addr: ::1@53000
```
`IMPORTANT:`If DNScrypt and Stubby are both set to run as a forwarder, they **cannot** be used together else redundant caching will occur.