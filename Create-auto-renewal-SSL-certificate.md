<h1 align="center">
A free <a href="https://www.google.com/search?q=What+is+purpose+of+SSL+certificate%3F&client=firefox-b-d&sxsrf=APq-WBsi9wVR8QaPcOuMXEpKVMqtOxrI-A%3A1650799271342&ei=pzJlYvDEFJbUkPIP48mPkAY&ved=0ahUKEwiwtKfByqz3AhUWKkQIHePkA2IQ4dUDCA0&uact=5&oq=What+is+purpose+of+SSL+certificate%3F&gs_lcp=Cgdnd3Mtd2l6EAMyBggAEBYQHjIGCAAQFhAeOgcIABBHELADOgcIABCwAxBDOgoIABDkAhCwAxgBOhUILhDHARCvARDUAhDIAxCwAxBDGAI6EgguEMcBENEDEMgDELADEEMYAkoECEEYAEoECEYYAVC7AVi7AWDnBGgBcAF4AIABbYgBbZIBAzAuMZgBAKABAqABAcgBE8ABAdoBBggBEAEYCdoBBggCEAEYCA&sclient=gws-wiz"><b>SSL certificate</b></a>

<p align="center">
<a href="https://letsencrypt.org/"><b>Let's Encrypt</b></a> or <a href="https://zerossl.com/"><b>ZeroSSL</b></a>
<h2 align="center"><img src="https://i.imgur.com/LIjs4f3.png" width="200" height="50"><img src="https://i.imgur.com/HpKwGQX.png" width= "200" height="50"></h2>

<h2 align="center"><img src="https://user-images.githubusercontent.com/18756975/167276464-ee01c0f1-2084-41e5-9ea5-d4d6b39c27ec.gif" width= "700"</h2>

### [An ACME Shell script](https://github.com/acmesh-official/acme.sh) - A pure Unix shell script implementing ACME client protocol 

Install script:
```bash
curl https://get.acme.sh | sh -s email=my@example.com
```
> [!IMPORtANT]
> After the installation, you must close the current terminal and reopen it to make the alias take effect.

### acme.sh is in constant development, so it's strongly recommended to use the latest code

Enable auto upgrade:
```bash
acme.sh --upgrade --auto-upgrade
```
Disable auto upgrade:
```bash
acme.sh --upgrade --auto-upgrade 0
```

#
**Using [DNS api access](https://github.com/acmesh-official/acme.sh/wiki/dnsapi) from [Dynu](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/wiki/Create-a-DNS-domain-hostname) to add the txt record to issue and renew a certificate**

Get Dynu API credentials from your [Dynu account](https://www.dynu.com/en-US/ControlPanel/APICredentials):
<h2 align="center"><img src="https://i.imgur.com/XdJkNLg.png" width= "700"></h2>

Export ClientId and Secret :
```bash
export Dynu_ClientId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export Dynu_Secret=yyyyyyyyyyyyyyyyyyyyyyyyy
```
### Issue a cert from `Zerossl`:
```bash
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server zerossl
```

### Issue a cert from `Let's Encrypt`:
```bash
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt
```
or

For Letsencrypt.org _[production](https://community.letsencrypt.org/t/acme-v2-production-environment-wildcards/55578)_ server:
```bash
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt --preferred-chain "ISRG"
```
For letsencrypt.org _[staging](https://letsencrypt.org/docs/staging-environment/)_ server:
```bash
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt --preferred-chain "(STAGING) Pretend Pear X1"
```
<h1 align="center"><img src="https://i.imgur.com/ZkUcfdn.png" width= "65%"></h1>


Go to AdGuard Home admin panel encryption settings:

- Enter server name

- Check redirect to HTTPS automatically

- Set certificate file path 

- Set certificate private key file

#
## Issue certificate commands for other services:

### FreeDNS

Export credentials:
```bash
export FREEDNS_User="yourusername"
export FREEDNS_Password="yourpassword"
```
Issue certificate:
```bash
acme.sh --issue --dns dns_freedns -d YOUR-DOMAIN --server CERT
```

### DuckDNS

Export credentials:
```bash
export DuckDNS_Token="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```
Issue certificate:
```bash
acme.sh --issue --dns dns_duckdns -d YOUR-DOMAIN --server CERT
```