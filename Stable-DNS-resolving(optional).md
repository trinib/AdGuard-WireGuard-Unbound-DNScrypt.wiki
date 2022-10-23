### Stable DNS resolving
 
Help resolve multiple DNS servers on Windows system and Android browsers. Linux works fine</b><i>(tested on ubuntu)</i>

> **Note**
According to this <a href="https://github.com/trinib/AdGuard-WireGuard-Unbound-DNScrypt/#sometimes-doh-or-dot-shows-no"><b>secton</b></a>, although DoT/DoH sometimes says "no" on 1.1.1.1/help, it actually does query the site in Unbound and DNScrypt. Using third party DNS software cache feature can prevent this issue on 1.1.1.1/help but could be pointless if its just to prevent this issue.

#### Windows 

 * Install Acrylic DNS Proxy: https://mayakron.altervista.org/support/acrylic/Home.htm

 * Go to `C:\Program Files (x86)\Acrylic DNS Proxy` and open `AcrylicConfiguration.ini` file. Delete everything and copy these settings<a href="https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/AcrylicConfiguration.ini"><b>🔗click here🔗</b></a>, only change _**PrimaryServerAddres**_ to your Pi's address.

 * In same folder run `RestartAcrylicService.bat` & `PurgeAcrylicCacheData.bat`

 `TIP:` Troubleshoot IP/DNS Commands
  ```
 ipconfig /release
 ipconfig /renew
 ipconfig /flushdns
  ```
#### Android

 * In whatever browser is used, turn **off** `Use Secure DNS` option if available.

 * There are many DNS changer apps, choose which work best for you.
 
 * Be aware conflicts can occur with custom rooted roms&kernels with build.prop DNS tweaks or apps/magisk module.