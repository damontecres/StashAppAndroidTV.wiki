## Overview

The app supports many devices running Android TV OS, such as the NVIDIA Shield, Amazon Fire TV devices (Fire OS 6 or greater), or Chromecast with Google TV. `v0.6.8` and newer have some support for touch devices such as phones and tablets.

The minimum supported Android TV version is Android TV 6.0 (Marshmallow, API level 23). This includes devices running Fire OS 6+.

### Tested devices

**Just because a device is not listed here does not mean it will not work!**

If you use a device not listed, please open an issue so it can be added!

The app version is the latest version of the app that was tested/reported.

#### Android TV devices

| Device                        | Model         | OS Version       | App version | Notes                                                                   |
| ----------------------------- | ------------- | ---------------- | ----------- | ----------------------------------------------------------------------- |
| Shield TV                     | P2897         | Shield Exp 9.1.1 | `v0.6.8`    | 2019 Pro                                                                |
| Shield TV                     | P3430         | Shield Exp 9.1.1 | `v0.6.8`    | 2019 Tube non-Pro                                                       |
| Shield TV                     | P2897         | Shield Exp 9.1.1 | `v0.6.8`    | 2017 non-Pro                                                            |
| Fire TV Stick 4K Max, 2nd Gen | AFTKRT        | Fire OS 8        | `v0.6.8`    | 2023, 2nd gen                                                           |
| Fire TV Stick Lite            | AFTSS         | Fire OS 7        | `v0.6.8`    | Pretty slow                                                             |
| Chromecast w/ Google TV       | Chromecast HD | Android TV 12    | `v0.5.4`    | HD/non-4K                                                               |
| Emulator                      | x86           | Android TV 6     | `v0.6.8`    | Minimal testing<br/>Some icons don't show                               |
| Emulator                      | arm64         | Android TV 14    | `v0.6.8`    |                                                                         |
| Fire TV Stick 4K, 1st Gen     |               | Fire OS 6        | `v0.5.9`    | See [#529](https://github.com/damontecres/StashAppAndroidTV/issues/529) |

#### Android phones & tablets

| Device                 | Model         | OS Version    | App version | Notes  |
| ---------------------- | ------------- | ------------- | ----------- | ------ |
| Fire Max 11 (13th Gen) | KFSNWI        | Fire OS 9     | `v0.6.8`    | Tablet |
| Samsung Galaxy A53 5G  | SM-S536DL     | Android 15    | `v0.6.8`    |        |
| Emulator               | Pixel 8 Pro   | Android 14    | `v0.6.8`    |        |
| Emulator               | Medium Tablet | Android 14    | `v0.6.8`    |        |

### References

- https://apilevels.com/
- https://developer.amazon.com/docs/fire-tv/identify-amazon-fire-tv-devices.html
- https://developer.amazon.com/docs/fire-tv/fire-os-overview.html