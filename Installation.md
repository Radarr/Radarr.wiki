### Windows ###

* Download the desired [release](https://github.com/Radarr/Radarr/releases) and extract the *.zip* anywhere.
* Run `Radarr.exe` as Administrator, once (this gives Radarr network access).
* Create a new folder called `Bin` in `C:\ProgramData\Radarr\`
* Copy the contents of the *.zip* into the `C:\ProgramData\Radarr\Bin` folder.
* Run `ServiceInstall.exe` from `C:\ProgramData\Radarr\Bin`.

Radarr is now installed as a service set to auto start, check that it is running by opening <http://localhost:7878> in your browser. If the web-ui opens and works, installation is complete. If it doesn't, open the Services tab in Task Manager, find Radarr, right click and choose "Start"

Don't forget to use UNC paths like `//Server/Share` instead of mapped network drives like `M:\Movies`.

### Debian/Ubuntu ###

Install dependencies:

    apt update && apt install libmono-cil-dev curl mediainfo

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr) or use [Install on Debian 8 and Ubuntu 16.04](http://www.htpcguides.com/install-radarr-on-debian-8-jessie/).

### Fedora ###

Install dependencies:

    dnf install mono-core mono-devel mono-locale-extras curl mediainfo

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr).

### Arch Linux ###

[Radarr AUR package](https://aur.archlinux.org/packages/radarr/)

    pacaur -S radarr

### Manually Install Radarr ###

Download and extract the latest [release](https://github.com/Radarr/Radarr/releases) from github, changing the url below to match.

    cd /opt
    wget $( curl -s https://api.github.com/repos/Radarr/Radarr/releases | grep linux.tar.gz | grep browser_download_url | head -1 | cut -d \" -f 4 )
    tar -xvzf Radarr.develop.*.linux.tar.gz

To run Radarr on startup, follow [this Wiki article](https://github.com/Radarr/Radarr/wiki/Autostart-on-Linux) relevent to your Distro.

### FreeBSD Jail
Before starting, find the latest *.linux.tar.gz* [release](https://github.com/Radarr/Radarr/releases) to use below. The example URL will *not* work.

```bash
pkg update && pkg upgrade
pkg install mono mediainfo sqlite3
#needed this to stop error:Could not find libgdiplus. Cannot test if image is corrupt.: Couldn't load GDIPlus library
pkg install libgdiplus

cd /usr/local/
fetch https://github.com/Radarr/Radarr/releases/download/latest/Radarr.develop.latest.linux.tar.gz
tar -zxvf Radarr.develop.*.linux.tar.gz
rm Radarr.*.linux.tar.gz
echo "/usr/local/bin/mono /usr/local/Radarr/Radarr.exe" > /etc/rc.d/radarr
chmod 555 /etc/rc.d/radarr
#this is needed for updates within Radarr
ln -s /usr/local/bin/mono /bin

restart your jail
use your browser and navigate to jail_ip:7878
```