Jackett is a torrent indexer which comes already with hundreds of torrent indexers preinstalled. It allows you to add all of those trackers to sonarr, radarr or lidarr. 

Download the latest jacket release from the [official repository](https://github.com/Jackett/Jackett/releases). Decompress the downloaded file into your home folder and to run Jackett as a service by following the instructions given in the `README.md` of the official repository:

To install Jackett as a service, open a Terminal, `cd` to the jackett folder and run:

```bash
sudo ./install_service_systemd.sh

```

You will need root permissions to install the service. The service will start on each logon. You can always stop it by running: 

```bash
sudo systemctl stop jackett
```

You can start it again using: 

```bash
sudo systemctl start jackett
```

## Installation using docker

https://hub.docker.com/r/linuxserver/sonarr


Logs are stored as usual under `~/.config/Jackett/log.txt` and also can be seen by using:

```bash
journalctl -u jackett.service

```

After starting Jackett, access to `HTTP://localhost:9117`, add some public torrent trackers (the green ones) by clicking to the green button at the right of each server and copy the API key of Jackett.

## sonarr docker compose file:
```docker
---
version: "2.1"
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /path/to/data:/config
      - /path/to/tvseries:/tv #optional
      - /path/to/downloadclient-downloads:/downloads #optional
    ports:
      - 8989:8989
    restart: unless-stopped
```

Add all the indexes possible in the web UI. 

We should add FlareResolver to access all the possible tracker indexes. We can use a docker-compose.yml for this purpose