# Installing Docker
* [Get Started with Docker for Windows](https://docs.docker.com/docker-for-windows/)
* [Get Docker for Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntu/)
* [Get Docker for Fedora](https://docs.docker.com/engine/installation/linux/fedora/)
* [Install Docker on Arch Linux](https://docs.docker.com/engine/installation/linux/archlinux/)
* [Docker on FreeBSD](https://wiki.freebsd.org/Docker)

# Pick Release or Nightly
* Release: [linuxserver/radarr](https://hub.docker.com/r/linuxserver/radarr/)
* Nightly: [hotio/radarr](https://hub.docker.com/r/hotio/radarr/)

Follow the directions on their site to get everything setup and working.

# Create systemd service file

```bash
sudo nano /etc/systemd/system/docker-radarr.service
```

Copy/Paste the following into nano and change `<YOURTIMEZONE>` + `<LOCALPATH>` accordingly:

See [this link](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for timezones.

```systemd
[Unit]
Description=Radarr docker container
Requires=docker.service
After=docker.service

[Service]
Restart=always
RestartSec=30

ExecStart=/usr/bin/docker run --rm \
                              --name radarr \
                              --network host \
                              -e PUID=1000 \
                              -e PGID=1000 \
                              -e TZ=<YOURTIMEZONE> \
                              -v /<LOCALPATH>/config:/config \
                              -v /<LOCALPATH>/downloads:/downloads \
                              -v /<LOCALPATH>/movies:/movies \
                              linuxserver/radarr

ExecStop=/usr/bin/docker stop radarr

[Install]
WantedBy=multi-user.target
```

Save the file using keyboard combo <kbd>Ctrl</kbd>+<kbd>o</kbd>, exit with <kbd>Ctrl</kbd>+<kbd>x</kbd> and set permissions using the command:

```bash
sudo chmod 644 /etc/systemd/system/docker-radarr.service
```

Enable the service on boot and start it:

```bash
sudo systemctl enable docker-radarr
sudo systemctl start docker-radarr
```

The first time you'll start the container it can take a while because it will need to download the docker image. If you want to prevent this you can do a pull first with:

```bash
sudo docker pull linuxserver/radarr
```

Let's check if it's running:

```bash
sudo systemctl status docker-radarr
```

Output should be like this if it's running OK:

```bash
● docker-radarr.service - Radarr container
   Loaded: loaded (/etc/systemd/system/docker-radarr.service; enabled; vendor preset: enabled)
   Active: active (running) since ma 2017-01-16 00:29:57 CET; 14h ago
 Main PID: 9946 (docker)
    Tasks: 7
   Memory: 3.7M
      CPU: 46ms
   CGroup: /system.slice/docker-radarr.service
           └─9946 /usr/bin/docker run --rm --name radarr --network=host -e PUID=1000 -e PGID=1000 -e TZ=<YOURTIMEZONE> -v ...

jan 16 00:30:01 server docker[9946]: -------------------------------------
jan 16 00:30:01 server docker[9946]: User uid:    1000
jan 16 00:30:01 server docker[9946]: User gid:    1000
jan 16 00:30:01 server docker[9946]: -------------------------------------
jan 16 00:30:01 server docker[9946]: [cont-init.d] 10-adduser: exited 0.
jan 16 00:30:01 server docker[9946]: [cont-init.d] 30-config: executing...
jan 16 00:30:01 server docker[9946]: [cont-init.d] 30-config: exited 0.
jan 16 00:30:01 server docker[9946]: [cont-init.d] done.
jan 16 00:30:01 server docker[9946]: [services.d] starting services
jan 16 00:30:01 server docker[9946]: [services.d] done.
```

Try going to [http://your-ip-address:7878](http://your-ip-address:7878) in your browser.

If you like to stop the container:

```bash
sudo systemctl stop docker-radarr
```

# Updating the docker image

Execute the following commands:

```bash
sudo docker pull linuxserver/radarr
sudo systemctl restart docker-radarr
```

If you want to automate this, you can use the following script (let it run with a systemd timer):

```bash
#!/bin/bash

images=(     linuxserver/jackett  linuxserver/radarr  linuxserver/sonarr )
containers=( jackett              radarr              sonarr             )
services=(   docker-jackett       docker-radarr       docker-sonarr      )

for ((i=0; i<${#images[*]}; i++)); do
    echo "Pulling docker image: ${images[i]}"
    docker pull ${images[i]}
    if [[ $(docker inspect --type=image --format='{{.Id}}' ${images[i]}) != $(docker inspect --type=container --format='{{.Image}}' ${containers[i]}) ]]; then
        echo "Restarting service: ${services[i]}"
        systemctl restart ${services[i]}
    fi
done
```

Modify the variables `images`, `containers` and `services` according to your system. This script will only restart a service/container if the docker image was updated by `docker pull`.

# Doing some cleanup

With these commands you can do some cleanup of docker images and containers:

```bash
# Remove leftover containers
sudo docker ps -a -f status=exited -q | xargs -r sudo docker rm

# Remove leftover images
sudo docker images --no-trunc -q -f dangling=true | xargs -r sudo docker rmi

# Remove dangling volumes
sudo docker volume ls -qf dangling=true | xargs -r sudo docker volume rm
```