```
sudo docker pull jellyfin/jellyfin:latest
mkdir -p /srv/jellyfin/{config,cache}
docker run -d -v /srv/jellyfin/config:/config -v /srv/jellyfin/cache:/cache -v /sambashare/media/disk:/media --net=host --restart=unless-stopped jellyfin/jellyfin:latest 
```

port 8096 by default
