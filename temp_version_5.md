:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

[kiss]: https://en.wikipedia.org/wiki/KISS_principle
[core_adr]: https://github.com/home-assistant/architecture/blob/master/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core
[goodbye_freenas]: https://github.com/tprelog/iocage-homeassistant/wiki/Attention-FreeNAS-Users

# VERSION 5

:warning: **WIP - Details on this page are incomplete!**

[**Support for this plugin on FreeNAS has been deprecated!**][goodbye_freenas]

_**Version 5 is a fresh start**_ and will no longer account for the past years of changes that occurred during the life of this plugin _on FreeNAS._ There will be focus on moving the configuration directories to an external dataset [link], safely separated from the jail. This will allow for the plugin to be destroyed and recreated at any time. If configured, you will retain access to the configuration using a SMB share [link], even when the jail is destroyed! Configuration can be restored by adding the dataset to a new jail [link].

## Focus, refactor and [KISS][kiss]

With long term use, things in this plugin have changed several times. For examples, I recently dropped the old `hass` username and refactored the installation, [based on the manual guide for FreeNAS](https://community.home-assistant.io/t/installation-of-home-assistant-on-your-freenas/195158). Previously, this was based on the [guide for the Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/).

Most of these changes were in place for the release of TrueNAS Core BETA.


**Why now** -- The FreeBSD 11.3-RELEASE, used by plugins on *FreeNAS* reached EOL in October - With version 0.118, Home Assistant has depreciated support for Python 3.7 and there is now a requirement for OpenSSL 1.1.1, which is not included in the FreeBSD 11.X-RELEASE used by jails *on FreeNAS* and requires extra work to provide for Home Assistant - With these changes, support for this plugin on *FreeNAS* has been depreciated. Plus, I'm excited the [Home Assistant Conference](https://www.home-assistant.io/conference/) is coming so I wanted to do some work on this plugin. I have a feeling there's some big news coming :wink:

*When you are ready*, I suggest upgrading to TrueNAS Core, by switching your NAS to the TrueNAS-12.0-STABLE train. To continue running Home Assistant on *FreeNAS*, you will need to manually create an 11.4-RELEASE jail and work around the openssl issue. Rather than trying to account for various changes of the past, _I will strongly recommend a fresh install of this plugin for everyone who is upgrading from FreeNAS_. Behind the scenes, this and other changes will allow me to remove several hundred lines of code, [further simplifying][kiss] what this plugin trying to accomplish!

For users who initially installed this plugin on TrueNAS Core, running a plugin update will suffice. However, to further ensure a clean start  I might still _suggest_ a fresh install of the plugin for everyone.

## Breaking changes and things to point out
On the surface, it's mostly the same - but there will some be breaking changes to watch out for

The biggest one, will the username switch from `hass` to `homeassistant` - This change actually happened [back in July](https://github.com/tprelog/iocage-homeassistant/commit/3f7538cc8bd1d0ef77080b089b15ccb5bb439c1a) and will effect any users who have initially installed this plugin _on FreeNAS before August 2020._

- `service homeassistant install hacs` is removed - (can still install from menu [link])
- `service homeassistant cli` is removed (who even knew it was there)
- with external dataset in place, we should use better methods for backup
- `service homeassistant config --copy` is removed - I suggest an external dataset and using snapshots instead
- `service homeassistant config --backup` is removed - I suggest an external dataset and using snapshots instead
- `service homeassistant config --restore` is removed - I suggest an external dataset and using snapshots instead
- don't make backups of backups.zip - just backup the configuration (should I add rclone to the plugin)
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
