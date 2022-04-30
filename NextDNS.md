<p align="center">
 <img src="https://i.imgur.com/KjijPQJ.png" width=300px>

<p align="center">
The new firewall for the modern Internet. The new firewall for the modern Internet. <a href="https://nextdns.io/"><b>NextDNS</b></a> protects you from all kinds of security threats, blocks ads and trackers on websites and in apps and provides a safe and supervised Internet for kids — on all devices and on all networks. <br>You can sign up for a free account with a limited quota of network queries<i>(300,000 queries/month)</i>

#

_**Only use one DNS security at a time (DoH or DoT)**_

### DNS over TLS

Unbound configurations forward-zone:

```
forward-addr: 45.90.28.0#xxxxxx.dns1.nextdns.io
forward-addr: 2a07:a8c0::#xxxxxx.dns1.nextdns.io
forward-addr: 45.90.30.0#xxxxxx.dns2.nextdns.io
forward-addr: 2a07:a8c1::#xxxxxx.dns2.nextdns.io
``` 
_xxxxxx is NextDNS [account ID](https://my.nextdns.io/login)_

#

### DNS over HTTPS

[NextDNS CLI Client](https://github.com/nextdns/nextdns)

```
sh -c "$(curl -sL https://nextdns.io/install)"
```
select **no** for:
- Setup as a router
- Enable caching
- Automatically setup local host DNS

If port bind issues<br>
Open nextdns configuration file and replace port `53` to `5335`:
```
sudo nano /etc/nextdns.conf
```
`systemctl status nextdns.service`<br>
`nextdns run`


## Test : https://test.nextdns.io/