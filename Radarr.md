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