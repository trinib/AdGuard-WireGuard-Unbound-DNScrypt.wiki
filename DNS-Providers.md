### Cloudflared Tunnel

Open `sudo nano /etc/default/cloudflared` and uncomment your preferred DNS server.<br>
Or do it from command line:



<details><summary>Quad9</summary>

```
sudo sed -i '2s/'#CLOUDFLARED'/'CLOUDFLARED'/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>OpenDNS</summary>

```
sudo sed -i '4s/'#CLOUDFLARED'/'CLOUDFLARED'/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>Cloudflare</summary>

```
sudo sed -i '6s/'#CLOUDFLARED'/'CLOUDFLARED'/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>Google</summary>

```
sudo sed -i '8s/'#CLOUDFLARED'/'CLOUDFLARED'/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>AdGuard</summary>

```
sudo sed -i '10s/'#CLOUDFLARED'/'CLOUDFLARED'/g' /etc/default/cloudflared
```
</p>
 </details>

### Unbound

Open `nano /etc/unbound/unbound.conf.d/unbound.conf` and uncomment your preferred DNS server(remove # in front of lines).<br>
Or do it from command line:

<details><summary>Quad9(Standard)</summary>

```
awk '{sub(/[#]forward-addr: 9.9.9.9/,"forward-addr: 9.9.9.9") || sub(/[#]forward-addr: 149.112.112.112[@]853[#]dns.quad9.net/,"forward-addr: 149.112.112.112@853#dns.quad9.net") || sub(/[#]forward-addr: 2620:fe::10/,"forward-addr: 2620:fe::10") || sub(/[#]forward-addr: 2620:fe::fe:10/,"forward-addr: 2620:fe::fe:10")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>


<details><summary>Quad9(<a href="https://en.wikipedia.org/wiki/EDNS_Client_Subnet"><b>ECS</b></a> support)</summary>

```
awk '{sub(/[#]forward-addr: 9.9.9.11/,"forward-addr: 9.9.9.11") || sub(/[#]forward-addr: 149.112.112.11[@]853[#]dns11.quad9.net/,"forward-addr: 149.112.112.11@853#dns11.quad9.net") || sub(/[#]forward-addr: 2620:fe::11/,"forward-addr: 2620:fe::11") || sub(/[#]forward-addr: 2620:fe::fe:11/,"forward-addr: 2620:fe::fe:11")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>OpenDNS</summary>

```
awk '{sub(/[#]forward-addr: 208.67.222.222/,"forward-addr: 208.67.222.222") || sub(/[#]forward-addr: 208.67.220.220/,"forward-addr: 208.67.220.220") || sub(/[#]forward-addr: 2620:119:35::35/,"forward-addr: 2620:119:35::35") || sub(/[#]forward-addr: 2620:119:53::53/,"forward-addr: 2620:119:53::53")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>Cloudflare</summary>

```
awk '{sub(/[#]forward-addr: 1.1.1.1/,"forward-addr: 1.1.1.1") || sub(/[#]forward-addr: 1.0.0.1/,"forward-addr: 1.0.0.1") || sub(/[#]forward-addr: 2606:4700:4700::1111/,"forward-addr: 2606:4700:4700::1111") || sub(/[#]forward-addr: 2606:4700:4700::1001/,"forward-addr: 2606:4700:4700::1001")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>Google</summary>

```
awk '{sub(/[#]forward-addr: 8.8.8.8/,"forward-addr: 8.8.8.8") || sub(/[#]forward-addr: 8.8.4.4/,"forward-addr: 8.8.4.4") || sub(/[#]forward-addr: 2001:4860:4860::8888/,"forward-addr: 2001:4860:4860::8888") || sub(/[#]forward-addr: 2001:4860:4860::8844/,"forward-addr: 2001:4860:4860::8844")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>AdGuard</summary>

```
awk '{sub(/[#]forward-addr: 94.140.14.14/,"forward-addr: 94.140.14.14") || sub(/[#]forward-addr: 94.140.15.15/,"forward-addr: 94.140.15.15") || sub(/[#]forward-addr: 2a10:50c0::ad1:ff/,"forward-addr: 2a10:50c0::ad1:ff") || sub(/[#]forward-addr: 2a10:50c0::ad2:ff/,"forward-addr: 2a10:50c0::ad2:ff")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

#
Other DNS providers : https://adguard-dns.io/kb/general/dns-providers/

