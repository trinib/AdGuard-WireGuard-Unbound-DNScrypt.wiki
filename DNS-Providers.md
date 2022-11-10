<p align="center">
 <img src="https://upload.wikimedia.org/wikipedia/commons/5/51/DNS_logo.png" width=200>

<h3 align="center">
DNS provider list : <a href="https://adguard-dns.io/kb/general/dns-providers/"><b>adguard-dns.io/kb/general/dns-providers</b></a>
</h4>

#

### Cloudflared Tunnel

![image](https://user-images.githubusercontent.com/18756975/174670489-e23c7459-282f-43d0-af2c-d1cf78ffa0ec.png)

Open `sudo nano /etc/default/`<a href="https://github.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/blob/main/cloudflared"><b>`cloudflared`</b></a> and uncomment your preferred DNS server(remove # in front of lines).<br>
Or change it from command line:

(IPv4&IPv6 will be activated)
<details><summary>Quad9</summary>

```bash
sudo sed -i '2s/'#'/''/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>OpenDNS</summary>

```bash
sudo sed -i '4s/'#'/''/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>Cloudflare</summary>

```bash
sudo sed -i '6s/'#'/''/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>Google</summary>

```bash
sudo sed -i '8s/'#'/''/g' /etc/default/cloudflared
```

</p>
 </details>

<details><summary>AdGuard</summary>

```bash
sudo sed -i '10s/'#'/''/g' /etc/default/cloudflared
```
</p>
 </details>

-----

### Unbound

![image](https://user-images.githubusercontent.com/18756975/174670663-0a29d8ce-5d48-4320-a04b-46362e63b0f9.png)

Open `sudo nano /etc/unbound/unbound.conf.d/`<a href="https://github.com/trinib/AdGuard-WireGuard-Unbound-DNScrypt/blob/9b8e0759505e121b3a960a9e97d4a3997b9ef0be/unbound.conf#L171"><b>`unbound.conf`</b></a> and uncomment your preferred DNS server(remove # in front of lines).<br>
Or change it from command line:

(IPv4&IPv6 will be activated)
<details><summary>Quad9</summary>

```bash
awk '{sub(/[#]forward-addr: 9.9.9.9/,"forward-addr: 9.9.9.9") || sub(/[#]forward-addr: 149.112.112.112[@]853[#]dns.quad9.net/,"forward-addr: 149.112.112.112@853#dns.quad9.net") || sub(/[#]forward-addr: 2620:fe::10/,"forward-addr: 2620:fe::10") || sub(/[#]forward-addr: 2620:fe::fe:10/,"forward-addr: 2620:fe::fe:10")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>


<details><summary>OpenDNS</summary>

```bash
awk '{sub(/[#]forward-addr: 208.67.222.222/,"forward-addr: 208.67.222.222") || sub(/[#]forward-addr: 208.67.220.220/,"forward-addr: 208.67.220.220") || sub(/[#]forward-addr: 2620:119:35::35/,"forward-addr: 2620:119:35::35") || sub(/[#]forward-addr: 2620:119:53::53/,"forward-addr: 2620:119:53::53")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>Cloudflare</summary>

```bash
awk '{sub(/[#]forward-addr: 1.1.1.1/,"forward-addr: 1.1.1.1") || sub(/[#]forward-addr: 1.0.0.1/,"forward-addr: 1.0.0.1") || sub(/[#]forward-addr: 2606:4700:4700::1111/,"forward-addr: 2606:4700:4700::1111") || sub(/[#]forward-addr: 2606:4700:4700::1001/,"forward-addr: 2606:4700:4700::1001")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>Google</summary>

```bash
awk '{sub(/[#]forward-addr: 8.8.8.8/,"forward-addr: 8.8.8.8") || sub(/[#]forward-addr: 8.8.4.4/,"forward-addr: 8.8.4.4") || sub(/[#]forward-addr: 2001:4860:4860::8888/,"forward-addr: 2001:4860:4860::8888") || sub(/[#]forward-addr: 2001:4860:4860::8844/,"forward-addr: 2001:4860:4860::8844")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

<details><summary>AdGuard</summary>

```bash
awk '{sub(/[#]forward-addr: 94.140.14.14/,"forward-addr: 94.140.14.14") || sub(/[#]forward-addr: 94.140.15.15/,"forward-addr: 94.140.15.15") || sub(/[#]forward-addr: 2a10:50c0::ad1:ff/,"forward-addr: 2a10:50c0::ad1:ff") || sub(/[#]forward-addr: 2a10:50c0::ad2:ff/,"forward-addr: 2a10:50c0::ad2:ff")}1' /etc/unbound/unbound.conf.d/unbound.conf > unbound.conf && sudo mv unbound.conf /etc/unbound/unbound.conf.d/
```

</p>
 </details>

-----

### Stubby

![image](https://user-images.githubusercontent.com/18756975/174671254-836ba72e-e0c2-4da8-828e-213224454291.png)


Open `sudo nano /etc/stubby/`<a href="https://github.com/trinib/AdGuard-WireGuard-Unbound-DNScrypt/blob/9b8e0759505e121b3a960a9e97d4a3997b9ef0be/stubby.yml#L133"><b>`stubby.yml`</b></a> and uncomment your preferred DNS server(remove # in front of lines).<br>
Or change it from command line:

(IPv4&IPv6 will be activated)
<details><summary>Quad9</summary>

```bash
sudo sed -i '148,151s/'#'/''/g' /etc/stubby/stubby.yml && sudo sed -i '256,259s/'#'/''/g' /etc/stubby/stubby.yml
```

</p>
 </details>

<details><summary>Cloudflare</summary>

```bash
sudo sed -i '138,141s/'#'/''/g' /etc/stubby/stubby.yml && sudo sed -i '256,259s/'#'/''/g' /etc/stubby/stubby.yml
```
_Need to set idle_timeout to 9000_
```bash
sudo sed -i '36s/'1000'/'9000'/g' /etc/stubby/stubby.yml
```

</p>
 </details>

<details><summary>Google</summary>

```bash
sudo sed -i '157,160s/'#'/''/g' /etc/stubby/stubby.yml || sudo sed -i '275,278s/'#'/''/g' /etc/stubby/stubby.yml
```

</p>
 </details>

<details><summary>Adguard</summary>

```bash
sudo sed -i '162,165s/'#'/''/g' /etc/stubby/stubby.yml && sudo sed -i '280,283s/'#'/''/g' /etc/stubby/stubby.yml
```

</p>
 </details>


