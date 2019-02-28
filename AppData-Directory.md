Radarr's AppData folder contains the databases (`nzbdrone.db` and `logs.db`), log directory (`logs/`) and web server config (`config.xml`). The path is listed on the System -> Status page in Radarr, but some common locations can be found below.

![System Status About](http://i.imgur.com/W4JuOXU.png)

##### Windows
`C:\ProgramData\Radarr`

##### Ubuntu
`/home/$user/.config/Radarr` (`~/.config/Radarr`)

##### Arch Linux
`/var/lib/radarr`

##### OS X
`/Users/$user/.config/Radarr` (`~/.config/Radarr`)

##### Synology
`/usr/local/radarr/var/.config/Radarr`

##### QNAP
`/share/MD0_DATA/.qpkg/Radarr/Home/.config/` or `/share/CACHEDEV1_DATA/.qpkg/Radarr/Home/.config` depending on how your Volume is set up