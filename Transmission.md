We need to install a torrent client so Radarr can add its own torrents to download. We will use Transmission for this case, which is a very light open-source Torrent client which also comes with UI interface and web browser access. We need to configure the web UI so we can set the credentials used to start downloading torrent and to know the port that we need to attack to access the web UI of the torrent client. 

In the case of the transmission client it is listening by default to port 9091 and we will not set a passworded access. 


## Transmission installed as service

I am going to use [this Ubuntu Help tutorial](https://help.ubuntu.com/community/TransmissionHowTo) to configure Transmission as a service, so we can easily start it and it is available since system boot. 

Transmission usually comes by default in Ubuntu but we can install it by typing in a terminal:
```bash
sudo add-apt-repository ppa:transmissionbt/ppa
sudo apt-get update
sudo apt-get install transmission-daemon -y

```

And then stop the service by typing:

```bash
sudo service transmission-daemon stop

```

Notice that we do this not because we do not want it to run while we configure it, it is because Transmission overwrites its configuration files if it is running. You need to stop its service, add your configuration and start the service again. 

Now we have to edit `/var/lib/transmission-daemon/info/settings.json` to add our own configuration:

There is some interesting configuration to do in Transmission preferences such as: 
* Downloads: Save completed torrent in 
“download-dir”: `/samba/bigdata/disk/_Torrent`
* Downloads: Save incomplete torrent in
 "incomplete-dir": `/samba/bigdata/disk/_IncompleteTorrent`
, "incomplete-dir-enabled": true
* Remote: Allow access only to these IP directions. Here add the direction 192.168.0.* so we can access Transmission from other machines in the same LAN or connected to the VPN.
* `rpc-whitelist`: "127.0.0.1", “192.168.0.*”
* Remote: Change the default port for incoming HTTP connection for remote control, so it does not collide with the port of transmission-gtk.
 "rpc-port": 9096,
* Remote: Change the IP address used by transmission to bind the Web UI. If you leave it with localhost IP you would not be able to access transmission from the LAN or VPN.
 “rpc-bind-address”: 192.168.0.155
* Files: Change the default umask so we can access files downloaded from Transmission from other user accounts.
"umask": 2,
* We can change the credentials so we have a different login name, instead of user transmission with pass transmission
 "rpc-username": “transmission”,
 “rpc-password”: “password”.
* Port used for the actual Torrent protocol (change it to avoid conflicts with other Transmission instances):
 “peer-port”: 51415


## Configuring our services back to sonarr

Now, back to the Sonarr interface accessible via browser we need to go to Sonarr → settings → Indexers → Add indexer →  torznab/all and add Jackett as an indexer. In the URL use localhost, the port that Jackett uses and the direction torznab/all so sonarr can access jacket via API REST. The URL should be something like `localhost:9117/torznab/all`. Copy the API key of Jackett into the dialog too. Leave the API path and the rest of parameters. 

Also we need to go to settings → Download clients → Add download client → Add Transmission as the download client by submitting its connection data as with Jackett.

I noticed that I had problems when configuring the Transmission client using a password authentication, so I just set 

    "rpc-authentication-required": false,

in `/etc/transmission-daemon/settings.json` to avoid using it. 


## Usage
To use Sonarr when it is already configured you need to access it using a web browser. Add TV shows that you are interested in so Sonarr adds a new torrent to download when new chapters are published, for example.

## Transmission installed as docker container
```bash
sudo docker pull lscr.io/linuxserver/transmission:latest
```

Docker compose:
```docker-compose
---
version: "2.1"
services:
  transmission:
    image: lscr.io/linuxserver/transmission:latest
    container_name: transmission
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - TRANSMISSION_WEB_HOME= #optional
      - USER= #optional
      - PASS= #optional
      - WHITELIST= #optional
      - PEERPORT= #optional
      - HOST_WHITELIST= #optional
    volumes:
      - /path/to/data:/config
      - /path/to/downloads:/downloads
      - /path/to/watch/folder:/watch
    ports:
      - 9091:9091
      - 51413:51413
      - 51413:51413/udp
    restart: unless-stopped
```

### Debug commands
* Shell access whilst the container is running: `docker exec -it transmission /bin/bash`
* To monitor the logs of the container in realtime: `docker logs -f transmission
* Container version number `docker inspect -f '{{ index .Config.Labels "build_version" }}'`
* transmission image version number `docker inspect -f '{{ index .Config.Labels "build_version" }}' lscr.io/linuxserver/transmission:latest`