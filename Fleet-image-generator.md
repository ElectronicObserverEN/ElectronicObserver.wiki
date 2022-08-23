# Overview

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/FleetImageGenerator/Overview.png)

1. Copy image to clipboard
2. Load data from clipboard
   - When exporting the fleet image from this tool, the fleet data gets embedded into the image. If you have an image that you exported from this tool copied to your clipboard, the data will get loaded into the tool.
   - Note that if the image gets modified in any way, the data will get corrupted, so the tool won't be able to read it. Twitter modifies images, so uploads to Twitter will always corrupt the image data. Discord doesn't modify images, so uploads from there can be imported.
3. Save image to file
   - Saves the image into the folder specified in settings.
   - The file name will be the current date and time.
4. Image type
5. Visible fleets
6. Air base import
7. Configuration

## Example
Here is an example of an image that can be imported by the fleet image generator. Copy this image to your clipboard and press the load button.

Note: it looks like copying the image in Firefox doesn't work, it works normally in Edge though.

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/FleetImageGenerator/Example.png)

# Air base import

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/FleetImageGenerator/AirBase.png)

In this dialog, you can select which air base should be included in your fleet export. If you want to remove the air base from the image, you can select the first option.

# Configuration

## Basic

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/FleetImageGenerator/ConfigBasic.png)

1. Image title
2. Image comment
3. Album status name
   - This setting only affects the middle (cut-in) image option.
   - When enabled, it will use the image from ship library to display the name.
   - When disabled, it will use normal text for the ship name.
   - The library image is Japanese only, so if you want to use English names, you need to disable this option.
4. Maximum equipment name size
   - Equipment names can get very long, so this option can be used to specify the maximum size.
5. Automatically download missing images
   - When enabled, the missing images will get downloaded automatically and the export image will get updated when the download is complete.
   - The images get downloaded from our GitHub repository, not from the game servers.
6. Export folder
   - The folder where images will get saved when using the "Save image to file" button.
7. Open image after saving
   - When enabled, using the "Save image to file" button will automatically open the image after it was saved.

## Font size

![](https://github.com/ElectronicObserverEN/Wiki/blob/main/Tools/FleetImageGenerator/ConfigFont.png)

You can specify the various font sizes here. The image will be updated automatically when you change the size here.