---

* Not complete -> Under Writing
* Some screenshot are missing: will be generated when wiki done :)

---

I think, you know the Google Home app of your smartphone<br>
It is used to control the connected devices<br>
We are therefore going to create the extension in order to control MMM-Bugsounet from this application!<br>

# Process

SmartHome needs to receive and send data<br>
Send data it's not a problem ;)<br>
Receive data in live from google Server in live get a little more complex<br>
And again... it's use https protocal<br>
So I tried to simplify as much as possible (as usual) the installation<br>

# Pre-Require

* Domaine name or DynDNS (or equivalent) account
* a Router
* An Google Account: For using Google Home app with your SmartPhone

# Screenshot

## Google Home `MMM-Bugsounet` icon

![MMM-Bugsounet](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/MMM-BugsounetDevice.jpg)

## On the App
![app1](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/1_app.jpg)

![app2](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/2_app.jpg)

![app3](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/3_app.jpg)

# What can this plugin do?

It's able to control plugin :)

* `EXT-Screen`: for Force turn on/off screen
* `EXT-Volume`: for volume and mute/unMute control
* `EXT-Spotify`: Play/previous/next/pause
* `EXT-FreeboxTV`: display FreeboxTV and control it with source
* `EXT-RadioPlayer`: listening Radio channel with source 
* `EXT-Pages`: change the page with CH +/-
* `stop`: for stop all working EXTs
* You can restart, close MagicMirror²
* You can reboot, shutdown your system

---

# SmartHome guide:

## Installation

Execute `npm run setup:EXT-SmartHome` in the MMM-Bugsounet's folder.

```sh
cd ~/MagicMirror/modules/MMM-Bugsounet
npm run install:EXT-SmartHome
```

Define your module definition configuration in config.js file of MagicMirror

```js
{
  module: "MMM-Bugsounet/EXTs/EXT-SmartHome",
  config: {
    debug: false,
    username: "admin",
    password: "admin",
    CLIENT_ID: null
  }
},
```

Notes:

* It's an example
* For better security, best way don't use default username and password
* `username` and `password` field will be defined together in accord with Google Action

| Option  | Description | Type | Default |
| ------- | --- | --- | --- |
| debug | enable or not debug mode | Boolean | false
| username | Define your Google Action username for login | String | admin
| password | Define your Google Action password for login | String | admin

## It's time to change default `username` and `password` of `MMM-Bugsounet` configuration

why ?<br>
You will have access from internet to `MMM-Bugsounet` so, for security, it's better to don't use default `username` and `password`<br>
`EXT-SmartHome` will use `MMM-Bugsounet` http(s) server for google smarthome serving<br>
[This part](https://github.com/bugsounet/MMM-Bugsounet/wiki/MMM%E2%80%90Bugsounet#configuration) will help and replace it by your own !

Note: We don't change `username` and `password` of `EXT-SmartHome` at this moment

## Domaine name with fixed WAN ip address or DynDNS

### What's IP WAN /IP LAN ?

* `IP WAN` is your ip from Internet
* `IP LAN` is your device ip from your local network (inside your home)

### What's a domain name and a sub-domain ?

* a domaine sample it's like `bugsounet.fr`
* a sub-domain it's like `forum.bugsounet.fr` (`forum` is the sub-domain)

--> If you have a domaine name and an fixed WAN ip address:

create a sub-domaine and redirect it to your WAN ip

--> if you have a dyndns domain name, verify if really redirect to your WAN adress

### External connect port (from internet)

SmartHome need 2 ports:

* `80`: for create http server and initialize https protocol
* `443`: for using https protocol with SmartHome and Google SmartHome

**Enter inside your router setting and redirect this 2 ports to your raspberry pi LAN ip address**

### My Sample value used in this wiki

sub-domaine name: `demo.bugsounet.fr`

### When routing done, check if this is configured correctly

Open the webpage with your `sub-domaine` name (or dyn-dns)

sample: `http://demo.bugsounet.fr` (replace `demo.bugsounet.fr` by yours)

**If works: You must have the `nginx` default page**

![nginx](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/nginx.png)

## Create a new Google Home Project

Connect to [Google Home Console](https://console.home.google.com/)

![1_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/1_CreateProject.png)
![2_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/2_CreateProject.png)

### Name it `MMM-Bugsounet` (and make it in accord with your language and country)

![3_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/3_CreateProject.png)

### Add cloud-to-cloud integration

![4_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/4_CreateProject.png)

### skip Resources Documentation by clicking on `Next: Develop`

![5_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/5_CreateProject.png)

### Let's Setup now, click on `Next: Setup`

![6_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/6_CreateProject.png)

fill the required fields (like the screenshot):

* `Integration name`: `EXT-SmartHome`
* `Device type`: select `TV`
* `App Icon`: upload your own avatar (144x144px)

![7_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/7_CreateProject.png)

Account Linking:

* `Client ID`: Enter your prefered Client login (as you wish) and report it in `EXT-SmartHome` config into `CLIENT_ID` field.
* `Client secret`: enter the `password` used in the config of EXT-SmartHome (or report on it).

**Don't Forget to change `password` field of the `EXT-SmartHome` config and make it in accord !**
**For security: don't use `admin` as `password` and `CLIENT_ID`**

![8_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/8_CreateProject.png)

any URLs: Replace `demo.bugsounet.fr` by your sub-domain or your dyndns address

![9_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/9_CreateProject.png)

check this:

![10_CreateProject.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/10_CreateProject.png)

And Save it !

## Enable HomeGraph API

Enable HomeGraph API for your project in the [Cloud Platform Console](https://console.cloud.google.com/)

![1_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/1_Cloud.png)

**Select `mmm-bugsounet` project**

Let's configure `HomeGraph` for live update in Google Home App

### Follow this step

#### In the left menu select `APIs & Services` and `Library`

![2_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/2_Cloud.png)

#### HomeGraph API Library search

![3_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/3_Cloud.png)
![4_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/4_Cloud.png)

#### Enable HomeGraph API

![5_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/5_Cloud.png)

#### Wait for activation

![6_cloud](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/6_Cloud.png)

## Create credentials

Select `API & Services` -> `Credentials`

![1_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/1_Credentials.png)

`Create Credentials`

![2_Credentials](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/2_Credentials.png)

Select `Service Account`

![3_Credentials](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/3_Credentials.png)

### Step 1:

![4_Credentials](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/4_Credentials.png)

Service account name: `EXT-SmartHome`
Service account ID : it's auto complete... don't touch it !
Service account description: `EXT-SmartHome` 

And... `Create and continue`

### Step 2:

![5_Credentials](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/5_Credentials.png)

`Select a role` and search `token`

**Note: translate `token` into your language, for example `jeton` in french**

and select `Service Account Token Creator`

![6_Credentials](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/6_Credentials.png)

click on `Continue` and click `Done`

## DownLoad `credentials`

### Go back again to `Credentials`

![1_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/1_Credentials.png)

### Select `EXT-SmartHome` account in `Service Account` section

![7_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/7_Credentials.png)

### Select `KEYS`

![8_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/8_Credentials.png)

### Click on `ADD KEY` and select `Create new key`

![9_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/9_Credentials.png)

### `CREATE` the key in `JSON` format

![10_Credentials.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/10_Credentials.png)

**The file will be generated and the download will start automatically**

## Copy credentials to `EXT-SmartHome`

Rename the downloaded file to `smarthome.json` and past it to `~/MagicMirror/modules/MMM-Bugsounet/EXTs/EXT-SmartHome` folder

## Let's configure the webserver for https using

**Require Warning:**
* You have already configured and authorized your router in order to communicate from the internet on ports `80` and `443`
* MagicMirror² is **NOT** launched

For this sample I use `demo.bugsounet.fr` as sub-domaine name !

Try this prepared command:

```sh
cd ~/MagicMirror/modules/MMM-Bugsounet
npm run setup:EXT-Smarthome:Smarthome
```

### `What is your domain name?`

enter your domaine name

sample: `demo.bugsounet.fr` and Smarthome will do everything for you

```shell
What is your domain name?
domain:  demo.bugsounet.fr
OK
 
Writing your domain name: demo.bugsounet.fr
OK
 
Your nginx server configuration will be:
server {
  listen 80;

  server_name demo.bugsounet.fr;

  location / {
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header Host $http_host;
      proxy_set_header X-NginX-Proxy true;

      proxy_pass http://127.0.0.1:8081;
      proxy_redirect off;

      # Socket.IO Support
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
  }
}
 
Writing Bugsounet configuration file...
OK, writed in /etc/nginx/sites-available/Bugsounet
 
Delete default Symlink...
OK (Not found)
 
Create Bugsounet Symlink in /etc/nginx/sites-enabled/Bugsounet ...
OK (Already created) in /etc/nginx/sites-enabled/Bugsounet
 
Restart nginx with new configuration...
OK
 
Before you continue: Don't forget to forward ports 80 and 443 to your Pi's IP address!
```
### Router is ready ?

You have forward ports 80 and 443 to your Pi's IP address

Let's start https certificate

```
Router is ready ? [Y/n] 
Your choice: y
```
By respond `Y`: you have prepared your router and installation will continue and install `https` certificate

**Notes:**
* Maybe It can ask you for information to fill in (registration to cerbot)
* If failed prepared program will inform you, in RED with the reason above !

## `MMM-Bugsounet` and `EXT-Smarthome` website testing

# It's now time to define an `username` for `EXT-SmartHome`

This `username` will be used to associate username with google token.
You can set whatever you want as username.
BUT Once defined you can't change it (otherwise you can no longer identify yourself to the Google service).

Let's finish to configure `EXT-SmartHome` in config.js file of MagicMirror² configuration.

```js
{
  module: "MMM-Bugsounet/EXTs/EXT-SmartHome",
  config: {
    username: "myprefered_username_for_Google",
    password: "My Password defined in Google Action",
    CLIENT_ID: "My Client ID defined in Google Action"
  }
},
```

# It's time to Start `MagicMirror²`

So ... start MagicMirror and wait all is initialized !

At this moment, Don't worry about `MMM-Bugsounet Alert` ([RequestSync] Error: 404)

## Verify link of `EXT-Website` and `SmartHome`

For this sample, I have used `demo.bugsounet.fr` as sample domain name

> Naturally change `demo.bugsounet.fr` by your own !

### Try to open `MMM-Bugsounet` with your domain name

https://demo.bugsounet.fr

![login.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/login.png)

You must have `MMM-Bugsounet` login page

### Try to open `EXT-SmartHome` test page with your domain name

https://demo.bugsounet.fr/smarthome

![smarhomeTest.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/smarhomeTest.png)

You must discover `SmartHome` test page

**Yeah, You have now access to `MMM-Bugsounet` everywhere in the world !**

## Make a link with Google Home app

When your `Google Home Project` is created, Maybe you have to wait ~1 hour before app can works.

So, If Google display rehash error, don't panic and retry later !

Some screenshot are in `French` language (I can't change in other language sorry), so Refer to icons

### Open Google Home app from your Phone

![googlehome.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/googlehome.png)

### Open Devices

![devices.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/devices.png)

### Add Device

![add.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/add.png)

### This device `works with Google`

![workswithgoogle.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/workswithgoogle.png)

### Search `EXT-SmartHome` and click on `[test] EXT-Smarthome` (with your defined icon)

![EXT-SmartHome.jpg](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-SmartHome.jpg)

### Enter your `EXT-SmartHome` `username` and `password`

![smarthomelogin.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/SmartHomeLogin.png)

### Device is now added

![deviceAdded.jpg](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/deviceAdded.jpg)


### Discover your `Magic Mirror` remote App !

![mirror.png](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/MMM-BugsounetDevice.jpg)

## How use it

### From device page

#### Using EXT-Screen

A short press on `Magic Mirror` app: will force to turn on or off your screen

#### Using EXT-Volume

A slide left/right on `Magic Mirror` app: will control the volume of your speaker

### Long press on `MagicMirror` app

* That will open all functionalities.
* It's depend of used plugins and compatibilities.

Plugins compatibilities List:

* EXT-Screen
* EXT-Volume
* EXT-Spotify
* EXT-FreeboxTV
* EXT-Pages
* EXT-RadioPlayer

#### EXT-Volume

![EXT-Volume](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-Volume.png)

Control your volume and Mute/unMute speaker

#### EXT-Screen

![EXT-Screen](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-Screen.png)

Allows to Turn ON / OFF your screen

When you force turn OFF:

`EXT-Screen` is not able to wake up it with a pir sensor!

In reverse, when you turn ON your screen:

`EXT-Screen` will works

#### EXT-Spotify

![EXT-Spotify](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-Spotify.png)

You can control:
* Play
* Pause
* Previous
* Next

#### EXT-FreeboxTV
 
All TV Channels are available on `sources`.

The Channel name start with `TV`

![EXT-FreeboxTV](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-FreeboxTV.jpg)

#### EXT-RadioPlayer
 
All Radio are available on `sources`.

The Radio name start with `Radio`

![EXT-RadioPlayer](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-Radio.png)

#### EXT-Pages

You can control `EXT-Pages` with Channel `+` and Channel `-`

![EXT-Pages](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/EXT-Pages.png)
 
#### Other command on `Sources`

![stop](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/2_app.jpg)

* `Stop`: will stop all plugins

![other](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-SmartHome/otherCommands.png)

* `Restart MagicMirror²`
* `Close MagicMirror²`
* `Reboot System`
* `Shutdown System`
 
