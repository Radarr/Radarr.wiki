### Windows ###

* Download the desired [release](https://github.com/Radarr/Radarr/releases) and extract the *.zip* anywhere.
* Run `Radarr.exe` once.
* Create a new folder called `Bin` in `C:\ProgramData\Radarr\`
* Copy the contents of the *.zip* into the Bin folder.
* Run `ServiceInstall.exe`

Radarr should now be installed as a service and auto started, check it is running by Navigating to <http://localhost:7878>. If the web-ui opens and works, installation is complete. If nothing happens, open Task Manager to the services tab, find Radarr, right click and choose "Start"

Don't forget to use UNC paths like `//Server/Share` instead of mapped network drives like `M:\Movies`.

### Debian/Ubuntu ###

Install dependencies:

    apt update && apt install libmono-cil-dev curl mediainfo

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr)

### Fedora ###

Install dependencies:

    dnf install mono-core mono-devel mono-locale-extras curl mediainfo

Now proceed to [Manually Install Radarr](/Radarr/Radarr/wiki/Installation#manually-install-radarr)

### Arch Linux ###

[Radarr AUR package](https://aur.archlinux.org/packages/radarr/)

    pacaur -S radarr

### Manually Install Radarr ###

Download and extract the latest [release](https://github.com/Radarr/Radarr/releases) from github.

    cd /opt
    wget https://github.com/Radarr/Radarr/releases/download/v0.2.0.99/Radarr.develop.0.2.0.99.linux.tar.gz
    tar -xvzf Radarr.develop.0.2.0.99.linux.tar.gz

To run Radarr on startup, follow [this Wiki article](https://github.com/Radarr/Radarr/wiki/Autostart-on-Linux) relevent to your Distro.