EXT-Browser is an `EXT-Assistant` plugin for displaying any internet web page like a real browser in fullscreen

# Screenshot

![screenshot](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/EXTs/EXT-Browser/EXT-Browser.png)

# Installation

Execute `npm run setup:EXT-Browser` in the MMM-Bugsounet's folder.

```sh
cd ~/MagicMirror/modules/MMM-Bugsounet
npm run setup:EXT-Browser
```

# Configuration

Insert your configuration in the config.js file of MagicMirror.

```js
{
  module: "MMM-Bugsounet/EXTs/EXT-Browser",
  config: {
    debug: false,
    displayDelay: 60 * 1000,
    scrollActivate: false,
    scrollStep: 25,
    scrollInterval: 1000,
    scrollStart: 5000
  }
},
```

| Option  | Description | Type | Default |
| ------- | --- | --- | --- |
| debug | Enable or not debug mode | Boolean | false |
| displayDelay| Delay before closing the browser automaticaly in ms. If you want to disable this delay, set it to 0 (default is 60 secs) | Number | 60000 |
| scrollActivate | Activate or not auto-scrolling | Boolean | false |
| scrollStep | Scrolling step in px for scrolling down| Number | 25 |
| scrollInterval | Scrolling interval for next scrollStep | Number | 1000 |
| scrollStart | Delay before scrolling down in ms (after url loaded ) | Number | 5000 |

# MagicMirror  `electronOptions`

A new part of config is needed for displaying this module.

On the begining of MagicMirror config.js, modify with `electronOptions`

```js
var config = {
  address: "localhost",
  electronOptions: {
    webPreferences: {
      webviewTag: true
    }
  },
  port: 8080,
...
```
