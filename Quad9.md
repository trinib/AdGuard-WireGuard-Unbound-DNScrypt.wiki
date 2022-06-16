<p align="center"> 
![quad9_social_min_final_ce674aaced](https://user-images.githubusercontent.com/64448768/174038655-726b6f24-fe26-4294-847b-a7bb15318a5d.png)





<p align="center">
An open DNS recursive service for free security and high privacy
Quad9 is a free service that replaces your default ISP or enterprise Domain Name Server (DNS) configuration. When your computer performs any Internet transaction that uses the DNS (and most transactions do), Quad9 blocks lookups of malicious host names from an up-to-the-minute list of threats. This blocking action protects your computer, mobile device, or IoT systems against a wide range of threats such as malware, phishing, spyware, and botnets, and it can improve performance in addition to guaranteeing privacy. The Quad9 DNS service is operated by the Swiss-based Quad9 Foundation, whose mission is to provide a safer and more robust Internet for everyone.

#
Service Addresses & Features

### Recommended: Malware Blocking, DNSSEC Validation (this is the most typical configuration)

```
IPv4
9.9.9.9

149.112.112.112

IPv6
2620:fe::fe

2620:fe::9

HTTPS
https://dns.quad9.net/dns-query

TLS
tls://dns.quad9.net
```

### Secured w/ECS: Malware blocking, DNSSEC Validation, [ECS enabled](https://www.quad9.net/support/faq#edns)

```
IPv4
9.9.9.11

149.112.112.11

IPv6
2620:fe::11

2620:fe::fe:11

HTTPS
https://dns11.quad9.net/dns-query

TLS
tls://dns11.quad9.net

```

###  Unsecured: No Malware blocking, no DNSSEC validation (for experts only!)


```
IPv4
9.9.9.10

149.112.112.10

IPv6
2620:fe::10

2620:fe::fe:10

HTTPS
https://dns10.quad9.net/dns-query

TLS
tls://dns10.quad9.net

```