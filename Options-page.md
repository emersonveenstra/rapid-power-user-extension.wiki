Below is an explanation of all the options listed in the options page

> Note: this is only for the 0.4 version of the extension, not the currently released one

## Rapid options

### Use canary version
Use the canary build of Rapid (auto-built from the `main` branch) instead of the normal Rapid editor

### Enable poweruser mode
Enable Rapid's Poweruser mode, which allows loading custom datasets and other advanced features

### Show AI buildings
Show the overlay for Microsoft's AI Buildings

### Show AI Roads
Show the overlay for Facebook's AI Roads

### Extra datasets to load
Comma separated list with the dataset hashes to load. To get the hash, first enable the dataset in Rapid, and then look for the hash in the URL query string in the `datasets=` list. 

Note that you don't need to add `fbRoads` or `msBuildings` to this list, they are controlled by the two options above.

Also, if you're adding experimental datasets, you may need to enable poweruser mode to see them

### Default background layer
Specify the default background layer. Usually Bing is the best, but if you're usually working in an area where there's a better option, you can override that here

### Disable features
Comma-separated list of feature IDs to disable on initial load. To find the list, go into the editor and disable the ones you want, then copy the values after `disable_features` in the URL query string and paste it into this box. 


## Strava heatmap options

### Enable Strava
Toggle to enable Strava. Disabling this will remove the Strava options from the overlay menus and won't warn you if you aren't logged in

### Heatmap color
Choose the heatmap color to display. 

> Note that the names of the heatmap colors are the names that Strava gives them, which for some reason don't always match reality.

### Heatmap opacity
Specify the opacity level of the heatmap. Lower percentages allow the background to show through the overlay

### Max zoom level
Specify the zoom level where the heatmap disappears. Strava only gives imagery up to z15, so anything above z20 gets blurry, but if you want to zoom in closer to trace paths, you can increase this as needed.

