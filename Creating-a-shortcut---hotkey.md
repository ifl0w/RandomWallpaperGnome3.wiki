# Creating a shortcut for requesting a new Wallpaper
Reference: https://github.com/ifl0w/RandomWallpaperGnome3/issues/166#issuecomment-1937915394

## Navigating the settings
Navigate in the settings to the **keyboard** group (1) and inside the keyboard pane click inside the shortcuts subgroup on **display and edit shortcuts** (2).
![Settings overview](https://github.com/user-attachments/assets/305b09a9-01bc-4ea7-ad69-b730fc9c7b29)

## Navigating the shortcuts list
Scroll all the way down to **own shortcuts**. In the opening list with all your current shortcuts, press the **+** to add a new shortcut.
![Shortcuts list](https://github.com/user-attachments/assets/7295c2bb-814f-4ad1-9e14-2490eb6ac87f)

## Creating the shortcut/hotkey
Give the new shortcut a **name** (1) and specify the **command** (2).
``` sh
dconf write /org/gnome/shell/extensions/space-iflow-randomwallpaper/backend-connection/request-new-wallpaper true
```
Finally, choose and **set a shortcut** (3).
![Creating a shortcut](https://github.com/user-attachments/assets/7cac3ad6-09fc-4a7f-ac1b-58fa5eee2288)