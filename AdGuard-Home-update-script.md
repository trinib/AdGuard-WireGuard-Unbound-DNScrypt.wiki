### Create AdGuard Home update script

Currently set for **stable releases** only. For `beta` or `edge`, change channel variable in script(close to end of file)

![bets](https://i.imgur.com/NDhvZVq.png)

Open a new script file and copy&paste script [[click here](https://raw.githubusercontent.com/trinib/AdGuard-WireGuard-Unbound-Cloudflare/main/assets/scripts/update_adguard.sh)]:
```
sudo nano agh_update.sh
```
_Save file(control+x then y then enter):_

Set permission:
```
sudo chmod +x agh_update.sh
```
Run script:
```
sudo ./agh_update.sh
```

_You can use script in cron job, it will just overwrite if no new version_
