
Sonarr is an application accessible by web browser which monitorizes what series and TV shows you follow in order to download its episodes. It has many configurations and you can connect it to a torrent tracker indexer such as Jacket, which allows you to use many torrent trackers as only one (the Jackett tracker).

You can also take a look to [this guide](https://wiki.servarr.com/sonarr/settings#standard-episode-format) to understand the naming of episodes using this software. 

To install Sonarr take a look at the [official download page of sonar for Ubuntu Linux](https://sonarr.tv/#downloads-v3-linux-ubuntu). Add the key of the sonar repository and install it via apt:

```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 2009837CBFFD68F45BC180471F4F90DE2A9B4BF8
echo "deb https://apt.sonarr.tv/ubuntu focal main" | sudo tee /etc/apt/sources.list.d/sonarr.list
sudo apt update
sudo apt install -y sonarr

```

While installing it will ask for an user, a mask and a configuration file, which you can leave as default. When the group is asked, type sambashare, so by using the same group as our shares there will be no problem when downloading in the same folders, so we can use Sonarr to feed content to our media libraries.

Browse to the IP of the machine who is serving sonarr in your web browser:

```
http://localhost:8989/
```