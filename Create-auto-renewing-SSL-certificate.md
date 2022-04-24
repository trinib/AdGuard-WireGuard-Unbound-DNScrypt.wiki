<h1 align="center">
A free SSL certificate

<p align="center">
<a href="https://letsencrypt.org/"><b>Let's Encrypt</b></a> or <a href="https://zerossl.com/"><b>ZeroSSL</b></a>
<h2 align="center"><img src="https://i.imgur.com/HpKwGQX.png" width="200">&nbsp;&nbsp;<img src="https://i.imgur.com/LIjs4f3.png" width= "200"></h2>

<h2 align="center"><img src="https://i.imgur.com/glcNifd.gif" width= "700"></h2>

### [An ACME Shell script](https://github.com/acmesh-official/acme.sh) - A pure Unix shell script implementing ACME client protocol 

Install script:
```
curl https://get.acme.sh | sh -s email=my@example.com
```
`IMPORANT:`_After the installation, you must close the current terminal and reopen it to make the alias take effect._

**Using [DNS alias mode](https://github.com/acmesh-official/acme.sh/wiki/dnsapi) for validation from a DNS API access.(Using [Dynu domain](https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/wiki/Create-a-Dynamic-DNS-Hostname-Service))**

Get Dynu API credentials from your [Dynu account](https://www.dynu.com/en-US/ControlPanel/APICredentials):
<h2 align="center"><img src="https://i.imgur.com/XdJkNLg.png" width= "700"></h2>

Export clientId and secret :
```
export Dynu_ClientId=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
export Dynu_Secret=yyyyyyyyyyyyyyyyyyyyyyyyy
```
### Issue a cert from `Zerossl`:
```
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server zerossl
```

### Issue a cert from `Let's Encrypt`:
```
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt
```
or

For Letsencrypt.org _[production](https://community.letsencrypt.org/t/acme-v2-production-environment-wildcards/55578)_ server:
```
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt --preferred-chain "ISRG"
```
For letsencrypt.org _[staging](https://letsencrypt.org/docs/staging-environment/)_ server:
```
acme.sh --issue --dns dns_dynu -d YOUR-DOMAIN --server letsencrypt --preferred-chain "(STAGING) Pretend Pear X1"
```
<h2 align="center"><img src="https://i.imgur.com/CL8Wszw.png" width= "60%"></h2>


Go to AdGuard Home admin panel encryption settings:

- Enter server name

- Check redirect to HTTPS automatically

- Set certificate file path 

- Set certificate private key file


