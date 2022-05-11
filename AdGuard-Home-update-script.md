### Create AdGuard Home update script

_Currently only works for **stable releases** only, beta and edge will have to be done manually._

Open a new script file and copy&paste script [[click here](https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh)]
```
sudo nano agh_update.sh
```
_Save file(control+x then y then enter)_

Set permission
```
sudo chmod +x agh_update.sh
```
Run script
```
sudo ./agh_update.sh
```

_You can use script in cron job, it will just overwrite if no new version_
