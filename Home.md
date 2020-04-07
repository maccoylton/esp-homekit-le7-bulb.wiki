Welcome to the esp-homekit-le7-bulb wiki!


# Getting ready to install 

These device come with a widely used firmware called tuya which is not compatible, with esp-homekit. We first need to convert the device. Conversion is a one time process. NOTE this conversion process is not easily reversible and will invalidate any warranty.

You need to download the bootloader.bin file from here :- https://github.com/maccoylton/esp-homekit-le7-bulb/releases and use the tuna-convert utility to load this onto the device by placing it in the tuya-convert/files/ directory and running tuna-convert. tuya-convert and it's instructions can be found here:- https://github.com/ct-Open-Source/tuya-convert


 
# OTA Instructions

This accessory firmware uses an over the air mechanism (OTA) to download and installs pre-compiled firmware directly to your device from GitHb

The OTA mechanism was created by @HomeACessoryKid, if you want to know how it works and see the source code it can be found here:- https://github.com/HomeACcessoryKid/life-cycle-manager

## Installing firmware - connecting the device to your WiFi and telling it to flash the accessory firmware from GitHub

Once you have converted your device using tuya-convert and your device restarts, it will be operating as a Wifi access point, connect to the device with your iOS device, by selecting it in settings->wifi. It will be named something list LCM-XXXXXX. You will then be promoted with a configuration web page:-

* select your WiFi by clicking on it
* enter your WiFi password
* enter the GitHub directory - maccoylton/esp-homekitle7-bulb
* enter filename - main.bin.
* click the join button

The device will now re-boot, connect to your Wifi network, download and flash the main.bin file from the latest release from the repository github.com/maccoylton/esp-homekit-sonoff-mini. Once this is completed the device will reboot again and be ready to be paired like any standard HomeKit Accessory.

# Updating pre-built firmware OTA

To update your accessory firmware to the latest release, in the accessory you will see a firmware update switch, set this to on and the latest version of the firmware will be automatically downloaded and flashed. The accessory will reboot once the flash has completed, if no updated flash is available, it will revert back to the current version already installed.