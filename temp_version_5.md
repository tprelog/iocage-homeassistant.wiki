:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

:warning: **WIP - Details on this page are incomplete and subject to change!**

[kiss]: https://en.wikipedia.org/wiki/KISS_principle
[core_adr]: https://github.com/home-assistant/architecture/blob/master/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core

# VERSION 5

Breaking away from the past

## Focus, refactor and [KISS][kiss]

With long term use, things in this plugin have changed several times. For examples, I recently dropped the old `hass` username and refactored the installation, [based on the manual guide for FreeNAS](https://community.home-assistant.io/t/installation-of-home-assistant-on-your-freenas/195158). Previously this was based on the [guide for the Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/). Mostly, these changes were already made around the release of TrueNAS Core BETA.

_**Version 5** is a fresh start_ and will no longer account for the past years of changes that occurred during the life of this plugin on FreeNAS. There will be focus on moving the configuration directories to an external dataset, safely separated from the jail. This will allow for the jail to be destroyed and recreated at any time. Configuration can be restored by simply adding the dataset to a new jail.

**Why now** -- The FreeBSD 11.3-RELEASE, used by plugins on *FreeNAS* reached EOL in October - With version 0.118, Home Assistant has depreciated support for Python 3.7 - There is now a requirement for OpenSSL 1.1.1, which is not included in the FreeBSD 11.X-RELEASES that are used by jails on *FreeNAS*, and requires extra work to provide for Home Assistant - With these changes, support for this plugin on *FreeNAS* has been depreciated. Plus, I'm excited the [Home Assistant Conference](https://www.home-assistant.io/conference/) is coming so I wanted to do some work on this plugin.

*When you are ready*, I suggest upgrading to TrueNAS Core, by switching your NAS to the TrueNAS-12.0-STABLE train. To continue running Home Assistant on *FreeNAS*, you will need to manually create an 11.4-RELEASE jail and work around the openssl issue. Rather than trying to account for various changes of the past, _I will strongly recommend a fresh install of this plugin for everyone who is upgrading from FreeNAS_. Behind the scenes, this and other changes will allow me to remove several hundred lines of code, [further simplifying][kiss] what this plugin trying to accomplish!

For users who initially installed this plugin on TrueNAS Core, running a plugin update will suffice. However, to further ensure a clean start  I might still _suggest_ a fresh install of the plugin for everyone.

## Breaking changes and things to point out
On the surface, it's mostly the same - but there _might_ be breaking changes (not to Home Assistant, but the plugin itself)

- `service homeassistant install hacs` is removed - (can still install from menu [link])
- `service homeassistant cli` is removed (who even knew it was there)
- with external dataset in place, we should use better methods for backup
- `service homeassistant config --backup` is removed - I suggest an external dataset and using snapshots instead
- `service homeassistant config --restore` is removed - I suggest an external dataset and using snapshots instead
- don't make backups of backups.zip - just backup the configuration (maybe I'll add rclone to the plugin)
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
