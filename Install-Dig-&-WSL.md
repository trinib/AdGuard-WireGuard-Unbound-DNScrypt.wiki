[BIND9](https://www.isc.org/bind/) dig(domain information groper) is a flexible tool for interrogating DNS name servers. It performs DNS lookups and displays the answers that are returned from the name server(s) that were queried. It is useful for network troubleshooting and for educational purposes. Other lookup tools tend to have less functionality.
### [dig manual](https://linux.die.net/man/1/dig)

#
# Installation
### BIND9 version [9.16.x](https://www.isc.org/download/) and its tools is the last branch of development with native support for _Windows_

- [Download zip](https://downloads.isc.org/isc/bind9/9.16.48/BIND9.16.48.x64.zip), open and run `BINDInstall.exe` file.

- Install BIND in the following directory: `C:\Program Files\ISC BIND 9`. Select the `Tools Only check box`.
- Once BIND is installed, open `Control Panel`, and then open `System`.
- Open `advanced system settings` from right tab, click `Environment Variables`.
- Under `System Variables`, select Path, and then click Edit.
- At the end of the path in the Edit System Variable window, add `C:\Program Files\ISC BIND 9\bin`, and then click OK.
- In the Edit Variables window, click OK. In the System properties window, click OK.
- Open new terminal window and run `dig -v` to check version and confirm its installed.
#
## Option 2
### Use Windows Subsystem for Linux(WSL) to get the latest versions of dig from [dnsutils package](https://packages.debian.org/buster/dnsutils) or [build BIND9](https://github.com/isc-projects/bind9/blob/main/doc/arm/build.inc.rst)
> [!CAUTION]
> Using WSL 2 which is only available in Windows 11 or Windows 10(Version 1903, Build 18362 or later). Use WSL 1 for older builds.

- Download the latest package:

[x64 based PC](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) <br>
[arm64 based PC](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_arm64.msi)

> [!TIP]
> If you're not sure what kind of machine you have, open Command Prompt or PowerShell and enter:
> ```bash
> systeminfo | find "System Type"
> ```

- Open PowerShell as administrator and enable `Virtual Machine Platform` & `Windows Subsystem for Linux`:
```bash
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
```bash
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

- Restart your machine to complete the installation and then select `WSL version 2` using PowerShell as administrator:
```bash
wsl --set-default-version 2
```

- Install a Linux distribution from Microsoft Store app or if store is not available, you can download files manually from https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions or use command line to install Linux distributions .


  - #### _Command line method_ (easiest method)

To get a list of all available distros:
```bash
wsl -l -o
```
Install Distro:
```bash
wsl --install -d YourDistroName
```

  - #### _Download file method_

Once the distribution has been downloaded, navigate to the folder containing the download and run the following command in that directory _(right click in folder, select "open Powershell here")_, where app-name is the name of the Linux distribution .appx or .appxBundle file.
```bash
Add-AppxPackage .\app_name.appx
```

<br>

Once the process of installing your Linux distribution with WSL is complete _(it will be installed to Windows Apps)_, open the distribution using the start menu search.

<p align="left">
<img src="https://i.imgur.com/Lzt3RS2.png" width= "300px"></p>

You will be asked to create a username and password for your Linux distribution. Once finish it can be started in PowerShell using `wsl` command and check dig version using `dig -v`.<br>
If dig not installed, run:
```bash
sudo apt install dnsutils
```
#
### For Android install termux from its [repo](https://github.com/termux/termux-app/releases)(PlayStore version is outdated)

Upgrade packages:
```bash
pkg upgrade
```
Install dig:
```bash
pkg install dnsutils
```
----
### Basic commands

To query domain “A” record
```bash
dig google.com
```

Query specific name server
```bash
dig google.com @8.8.8.8
```

Specify port number
```bash
dig @8.8.8.8 -p 53 google.com
```

Using IPv4 & IPv6<br>
By default dig queries are running over the IPv4 network, we can specify to use the IPv4 with the “-4” option, or alternatively to use the IPv6 with the “-6” option.
```bash
dig -4 @8.8.8.8 google.com  
```
```bash
dig -6 @2001:4860:4860::8888 google.com
```
Localhost
```bash
dig @127.0.0.1 google.com  
```
```bash
dig @fe80::1 google.com
```

