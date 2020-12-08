<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->

:warning: **Version 5 - WIP - Details on this page are incomplete!**

This page is here so I can start making notes on things I usually don't mention.

- If you care, feel free to open an issue with any feed back, suggestions or questions.

---

[kiss]: https://en.wikipedia.org/wiki/KISS_principle

[goodbye_freenas]: https://github.com/tprelog/iocage-homeassistant/wiki/Attention-FreeNAS-Users
[no_more_hass]: https://github.com/tprelog/iocage-homeassistant/wiki//No-More-HASS

[core_adr]: https://github.com/home-assistant/architecture/blob/master/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core
[install_script]: https://github.com/tprelog/iocage-homeassistant/blob/master/post_install.sh
[overlay]: https://github.com/tprelog/iocage-homeassistant/tree/master/overlay

[external_dataset]: https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset
[add_mountpoint]: https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset#adding-a-mount-point
[smb_share]: https://github.com/tprelog/iocage-homeassistant/wiki/smb_share

# VERSION 5

[**Support for this plugin on FreeNAS has been deprecated!**][goodbye_freenas]

_**Version 5 is a fresh start**_ and will no longer account for the past years of changes that occurred during the life of this plugin _on FreeNAS._ There will be focus on [moving the configuration directories to an external dataset][external_dataset], safely separated from the jail. This will allow for the plugin to be destroyed and recreated at any time. If configured, you will retain [access to the configuration using a SMB share][smb_share], even when the jail is destroyed! Configuration can be restored by [adding a mountpoint for the dataset to a new jail][add_mountpoint].

## Focused, Refactored and [KISS][kiss]

**This plugin simply provides a scripted installation method for Home Assistant Core**

**Why this update** -- With long term use, things in this plugin have changed several times. For examples, I recently dropped the old `hass` username and refactored the installation, [based on the manual guide for FreeNAS](https://community.home-assistant.io/t/installation-of-home-assistant-on-your-freenas/195158). Previously, this was based on the [guide for the Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/). Most of these changes were in place for the release of TrueNAS Core BETA.

**Why now** -- The FreeBSD 11.3-RELEASE, used by plugins on *FreeNAS* reached EOL in October 2020. Home Assistant now requires OpenSSL 1.1.1, which is not included in any FreeBSD 11.X-RELEASE used by jails *on FreeNAS* and requires additional configuration to provide - With these changes, support for this plugin on *FreeNAS* has depreciated. Plus, I'm excited the [Home Assistant Conference](https://www.home-assistant.io/conference/) is coming so I wanted to do some work on the plugin scripts. I have a feeling there's some big news coming :wink:

Rather than continue to account for various changes that occurred on FreeNAS, _I will strongly recommend a fresh install of this plugin for everyone who is upgrading from FreeNAS_. Behind the scenes, I have removed several hundred lines of code, [further simplifying][kiss] what this plugin trying to accomplish!

## Possible Breaking Changes

#### First, let me briefly say what this plugin is and what a plugin update actually means

This plugin provides a [scripted installation method to install Home Assistant Core][core_adr]. _This is considered an advanced installation method and using this plugin is not an exception._ Home Assistant Core is Python application that runs inside the jail, using a Python Virtualenv created during the installation. **Updates for this plugin refer to the [installation script][install_script] and files provided in the [overlay][overlay]. _Updates to this plugin are not related to updates for Home Assistant Core._** Updates for Home Assistant are preformed using the jail's console. A simple console menu has been provided to help simplify this task. The console menu is provided in the [overlay][overlay] and is an example of something that could be updated in a plugin update.

#### Next briefly explain how there could be breaking changes

So we got Home Assistant installed, but how does it start automatically and run as daemon inside the jail? That the job of the `rc.d/homeassistant` [link]. Basically, this is the script responsible for running Home Assistant. I made the first version in 2017 and the actual command to run Home Assistant has never changed. What has changed, are the default values I used. Such as, the path to where Home Assistant is installed and what user name to run the daemon as. It's these default values that were [changed back in July.](https://github.com/tprelog/iocage-homeassistant/commit/3f7538cc8bd1d0ef77080b089b15ccb5bb439c1a) There was no way around it, the changes needed to made.

Really, this is not a big deal as the defaults can be overridden or explicitly set using `sysrc`, no editing of files required. The problem with versions 1-3 of this plugin, is that these values are read directly from the file, they are not explicitly set. This means since the defaults have changed, so did the settings used to run Home Assistant! In version 4, I began explicitly setting the new default values using `sysrc` to prevent this from happening again. I was also checking for the old `hass` username and applying the the old settings if the user was found. Version 5 will continue to explicitly set the new defaults, however I am no longer checking for any reference to the old `hass` setup. The `hass` user does not exist in plugin version 5

#### The bottom line here

- This will effect any users who have initially installed this plugin _on FreeNAS before August 2020._

- If you have updated the plugin since that time, you are likely running version 4 and the old `hass` setting have been explicitly set during the update. You can continue to update the plugin and remain on version 4 with no breaking changes.

- A clean install of this plugin will install version 5

- A clean install will no longer apply the old `hass` settings for you. If you are referencing the path  to `/home/hass` in any of your configuration files, it will need to be changed to `/home/homeassistant` before installing version 5.

- If you have the `/home/hass` directory please see the wiki page, [No More HASS][no_more_hass], before installing version 5

- Version 4 can still be installed from the TrueNAS console, however it is no longer being maintained, instruction for reinstalling this version will only be provided by request _and I'm still gonna try to talk you out it!_

Running a Plugin -> UPDATE will update all files found in the overlay, so _everyone who pushes the button is getting this update_. For users who initially installed this plugin on TrueNAS Core, the plugin update will suffice. However, the only way I can ensure a clean break is to require a fresh install in-order to officially upgrade. Basically, all this means is that I'm only setting the plugin to version 5 during the install. The version number will not be changed during an update if it's already set to a anything less.

## Other Things to Point Out

Other changes to watch out for will follow. These are changes to the plugin scripts and files found in the overlay. These changes should not effect the daily function of Home Assistant unless you have configured interaction with these files from with in Home Assistant, for example using a shell script or command line sensor.

- `service homeassistant install hacs` is removed - (can still install from menu [link])
- `service homeassistant cli` is removed (who even knew it was there)
- with external dataset in place, we should use better methods for backup
- `service homeassistant config --copy` is removed - I suggest an external dataset and using snapshots instead
- `service homeassistant config --backup` is removed - I suggest an external dataset and using snapshots instead
- `service homeassistant config --restore` is removed - I suggest an external dataset and using snapshots instead
- don't make backups of backups.zip - just backup the configuration
- more
- more
- more

## wiki - points to do

examples of additional setup for this plugin on TrueNAS.

- external dataset
- samba share
- edit config using VS-Code

plugins vs addons and all that :hankey:

- there is no supervisor here
- docker does not work
- you don't need addons

## About installing this plugin

- https://github.com/tprelog/iocage-homeassistant/wiki/temp_about_install
