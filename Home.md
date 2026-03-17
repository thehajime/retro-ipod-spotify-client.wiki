- Important docs (2026/3)
  - https://hackaday.io/project/177034-spot-spotify-in-a-4th-gen-ipod-2004
  - http://rsflightronics.com/spotifypod

- TODO
  - [ ] boot slow
  - [x] spotify data_refresh doesn't work
  - [x] bt audio
  - [ ] bt config via UI
  - [ ] click wheel
  - [ ] haptic feedback
  - [ ] battery
  - [ ] USB-C charge
  - [ ] cut display hole to move up the position
  - [ ] power switch

- Spotify API changed
  - newer commit

- Display
  - (ST7789V) doesn't work with the driver described
    - here is a newer version: https://qiita.com/tomofu74/items/204e2ec1ef8484ad1437
    - https://github.com/notro/panel-mipi-dbi/wiki/Displays#adafruit-st7789-minipitft-lcd-and-tft-bonnet
    - this looks this: https://forums.raspberrypi.com/viewtopic.php?t=337019

- bluetooth audio
  - pi-btaudio
  - pipewire + bluez should the answer in 2026
  - [x] sound underrun with go-librespot ? mpg123 works fine.
    - if I kill `pkill click` everything fine.
    - need to tune click code..
    - => this has to do with the CPU usage of whole processes: reducing busy loop in `spotifypod.py` and `click` helps a lot !

- vnc doesn't work
  - tightvncsever instead (for DISPLAY :1)
  - or `x11vnc -forever -shared -display :0 -auth guess -passwd $PASSWD` for DISPLAY :0

- Raspotify
  - armv6 doesn't work w/ the latest release (dropped)
  - found an alternative: https://github.com/devgianlu/go-librespot
  - rust sucks, kudo for cross-compile feature of golang

- slow boot
  - disable cloud-init (save 30 secs)
  - disable netplan generate (didn't improve any)
  - 