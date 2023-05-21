[Homer](https://github.com/bastienwirtz/homer) is a static content page generator. It allows an easy configuration of an HTML file to display as an initial web page to access the service on your LAN.

To install it clone, cd into folder and edit `docker-compose.yml` file:

```bash
git clone https://github.com/bastienwirtz/homer
cd home
nano docker-compose.yml

```

and add:

```docker
volumes:
      - /var/www/homer/:/www/assets
ports:
  - 8080:8080

```

Then create that directory `/var/www/homer` and run the container:

```bash
mkdir -p /var/www/homer
docker-compose up -d

```

You can edit the file `/var/www/homer/config.yml` file to edit the front page. 

They have a guide [here](https://github.com/bastienwirtz/homer/blob/main/docs/configuration.md) to edit this file and custom your own Homer instance. You can find the icons that are used in the configuration [on this](https://fontawesome.com/) page. You may also notice that everything that you put in the `/var/www/homer/` is in the “assets” folder, path that you can use in this configuration file.

```
 ---
# Homepage configuration
# See https://fontawesome.com/icons for icons options

title: "Dashboard"
subtitle: "Customizer"
#logo: "logo.png"
icon: "fas fa-skull-crossbones" # Optional icon

header: true
footer: '<p>Great power comes with great responsibility - Spiderman</p>' # set false if you want to hide it.

# Optional theme customization
theme: default
colors:
  light:
    highlight-primary: "#3367d6"
    highlight-secondary: "#4285f4"
    highlight-hover: "#5a95f5"
    background: "#f5f5f5"
    card-background: "#ffffff"
    text: "#363636"
    text-header: "#ffffff"
    text-title: "#303030"
    text-subtitle: "#424242"
    card-shadow: rgba(0, 0, 0, 0.1)
    link: "#3273dc"
    link-hover: "#363636"
  dark:
    highlight-primary: "#3367d6"
    highlight-secondary: "#4285f4"
    highlight-hover: "#5a95f5"
    background: "#131313"
    card-background: "#2b2b2b"
    text: "#eaeaea"
    text-header: "#ffffff"
    text-title: "#fafafa"
    text-subtitle: "#f5f5f5"
    card-shadow: rgba(0, 0, 0, 0.4)
    link: "#3273dc"
    link-hover: "#ffdd57"

# Optional message
message:
  #url: https://b4bz.io
  style: "is-dark" # See https://bulma.io/documentation/components/message/#colors for styling options.
  title: "Custom web application control panel"
  icon: "fa fa-skull"
  content: "Here we find our installed applications in order to launch them"

# Optional navbar
# links: [] # Allows for navbar (dark mode, layout, and search) without any links
links:
  - name: "Github Page"
    icon: "fab fa-github"
    url: "https://github.com/AleixMT/Linux-Auto-Customizer"
    target: "_blank" # optional html a tag target attribute
  - name: "Webpage"
    icon: "fas fa-book"
    url: "https://autocustomizer.github.io"
  # this will link to a second homer page that will load config from additionnal-page.yml and keep default config values as in config.yml file
  # see url field and assets/additionnal-page.yml.dist used in this example:
  #- name: "another page!"
    #icon: "fas fa-file-alt"
    #url: "#additionnal-page" 

# Services
# First level array represent a group.
# Leave only a "items" key if not using group (group name, icon & tagstyle are optional, section separation will not be displayed).
services:
  - name: "Applications"
    icon: "fas fa-cloud"
    items:
      - name: "Awesome app"
        logo: "assets/tools/sample.png"
        subtitle: "Bookmark example"
        tag: "app"
        url: "https://www.reddit.com/r/selfhosted/"
        target: "_blank" # optional html a tag target attribute
      - name: "Another one"
        logo: "assets/tools/sample2.png"
        subtitle: "Another application"
        tag: "app"
        url: "#"
  - name: "Services"
    icon: "fas fa-hammer"
    items:
      -  name: "Router"
         logo: "assets/tools/sample.png"
         subtitle: "Admin page"
         tag: "app"
         url: "http://router.lan"
         target: "_blank" # optional html a tag target attribute
      -  name: "Transmission"
         logo: "assets/tools/sample.png"
         subtitle: "Torrent client"
         tag: "app"
         url: "http://transmission.lan"
         target: "_blank" # optional html a tag target attribute
  - name: "Media"
    icon: "fas fa-camera"
    items:
      -  name: "Sonarr"
         logo: "assets/tools/sample.png"
         subtitle: "TV Series"
         tag: "app"
         url: "http://sonarr.lan"
         target: "_blank" # optional html a tag target attribute
      -  name: "Jackett"
         logo: "assets/tools/sample.png"
         subtitle: "Torrent tracker indexer"
         tag: "app"
         url: "http://jacket.lan"
         target: "_blank" # optional html a tag target attribute
```

