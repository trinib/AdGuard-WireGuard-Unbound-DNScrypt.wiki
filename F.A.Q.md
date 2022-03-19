<details><summary>   <h3>What is the DNS (Domain Name System) ?</summary>
<h4> 

The Domain Name System (DNS) is used to identify computers, services, and other resources reachable through the Internet or other Internet Protocol (IP) networks. The resource records contained in the DNS associate domain names with other forms of information. These are most commonly used to map human-friendly domain names to the numerical IP addresses computers need to locate services and devices using the underlying network protocols.

Every device on an IPv4/IPv6 network has a unique identifier, an address called IP address (Internet Protocol address), this address is useful for the device to be identified and reached by other devices. Users familiarized with IPv4 know IP addresses consists of 4 octets ranging between 0 and 255, like 123.221.200.3.
</details>

<details><summary>   <h3>What is a DNS resolver ?</summary>
<h4> 

The client side of the DNS is called a DNS resolver. A resolver is responsible for initiating and sequencing the queries that ultimately lead to a full resolution of the resource sought, e.g. translation of a domain name into an IP address. DNS resolvers are classified by a variety of query methods, such as recursive, non-recursive, and iterative. A resolution process may use a combination of these methods

It manages the “name to address” translation, in which an IP address is matched to domain name and sent back to the computer that requested it. DNS resolvers are also known as [recursive resolvers](https://www.cloudflare.com/learning/dns/dns-server-types#recursive-resolver). Computers are configured to talk to specific DNS resolvers, identified by IP address.
</details>

<details><summary>   <h3>What is DNS query ?</summary>
<h4> 

A DNS query (also known as a DNS request) is a demand for information sent from a user's computer (DNS client) to a DNS server. In most cases a DNS request is sent, to ask for the IP address associated with a domain name. An attempt to reach a domain, is actually a DNS client querying the DNS servers to get the IP address, related to that domain.
</details>

<details><summary>   <h3>How recursive and caching name server works ?</summary>
<h4> 

Every DNS query must start with recursive queries at the root zone of the Domain Name System and each user system would have to implement resolver software capable of recursive operation.

To improve efficiency, reduce DNS traffic across the Internet, and increase performance in end-user applications, the Domain Name System supports DNS cache servers which store DNS query results for a period of time determined in the configuration (time-to-live) of the domain name record in question. Typically, such caching DNS servers also implement the recursive algorithm necessary to resolve a given name starting with the DNS root through to the authoritative name servers of the queried domain. With this function implemented in the name server, user applications gain efficiency in design and operation.
</details>

<details><summary>   <h3>How does Windows/Linux/Android reslove DNS(Advanced) ?</summary>
<h4> 

All system have their way of resolving DNS. Windows was getting issues resolving DoH or DoT(from Adguard Upstream DNS servers feature) and needed to use third party software. Linux seems to work fine. Android system may have issues with resolving DoH/DoT _sometimes_ when testing from 1.1.1.1(minor in my opinion) according to Android versions or custom rooted roms&kernels or network tweak apps/Magisk module.

See full details for [Windows](https://docs.microsoft.com/en-us/windows/win32/dns/dns-start-page) 
See full details for [Linux](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
See full details for [Android](https://source.android.com/devices/architecture/modular-system/dns-resolver)
</details>

<details><summary>   <h3>What is 1.1.1.1 ?</summary>
<h4> 

[1.1.1.1](https://1.1.1.1/) is a public [DNS resolver](https://www.cloudflare.com/learning/dns/dns-server-types#recursive-resolver) operated by Cloudflare that offers a fast and private way to browse the Internet. Unlike most DNS resolvers, 1.1.1.1 does not sell user data to advertisers. In addition, 1.1.1.1 has been measured to be the fastest DNS resolver available.

It offers a fast and private way to browse the Internet. [DNS resolvers](https://www.cloudflare.com/learning/dns/what-is-dns/) translate domains like cloudflare.com into the IP addresses necessary to reach the website (like 104.16.123.96).
</details>

<details><summary>   <h3>What is DNS over TLS ?</summary>
<h4> 

DNS over TLS, or DoT, is a standard for encrypting DNS queries to keep them secure and private. DoT uses the same security protocol, TLS, that HTTPS websites use to encrypt and authenticate communications. (TLS is also known as "[SSL](https://www.cloudflare.com/learning/ssl/what-is-ssl/).") DoT adds TLS encryption on top of the user datagram protocol (UDP), which is used for DNS queries. Additionally, it ensures that DNS requests and responses are not tampered with or forged via [on-path attacks](https://www.cloudflare.com/learning/security/threats/on-path-attack/).
</details>

<details><summary>   <h3>What is DNS over HTTPS ?</summary>
<h4> 

DNS over HTTPS, or DoH, is an alternative to DoT. With DoH, DNS queries and responses are encrypted, but they are sent via the [HTTP](https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/) or [HTTP/2](https://www.cloudflare.com/learning/performance/http2-vs-http1.1/) protocols instead of directly over UDP. Like DoT, DoH ensures that attackers can't forge or alter DNS traffic. DoH traffic looks like other HTTPS traffic – e.g. normal user-driven interactions with websites and web apps – from a network administrator's perspective.

   - In February 2020, the Mozilla Firefox browser began enabling DoH for U.S. users by default. DNS queries from the Firefox browser are encrypted by DoH and go to either Cloudflare or NextDNS. Several other browsers also support DoH, although it is not turned on by default.
</details>

<details><summary>   <h3>What is  DNSSEC ?</summary>
<h4> 

DNSSEC is a mechanism to protect DNS data. It uses digital signatures that adds a layer of trust on top of DNS by providing authentication. When a DNS resolver is looking for [whatever domain](https://blog.cloudflare.com/), the .com name servers help the resolver verify the records returned for cloudflare, and cloudflare helps verify the records returned for blog. The root DNS name servers help verify .com, and information published by the root is vetted by a thorough security procedure, including the [Root Signing Ceremony](https://www.cloudflare.com/dns/dnssec/root-signing-ceremony/).
</details>

<details><summary>   <h3>How does DNS name servers affect website speed ?</summary>
<h4> 

DNS servers or DNS name servers affect your website speed because they need to tell where the website for any particular domain name is located on the internet. And the time they take in doing so adds up to your website load time

The [Domain Name System (DNS)](https://www.cloudflare.com/learning/dns/what-is-dns/) maps, or 'resolves,' domain names to [IP addresses](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/), and because this has to be done before a browser can navigate to and display a website, DNS resolution affects how quickly websites load. For most consumers, their ISP (Internet service provider) assigns DNS resolvers by default, and if the ISP's DNS servers are performing slowly, this slows down Internet speed for that ISP's users.
</details>

<details><summary>   <h3>What makes 1.1.1.1 more secure than other public DNS services ?</summary>
<h4> 

A variety of DNS services support DNSSEC. While this is a good security practice, it does not protect users’ queries from the DNS companies themselves. Many of these companies collect data from their DNS customers to use for commercial purposes, such as selling to advertisers.

By contrast, 1.1.1.1 does not mine user data. Logs are kept for 24 hours for debugging purposes, then they are purged.1.1.1.1 also offers security features not available from many other public DNS services, such as query name minimization. Query name minimization improves privacy by only including in each query the minimum number of information required for that step in the resolution process.
</details>

<details><summary>   <h3>Cloudflare public DNS vs Cloudflared tunnel ? </summary>
<h4> 

- Public DNS :

Public 1.1.1.1 does not block any DNS query. When a browser requests for example.com, 1.1.1.1 simply looks up the answer either in cache or by performing a full recursive DNS query.

Cloudflare does not block or filter any content through the 1.1.1.1 Public DNS Resolver, which is designed for direct, fast DNS resolution, not for blocking or filtering content. Cloudflare does block and filter malware and adult content through 1.1.1.1 for Families, which is designed to help individuals protect their home networks.

- Cloudflare Tunnel :

[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/) provides you with a secure way to connect your resources to Cloudflare without a publicly routable IP address. With Tunnel, you do not send traffic to an external IP — instead, a lightweight daemon in your infrastructure (cloudflared) creates outbound-only connections to Cloudflare’s edge. 

Tunnel can connect HTTP web servers, SSH servers , remote desktops , and other protocols safely to Cloudflare. This way, your origins can serve traffic through Cloudflare without being vulnerable to attacks that bypass Cloudflare !
</details>

<details><summary>   <h3>What is Cloudflared tunneling client daemon service ?</summary>
<h4> 

[Cloudflare daemon](https://github.com/cloudflare/cloudflared) proxies traffic from the Cloudflare network to your origins. This daemon sits between Cloudflare network and your origin (e.g. a webserver). Cloudflare attracts client requests and sends them to you via this daemon, without requiring you to poke holes on your firewall --- your origin can remain as closed as possible.

You can also use cloudflared to access Tunnel origins (that are protected with cloudflared tunnel) for TCP traffic at Layer 4.
</details>

<details><summary>   <h3>How is Cloudflare used in this guide ?</summary>
<h4> 

DoH:
The Cloudflared daemon uses a service [DoH script](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/dns-over-https-client/) as a agentless client for cloudflare 1.1.1.1

DoT:
Uses a Cloudflare [DoT script](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/agentless/dns-over-tls/) in unbound daemon service [configuration](https://unbound.docs.nlnetlabs.nl/en/latest/index.html) file. 
</details>

<details><summary>   <h3>How does multiple DNS resolves in this guide ?</summary>
<h4> 

[AdGuard Home](https://kb.adguard.com/en/android/faq#wtf) is basically a DNS proxy that sends your DNS queries to the upstream servers.You can specify multiple upstream servers in AdGuard Home settings, or you can even specify a DNS server that will be used to resolve specific domains.
</details>

<details><summary>   <h3>How WireGuard works ?</summary>
<h4> 

WireGuard uses modern cryptography and network code to create an encrypted tunnel between two devices. Using some clever strategies, it even works when the client device’s IP address changes. For example, you can switch from mobile data to Wi-Fi without waiting thirty seconds for the VPN to reconnect.

WireGuard securely encapsulates IP packets over UDP. You add a WireGuard interface, configure it with your private key and your peers' public keys, and then you send packets across it. All issues of key distribution and pushed configurations are out of scope of WireGuard.
</details>

<details><summary>   <h3>AdGuard Home vs Pi-Hole ?</summary>
<h4> 

See full details in Adguard Home [wiki](https://github.com/AdguardTeam/AdGuardHome/wiki/Comparison#comparing-adguard-home-to-other-solutions)
</details>

<details><summary>   <h3>AdGuard Home vs other Adblockers ?</summary>
<h4> 

See full details in Adguard Home [blog](https://adguard.com/en/blog/adguard-vs-adaway-dns66.html)
</details>

