Currently set for **stable releases** only. For `beta` or `edge`, change channel variable in script(close to end of file).<br>
Or change it from command line when script is [downloaded](https://github.com/trinib/AdGuard-WireGuard-Unbound-DNScrypt/wiki/AdGuard-Home-update-script#or-download-script-and-run-manually):
```bash
sed -i '498s/'release'/'beta'/g' update_adguard.sh
```

![bets](https://i.imgur.com/NDhvZVq.png)


Run script(for stable only) through network from command line:
```bash
curl -s -L https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh | sh
```

#### Or download [script](https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh) and run manually:

```bash
wget https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh
```
_Save file(control+x then y then enter):_

Set permission:
```bash
sudo chmod +x update_adguard.sh
```
Run script:
```bash
sudo ./update_adguard.sh
```

### Optional
You can autorun script in [cron job](https://www.google.com/search?q=How+does+cron+job+work%3F&client=firefox-b-d&sxsrf=ALiCzsbaAmCCZqLJt2cOtQ3UXn7wxrWD3Q%3A1651353477111&ei=hadtYt-vBoavqtsP_fGX4Ak&ved=0ahUKEwifhpuL27z3AhWGl2oFHf34BZwQ4dUDCA0&uact=5&oq=How+does+cron+job+work%3F&gs_lcp=Cgdnd3Mtd2l6EAMyBggAEBYQHjoHCAAQRxCwAzoHCAAQsAMQQ0oECEEYAEoECEYYAFDTAVjTAWDRBmgBcAF4AIABfYgBfZIBAzAuMZgBAKABAqABAcgBCcABAQ&sclient=gws-wiz), it will just overwrite if no new version.<br>
Example:
```bash
0 3 * * WED sudo ./update_adguard.sh
```
or with curl(for stable only, edit script with other channel and use link from your own repo)
```bash
0 3 * * WED curl -s -L https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh | sh
```
