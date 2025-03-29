This plugin allows you to have animated pages in your magic mirror!<br>
Want to have more modules in your magic mirror, but want to keep the format?<br>
Or, want to have grouped modules that are themed together? Look no further!<br>
Note that this module does not provide any method of manually changing the page!<br>
You should ask other developers to add a notification to their modules, or add one yourself!

This module is an Extented plugins for `MMM-Bugsounet`

# ScreenShot
![Example](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/EXTs/EXT-Pages/example.webp)

# Installation

Execute `npm run setup:EXT-Pages` in the `MMM-Bugsounet`'s folder.

```sh
cd ~/MagicMirror/modules/MMM-Bugsounet
npm run setup:EXT-Pages
```

Configure the module in your config.js file.

# Using the module

To use this module, add it to the modules array in the `config/config.js` file.

Note: module names used in the following example are fictitious.

```js
{
  module: "MMM-Bugsounet/EXTs/EXT-Pages",
  position: "bottom_bar",
  config: {
    pages: {
      0: [ "newsfeed" ],
      1: [ "calendar", "compliments" ]
    },
    fixed: [ "clock", "weather" ],
    hiddenPages: {
      "screenSaver": [ "clock", "MMM-SomeBackgroundImageModule" ],
      "admin": [ "MMM-ShowMeSystemStatsModule", "MMM-AnOnScreenMenuModule" ],
    },
    rotationTimes: {
      0: 20000
    },
    homePage: 0,
    indicator: true,
    hideBeforeRotation: false,
    rotationTime: 15000,
    Gateway: {},
    loading: "loading.png"
  }
},

```

# Configuration options

| Option | Type | Default Value | Description |
| --- | --- | --- | --- |
| `pages`             | `{Number: [String...]...}` | `{}`                     | An Object String number of what each module should be on which page. Note that all entries must take their class name (e.g. this module's class name is `EXT-Pages`, while the default modules may just have `newsfeed`, without the `MMM-` or `EXT-` prefix. |
| `fixed`             | `[String...]`              | `[]`                     | Which modules should show up all the time. |
| `hiddenPages`       | `{String: [String...]...}` | `{}`                     | An Object defining special `hiddenPages` which are not available on the normal page rotation and only accassible via a notification. Modules defined in `fixed` are ignored and need to be also added if you wish to have them on any hidden page. |
| `animationTime`     | `int`                      | `1000`                   | Fading animation time. Set to `0` for instant change. Value is in milliseconds (1 second = 1000 milliseconds). |
| `rotationTime`      | `int`                      | `0`                      | Time, in milliseconds, between automatic page changes. |
| `rotationTimes`     | `{Number: String, ...}`    | `{}`                     | An Object with page number and associated delay times before changing page (will enforce `rotationTime` value) |
| `homePage`          | `int`                      | `0`                      | Which page index is the home page. If none is set, this returns to the leftmost page instead. |
| `indicator`         | `bool`                     | `true`                   | Activate page-indicator |
| `hideBeforeRotation` | `bool` | `false ` | Hide all modules before rotating except fixed. |
| `Gateway`           | `{String of plugins name: Number,... }` | `{}`        | Gateway rules for displaying plugins page automaticaly |
| `loading`  | `String` | `loading.png` | Loading picture file name|

## Gateway Rules sample:

```js
Gateway: {
  "EXT-Spotify": 1,
  "EXT-RadioPlayer": 5
}
```

`MMM-Bugsounet` will search in this config what page displayed if a plugin is used.<br>
Just inform the name of the plugin and associed page.

It's only needed if you use module position (not on fullscreen)<br>
So if you use Fullscreen mode, it's not necessary to inform this part and Gateway will just pause rotating inside of change page.

## loading

Now `EXT-Pages` is able to hide all module on start.<br>
To prevent a black screen during `MMM-Bugsounet` loading, i have set an animated picture.<br>
Naturally, you can change !

Just upload it in `loading` folder and set the name of your picture in `loading` field

### Sample:

```js
loading: "loading.png",
```

Note: Don't overwrite the default `loading.png` file, save it as your own filename !

## Hidden pages

The idea behind hidden pages is to be able to create special "modes" which are totally configurable by the user and are seperated from the "normal" MM² operation.<br>
Some examples would be a "guest", "admin" or "screensaver" mode, where only very specific modules are shown and you do not want to have them in your normal page roation.<br>
These hidden pages are only accessible via notifications, so you need to send them from other modules.<br>
Examples integrations could be with touch, bots or voice commands.

## animate modules

Animation feature allows to define an animation to a module<br>
Just use `animateIn` and `animateOut` feature in global modules configuration.<br>
See sample [there](https://docs.magicmirror.builders/modules/configuration.html#animated) with `newsfeed` default module in `MagicMirror²` documentation.

If you don't want to define an animation to a module(s) and use default MagicMirror animation (fade in and fade out)

## `pages` with module name or with `classes` module definition

### with module name

That all entries must take their class name (e.g. this module's class name is `EXT-Pages`, while the default modules may just have `compliments`, `calendar`, ... without the `MMM-` or `EXT-` prefix. 

sample:

```js
pages: {
 0: [ "calendar", "compliments", "EXT-Spotify" ]
```

### with `classes` module definition

You can also define a module `classes` and report it in `pages` feature<br>
This feature can be used in case of multi-instance of a module

sample of configuration with default `weather` module:

```js
    {
      module: 'weather', // current weather
      classes: "Weather1 Weather2",
      disabled: false,
      position: 'top_right',
      config: {
        weatherProvider: 'openweathermap',
        type: 'current',
        location: 'New York',
        locationID: '5128581',
        apiKey: 'xxxx'
      }
    },
    {
      module: 'weather', // forecast weather
      classes: "Weather1 Weather3",
      disabled: false,
      position: 'top_right',
      header: 'Weather Forecast',
      config: {
        weatherProvider: 'openweathermap',
        type: 'forecast',
        location: 'New York',
        locationID: '5128581',
        apiKey: 'xxxx'
      }
    },
```

You will see `classes`
* `Weather1`: will call current and forecast weather
* `Weather2`: will call current weather ONLY
* `Weather3`: will call forecast weather ONLY

Let's apply some rules in `pages:{}`

```js
pages: {
 0: [ "Weather1", "calendar", "compliments" ],
 1: [ "Weather2",  "compliments" ],
 2: [ "Weather3", "calendar" ]
},
```

# Notifications

The following is the list of notifications that `EXT-Pages` will handle:

| Notification | Payload type | Description |
| --- | --- | --- |
| `Bugsounet_PAGES-CHANGED`      | `int`           | `EXT-Pages` will switch to the provided page index. |
| `Bugsounet_PAGES-INCREMENT`    | `int`, Optional | `EXT-Pages` will increment the page, or by `n` times if a number is provided. Not providing a number is equivalent to sending a payload of `1`. If there are no more pages to increment by, this will loop around to the first page. |
| `Bugsounet_PAGES-DECREMENT`    | `int`, Optional | `EXT-Pages` will decrement the page, or by `n` times if a number is provided. Not providing a number is equivalent to sending a payload of `1`. If there are no more pages to decrement by, this will loop around to the last page. |
| `Bugsounet_PAGES-NUMBER`       | *None*          | `EXT-Pages` will respond with `EXT-PAGES_NUMBER_IS` with the current page index and total number pages. |
| `Bugsounet_PAGES-PAUSE`        | *None*          | If `EXT-Pages` is set to rotate, this will pause rotation until a `Bugsounet_PAGES-RESUME` notification is sent. This does nothing if rotation was already paused. |
| `Bugsounet_PAGES-RESUME`       | *None*          | If `EXT-Pages` was requested to pause rotation, this will resume automatic rotation. This does nothing `EXT-Pages` was not requested to pause. |
| `Bugsounet_PAGES-HOME`         | *None*          | Return to the home page. If no home page is provided, return to the first page instead. |
| `Bugsounet_PAGES-HIDDEN_SHOW`  | `String`        | `EXT-Pages` will switch to the provided hidden page name. |
| `Bugsounet_PAGES-HIDDEN_LEAVE` | *None*          | `EXT-Pages` will leave the currently showing hidden page and return to the previous showing page index. |

The following is the list of notifications that `EXT-Pages` sends out:

| Notification | Payload type | Description |
| ----- | ---- | ---- |
| `Bugsounet-PAGES_NUMBER_IS` | `int`        | This notification is sent out on every page change and contains the current page index and total number pages. Sent in response to a `EXT_PAGES-NUMBER` notification|

sample of `Bugsounet-PAGES_NUMBER_IS` response:
``` js
{
  Actual: <current page>,
  Total: <total number pages>
}
```

# Notes

This module keeps track of pages by their index rather than their page number,
so the leftmost page has an index of 0, the page to the right of that has an
index of 1, and the page to the right of that has an index of 2.<br>
Thus, to change to the third page, your module should send out:

```js
this.sendNotification("Bugsounet_PAGES-CHANGED", 2);
```

This module keeps internal track of how many pages you have, defined by your
config in the config file.<br>
There is no way to dynamically change the pages youhave.<br>
If there arises a need, please create an issue.

This module does not enforce how other modules represents or even responds to
`EXT-Pages` notifications.