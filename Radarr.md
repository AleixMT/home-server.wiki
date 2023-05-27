We will follow the official docuemntation that can be foudn [here](https://wiki.servarr.com/radarr/installation#linux).

First we create a script with the command:
```bash
nano RadarrInstall.sh
```

Then we introduce the text in the script and we save. We also need to change the GID to the group that holds the media files, which in our case is `sambashare`.

We will change the guid to `sambashare`. We can keep the port 7878 and the user `radarr` as the default.

```bash
sudo bash RadarrInstall.sh
```

## Use a docker container
```docker
---
version: "2.1"
services:
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - /path/to/data:/config
      - /path/to/movies:/movies #optional
      - /path/to/downloadclient-downloads:/downloads #optional
    ports:
      - 7878:7878
    restart: unless-stopped
```