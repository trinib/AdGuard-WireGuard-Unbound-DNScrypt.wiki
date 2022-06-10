<h3 align="center">
STUBBY

<p align="center">
Stubby is an application that acts as a local DNS Privacy stub resolver (using DNS-over-TLS). Stubby encrypts DNS queries sent from a client machine (desktop or laptop) to a DNS Privacy resolver increasing end user privacy

<br>
<br>
<br>

**1**. Create stubby user account:
```
sudo useradd -M stubby && sudo usermod -L stubby && sudo usermod -a -G stubby stubby
```

**2**. Download needed packages and library components:


```
sudo apt install -y libyaml-dev && sudo apt install -y libuv1-dev && sudo apt install -y check && sudo apt install -y git && sudo apt install -y cmake && sudo apt install -y libidn2-dev && sudo apt install -y libsystemd-dev && sudo apt install -y libev-dev && sudo apt install -y libssl-dev && sudo apt install -y libunbound-dev
```
 - Need to download [this library](https://packages.debian.org/sid/libuv1-dev) according to system architecture:<br>
(Check: `dpkg --print-architecture`)

>sudo apt install -y libuv1-dev:[arm64](https://www.google.com/search?q=what+is+arm64+architecture&client=firefox-b-d&sxsrf=ALiCzsZ4IYqtP9wS4ZPI6dAgmrCtCirjgQ%3A1654721246625&ei=3gqhYrDjJdizkvQPxO-tuAw&ved=0ahUKEwiwyu2A3Z74AhXYmYQIHcR3C8cQ4dUDCA0&uact=5&oq=what+is+arm64+architecture&gs_lcp=Cgdnd3Mtd2l6EAMyBQgAEIAEOgcIIxCwAxAnOgcIABBHELADOgYIABAeEAdKBAhBGABKBAhGGABQ9QJY8glg9AxoAnABeACAAXSIAdUBkgEDMS4xmAEAoAECoAEByAEJwAEB&sclient=gws-wiz)<br>
sudo apt install -y libuv1-dev:[armhf](https://www.google.com/search?q=what+is+armhf+architecture&client=firefox-b-d&sxsrf=ALiCzsYQX4aRkBmbCtqJ_NxLkgMvtJZ_JA%3A1654721214976&ei=vgqhYoabO7CbwbkPgPqoaA&ved=0ahUKEwiG8uHx3J74AhWwTTABHQA9Cg0Q4dUDCA0&uact=5&oq=what+is+armhf+architecture&gs_lcp=Cgdnd3Mtd2l6EAMyBAgjECc6BwgAEEcQsANKBAhBGABKBAhGGABQiQVYiQVggghoAnABeACAAWOIAWOSAQExmAEAoAEByAEIwAEB&sclient=gws-wiz)<br>
sudo apt install -y libuv1-dev:[amd64](https://www.google.com/search?q=what+is+amd64+architecture&client=firefox-b-d&sxsrf=ALiCzsaYYKTaQRfvCwjYi04Uk8KyZ5p-xw%3A1654721118558&ei=XgqhYujJIen5wbkP5Yea4Ag&ved=0ahUKEwjo8OTD3J74AhXpfDABHeWDBowQ4dUDCA0&uact=5&oq=what+is+amd64+architecture&gs_lcp=Cgdnd3Mtd2l6EAMyBQgAEIAEMgYIABAeEAg6BwgAEEcQsANKBAhBGABKBAhGGABQ6wFY6wFgggVoAXABeACAAXGIAXGSAQMwLjGYAQCgAQKgAQHIAQjAAQE&sclient=gws-wiz)<br>
sudo apt install -y libuv1-dev:[i386](https://www.google.com/search?q=what+is+i386+architecture&client=firefox-b-d&sxsrf=ALiCzsb5TFaUmgbJRKJzhaZH9dOQkvkMyA%3A1654721111502&ei=VwqhYvGlHqHlkvQP5-q5sAo&oq=what+is+i386+&gs_lcp=Cgdnd3Mtd2l6EAEYADIFCAAQgAQyBQgAEIAEMgUIABCABDIGCAAQHhAWMgYIABAeEBYyBggAEB4QFjIGCAAQHhAWMgYIABAeEBYyBggAEB4QFjIGCAAQHhAWOgcIABBHELADOgcIABCwAxBDSgQIQRgASgQIRhgAUCpYKmCGB2gBcAF4AIABgAGIAYABkgEDMC4xmAEAoAEByAEJwAEB&sclient=gws-wiz)

**3**. Download [getdns](https://github.com/getdnsapi/getdns) repo:
```
git clone https://github.com/getdnsapi/getdns.git
```

**4**. Enter working subdirectory:
```
cd getdns && git checkout master && git submodule update --init
```

**5**. Create a build directory:
```
mkdir build && cd build
```

**6**. Build latest Stubby package:
``` 
cmake -DBUILD_STUBBY=ON ..
```

**7**. Make and install:
```
make && sudo make install
```

**8**. Remove and re-create stubby yml file and copy&paste these settings[[click here](https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/stubby.yml)] and save (control+x then y then enter):
```
sudo rm /usr/local/etc/stubby/stubby.yml && sudo nano /usr/local/etc/stubby/stubby.yml
```

**9**. **[OPTIONAL]** Change location of `dnssec_trust_anchors` to unbound anchors on [line 57](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/blob/68726b2c1e24d1940ac82775be9aa76748f564d2/stubby.yml#L57)

> Stubby notice:<br>
> From release 1.2.0, getdns comes with built-in DNSSEC
> trust anchor management.  External trust anchor management,
> for example with unbound-anchor, is no longer necessary
> and no longer recommended.

> Previously installed trust anchors, in the default location 
>  will be preferred and used for DNSSEC validation, however
>  getdns will fallback to trust-anchors obtained via built-in
>  trust anchor management when the anchors from the default
>  location fail to validate the root DNSKEY rrset.

If had build unbound from source, set location to `/etc/unbound/root.key`<br>
Edit in file manually or add it from command line:
```
awk '{sub(/[/]var/,"") && sub(/lib/,"etc")}1' /usr/local/etc/stubby/stubby.yml > stubby.yml && sudo mv stubby.yml /usr/local/etc/stubby/
```
Or disable and use built-in DNSSEC:
```
awk '{sub(/dnssec_trust/,"#dnssec_trust")}1' /usr/local/etc/stubby/stubby.yml > stubby.yml && sudo mv stubby.yml /usr/local/etc/stubby/
```
_(if you do not set path or disable, it will output a error in logs)_

**10**. Forward Stubby address in Unbound upstreams. Open `nano /etc/unbound/unbound.conf.d/unbound.conf` and uncomment Stubby addresses(remove # infront of lines [169](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/blob/68726b2c1e24d1940ac82775be9aa76748f564d2/unbound.conf#L169)&[170](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/blob/68726b2c1e24d1940ac82775be9aa76748f564d2/unbound.conf#L170))<br>
Or do it from command line:
```
awk '{sub(/[#]forward-addr: 127.0.0.1@8053/,"forward-addr: 127.0.0.1@8053") || sub(/[#]forward-addr: ::1@8053/,"forward-addr: ::1@8053")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

#
### Create service to boot at startup:
```
sudo nano /lib/systemd/system/stubby.service
```

Copy and save:
```service
[Unit]
Description=stubby DNS resolver
Wants=network-online.target
After=network-online.target

[Service]
User=stubby
DynamicUser=yes
CacheDirectory=stubby
WorkingDirectory=/var/cache/stubby
ExecStart=/usr/local/bin/stubby
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
```

Enable and start stubby service:
```
sudo systemctl enable stubby && sudo systemctl start stubby
```
_**Reboot**_

Check status:
```
sudo systemctl status stubby
```
![image](https://user-images.githubusercontent.com/18756975/172184013-29bab108-6966-45e7-895d-225fa572262d.png)
