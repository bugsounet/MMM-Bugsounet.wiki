This module show current playback of this magicmirror² device

This module is an Extented plugins for `MMM-Bugsounet` and need EXT-Librespot

# Screenshot

![screenshot](https://github.com/bugsounet/MMM-Bugsounet/blob/dev/.github/screenshot/EXT-Spotify.png)

# Installation

Execute `npm run setup:EXT-Spotify` in the MMM-Bugsounet's folder.

```sh
cd ~/MagicMirror/modules/MMM-Bugsounet
npm run setup:EXT-Spotify
```

# Configuration

To display the module insert it in the config.js file.

```js
{
  module: 'MMM-Bugsounet/EXTs/EXT-Spotify',
  position: 'top_left',
  animateIn: "flipInX",
  animateOut: "flipOutX",
  config: {
    mini: true
  }
},
```

|field  | description | type | default value
|---|---|---|---
|mini | Activate `mini` style instead of `big` style | BOOLEAN | true
