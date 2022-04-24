### Delete in allowed IPs `0.0.0.0/0, ::/0`  

Because it routes all traffic to your home network which will be slow. You need send traffic through your local addresses only.

 * First you need to replace it with your network gateway but setting the last number to a zero and <a href="https://www.google.com/search?q=prefix+length+explained&client=firefox-b-d&sxsrf=ALeKk036Jc9vJl73zVXf0yyZs5UlKRlNRQ%3A1621083125589&ei=9cOfYI66I5-qwbkPkdWxkAk&oq=prefix+length+explained&gs_lcp=Cgdnd3Mtd2l6EAMyBggAEAcQHjoHCCMQsAMQJzoHCAAQRxCwA1CUJ1iUJ2CiKmgBcAJ4AIABsAGIAdQCkgEDMC4ymAEAoAEBqgEHZ3dzLXdpesgBCcABAQ&sclient=gws-wiz&ved=0ahUKEwjOiOie3cvwAhUfVTABHZFqDJIQ4dUDCA0&uact=5"><b>prefix length</b></a> to 24. For example: `192.168.1.1/24` to `192.168.1.0/24` or like my ISP router `192.168.100.1/24` to `192.168.100.0/24`.

<p align="center">
 <img src="https://i.imgur.com/x4m6Pbl.jpg" width=450px height=500px>

### PLEASE READ ! BE AWARE !
`IMPORTANT`: If your network has IP addresses for devices that ends with a 3 digit number (more than 24), for example: 192.168.100.`254`, you will not be able to route properly from outside network because applying 24 only allows numbers 1 through 24. You need to instead put `0` to route out of the 24 range For example : `192.168.100.0/0`. 

_Or you can change IP range on your router (in my experience you might get a tiny bit better speeds cause it will not route unnecessary allowed IP addresses over the 24 range)_.
<p align="center">
 <img src="https://i.imgur.com/ZZ4aMUI.jpg" width=750px height=550px>

## IPv6
If you are using IPv6, when connected to WiFi you need to enter in WireGuard allowed IPs `fe80::1/0` as well. For example `192.168.100.0/0, fe80::1/0`

When connected to Ethernet cable on a `Windows PC`, you need to enter `::1` in IPv6 address in "Internet Protocol Version 6(TCP/IPv6)" preferred DNS server.

Then go to https://ipv6leak.com/ and you should see "_Your IPv6 is not leaking_".
#

_If anyone knows any tweaks to get better traffic speed for wireguard, please contribute._


