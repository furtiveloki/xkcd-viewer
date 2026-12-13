# v1.0.2 - Code quality fixes

A maintenance release. The comic viewer works exactly as in 1.0.1.

This is an unofficial fan project. It isn't made by or affiliated with xkcd or Randall Munroe.

## What's changed

- Fixes from GitHub code scanning: the plugin now checks more carefully for values that might not be known yet, such as the newest comic and when the New Comic key started flashing, and the title card word wrap is tidier. None of these changes what you see on your keys.

Nothing else changed: no new actions, and your placed buttons and settings carry over.

## Requirements

- Windows (macOS hasn't been tried yet)
- Logi Options+ or the Loupedeck software, with Logi Plugin Service
- An internet connection: comics come from xkcd.com

## Installing

Download `xkcdviewer_1_0_2.lplug4` below and open it. Logi Options+ (or the Loupedeck software) asks you to confirm the install, replacing any earlier version you have.

## Privacy

The plugin only talks to `xkcd.com` and `imgs.xkcd.com`. It stores three comic numbers in its local Logi settings (the last comic viewed, and the newest comic shown and known) and nothing else. See the [end user licence agreement](https://github.com/furtiveloki/xkcd-viewer/blob/main/EULA.md).

## Credits

Comics by Randall Munroe at [xkcd.com](https://xkcd.com/), licensed under [CC BY-NC 2.5](https://creativecommons.org/licenses/by-nc/2.5/).
