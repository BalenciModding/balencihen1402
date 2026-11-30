# PS4HEN v2.2.0 BETA

## Features
- Current Supports 5.05 - 12.02
- Homebrew Enabler
- Plugins System
  - Plugins are bundled into HEN, the `hen.bin` in this repository has plugins as of [latest](https://github.com/Scene-Collective/ps4-hen-plugins/releases/latest) tag.
  - More info at [ps4-hen-plugins](https://github.com/Scene-Collective/ps4-hen-plugins) page.
- Jailbreak
- Sandbox Escape
- Debug Settings
- External HDD Support
- VR Support
- Remote Package Install
- Rest Mode Support
- External HDD Format Support
- Bypass Firmware Checks
- Debug Trophies Support
- sys_dynlib_dlsym Patch
- UART Enabler
- Never Disable Screenshot
- Remote Play Enabler
- Disable ASLR

## Building

Instructions provided are for Debian based systems. (Tested on Ubuntu)

Install [ps4-payload-sdk](https://github.com/Scene-Collective/ps4-payload-sdk):

```sh
git clone https://github.com/Scene-Collective/ps4-payload-sdk.git
sudo ./install.sh
```

Clone the repository:

```sh
git clone https://github.com/Scene-Collective/ps4-hen.git
```

Compile the payload:

```sh
./build.sh
```

## Contributors
Credits to BalenciMods


## Helped With Porting
Credits to BalenciMods
