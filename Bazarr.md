Sonarr and Radarr companion to download subtitles automatically. Sources:
* https://forum.terra-master.com/en/viewtopic.php?t=2515
* https://wiki.bazarr.media/Getting-Started/Setup-Guide/
* https://hub.docker.com/r/linuxserver/bazarr

```bash
sudo docker pull lscr.io/linuxserver/bazarr:amd64-latest
mkdir -p ~/Bazarr/config
nano ~/Bazarr/docker-compose.yaml
```

Write the docker compose:
```docker
{
version: "2.1"
services:
  bazarr:
    image: lscr.io/linuxserver/bazarr
    container_name: bazarr
    environment:
      - PUID=1000
      - PGID=132  # Sambashare user GID
      - TZ=Europe/London
    volumes:
      - /home/aleixmt/Bazarr/config:/config
      - /samba/media/disk/_Pelis:/movies  # Optional
      - /samba/media/disk/_Anime:/tv  # Optional
      - /samba/media/disk/_Series:/series  # Optional
    ports:
      - 6767:6767
    restart: unless-stopped
}
```

Now go to Sonarr and Radarr and go to settings → General → Security → API key and copy each API key. Then go to `192.168.0.155:6767` and go to Bazarr → Settings → General → Sonarr / Radarr

Add the configuration by adding the API key, setting the corresponding port for each service and the address `192.168.0.155`

Then go to settings → languages and create a new profile called default. Previously add all your desired languages in the language filter.

Bazarr will download all the subtitles with the desired characteristics in the list in order starting from the first language of the profile. Cutoff is used to tell radarr where to stop following the list if subtitiles have been found. If not will continue after the cutoff. 

We also have exclude audio, which skips the entry if the audio format matches the language at that level. For example, I do not want spanish subtitles if audio is in spanish so I should mark that option for that language. 

Forced are normal subtitiles (?) and HI means Hearing impaired which are subtitiles for deaf persons. (?) I left them marked 

Then go to settings → providers and add all the subtitle providers that you want, preferably with your configured languages from the profile.

Then go to the series / movies which should be synchronized with sonarr / radarr respectively and click on the serie that you want subtitiles from, click on edit serie → and check your profile.
