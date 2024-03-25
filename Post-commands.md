# Post commands
## Available variables for scripts
* `%wallpaper_path%`
  
  The path to the wallpaper which was just applied.

## Collection of example post scripts
### Gradience
https://github.com/GradienceTeam/Gradience#readme

1. Create a little script. This example only sets GTK4. See the Gradience documentation for all available options.
   ~~~ sh
   #! /usr/bin/env bash
   
   gradience-cli monet --preset-name "current_wallpaper" --image-path "$1" --tone 20 --theme light
   gradience-cli apply --preset-name "current_wallpaper" --gtk gtk4
   ~~~
1. Make the script executable
   ~~~ sh
   chmod +x "/path/to/script.sh"
   ~~~
1. Call that script from the extension settings as a post command
   ~~~ sh
   "/path/to/script.sh" "%wallpaper_path%"
   ~~~
1. After changing the wallpaper, the new theme colors apply to **newly** opened GTK4 applications. GTK3 applications need a re-login.

### Pywal
https://github.com/dylanaraps/pywal#readme

1. Call the program from the extension settings as a post command
   ~~~ sh
   "/usr/bin/wal" -i "%wallpaper_path%"
   ~~~