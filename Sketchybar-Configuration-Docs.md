[Sketchybar](https://github.com/FelixKratz/SketchyBar) is a highly customizable macOS status bar replacement which can be customized using shell scripts to display custom information on the status bar. There are custom events to which your scripts can bind to and function accordingly.

The core configuration file [sketchybarrc](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/sketchybarrc) is responsible to draw and initialize the status bar, and load all the scripts located within the `items` folder.

Items folder contains the following shell script:
- [battery.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/battery.sh)
- [brew.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/brew.sh)
- [calendar.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/calendar.sh)
- [cpu.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/cpu.sh)
- [front_app.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/front_app.sh)
- [github.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/github.sh)
- [media.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/media.sh)
- [spaces.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/spaces.sh)
- [spotify.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/spotify.sh)
- [volume.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/volume.sh)
- [wifi.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/wifi.sh)
- [yabai.sh](https://github.com/anil-dewani/dotfiles/blob/main/sketchybar/items/yabai.sh)

All the script are self-explanatory, they are aligned on the status bar to display various info-metrics.