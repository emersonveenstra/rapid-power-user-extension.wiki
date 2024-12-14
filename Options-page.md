Below is an explanation of all the options listed in the options page

## Rapid options
All these options will take effect the next time the editor is opened.

### Use canary version
Use the canary build of Rapid (auto-built from the `main` branch) instead of the normal Rapid editor

### Use WebGPU Renderer (canary only)
Use Pixi's WebGPU renderer instead of WebGL (only available in canary, and not all browsers support this, see https://caniuse.com/webgpu for browser support details)

### Update options dynamically
Set all Rapid options below this to update dynamically when changing the settings in Rapid, allowing Rapid to open with the same settings as the last time you used it.

> Note: Only the parameters that are available options, or are listed in the Other params option, will be updated.

> Caution: If you open Rapid directly (for example by clicking a direct link to rapideditor.org) when this option is enabled, it will update your options to any options set in that link. Also, if multiple Rapid tabs are open, options are not synced between them.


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

### Background layer
Specify the default background layer. Usually Bing is the best, but if you're usually working in an area where there's a better option, you can override that here

### Disable features
Comma-separated list of feature IDs to disable on initial load. To find the list, go into the editor and disable the ones you want, then copy the values after `disable_features` in the URL query string and paste it into this box. 

### Other params
Ampersand-separated list of other parameters to add to the initial load (for example: `validationDisable=crossing_ways/highway*,crossing_ways/tunnel*&locale=es_ES`)
If Update options dynamically is enabled, any parameters specified here will be dynamically updated as well.


## Strava heatmap options
All these options will take effect on editor reload

### Enable Strava
Toggle to enable Strava. Disabling this will remove the Strava options from the overlay menus and won't warn you if you aren't logged in

### Heatmap color
Choose the heatmap color to display. 

> Note that the names of the heatmap colors are the names that Strava gives them, which sometimes are not the actual colors of the overlay.

### Heatmap opacity
Specify the opacity level of the heatmap. Lower percentages allow the background to show through the overlay

### Max zoom level
Specify the zoom level where the heatmap disappears. Strava only gives imagery up to z15, so anything above z20 gets blurry, but if you want to zoom in closer to trace paths, you can increase this as needed.

