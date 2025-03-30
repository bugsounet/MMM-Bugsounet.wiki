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

![MMM-Bugsounet]()

## On the App
![app1]()

![app2]()

![app3]()

![app4]()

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

<Under Writing>