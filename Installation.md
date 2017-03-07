### Windows ###

* Extract the ZIP archive somewhere.
* Run `Radarr.exe` once.
* Create a new folder called Bin in `C:\ProgramData\Radarr\Bin`
* Copy all the contents of the extracted archive into the Bin folder.
* Run `ServiceInstall.exe`

Radarr should now be installed as a service and auto started, check it is running by Navigating to <http://localhost:7878>. If the web-ui opens and works, installation is complete. If nothing happens, open Task Manager to the services tab, find Radarr, right click and choose "Start"

### Debian/Ubuntu ###

Install dependencies:

    apt update && apt install libmono-cil-dev curl mediainfo

Now proceed to **Set up Radarr**

--

### Fedora ###

Install dependencies:

    dnf install mono-core mono-devel mono-locale-extras curl mediainfo

Now proceed to **Set up Radarr**

--

### Arch Linux ###

[Radarr AUR package](https://aur.archlinux.org/packages/radarr/)

    pacaur -S radarr

--

### Set up Radarr ###

Change to the install directory. In this case, /opt.

    cd /opt

Get the latest tar link from https://github.com/Radarr/Radarr/releases and pull it to the install directory with wget.

    wget https://github.com/Radarr/Radarr/releases/download/v0.2.0.99/Radarr.develop.0.2.0.99.linux.tar.gz

Extract the tar file.

    tar -xvzf Radarr.develop.0.2.0.99.linux.tar.gz

To run Radarr on startup, follow [this Wiki article](https://github.com/Radarr/Radarr/wiki/Autostart-on-Linux) relevent to your Distro.