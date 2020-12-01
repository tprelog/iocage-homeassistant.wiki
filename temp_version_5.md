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

With long term use, things in this plugin have changed several times. For examples, I recently dropped the old `hass` username and refactored the [installation based on the manual guide for FreeNAS](https://community.home-assistant.io/t/installation-of-home-assistant-on-your-freenas/195158). Previously this was based on the [guide for the Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/). Mostly, these changes were made around the release of TrueNAS Core BETA.

**Version 5** will no longer account for the past years of changes that occurred during the life of this plugin on **FreeNAS**. This is a fresh start. There will be focus on moving the configuration directories to an external dataset, safely separated from the jail. This will allow for the jail to be destroyed/recreated at any time. Configuration can be restored by simply adding the dataset to the new jail.

**Why now** -- The FreeBSD 11.3-RELEASE, used by plugins on **FreeNAS** reached EOL in October - With version 0.118, Home Assistant has depreciated support for Python 3.7 - There is now a requirement for openssl 1.1.1, which requires extra configuration on **FreeNAS** - With these changes, support for this plugin on **FreeNAS** has also been depreciated. Plus I'm excited the [Home Assistant Conference](https://www.home-assistant.io/conference/) is coming so I wanted to do some work on this plugin.

*If you are ready*, I suggest upgrading to TrueNAS Core, by switching your NAS to the TrueNAS-12.0-STABLE train. To continue running Home Assistant on **FreeNAS**, you will need to manually create an 11.4-RELEASE jail and work around the openssl issue. Rather than trying to account for various changes of the past, _I will strongly recommend a fresh install of this plugin for everyone who is upgrading from FreeNAS_. Behind the scenes, this and other changes will allow me to remove several hundred lines of code, [further simplifying][kiss] what this plugin trying to accomplish!

For users who initially installed this plugin on TrueNAS Core, running a plugin update will suffice. However, to further ensure a clean start for everyone, I might still _suggest_ a fresh install of the plugin.

## breaking changes and this to point out
from user point its most the same - but might be breaking changes (not to Home Assistant but the plugin itself)

- script to create zip backup is removed
- with dataset in place, use snapshots instead instead of zip
- don't make backups of backups (maybe add rclone)
- `install hacs` removed from rc.d/homeassistant (make a menu function)
- hass-cli is removed (who even knew it was there)


## wiki - points to do
examples of some additional setup for this plugin on TrueNAS.
 - external dataset
 - samba share
 - Edit config with VS-Code

plugins vs addons
- there no supervisor here
- docker does not work
- you don't need addons


## About installing this plugin
- https://github.com/tprelog/iocage-homeassistant/wiki/temp_about_install

## To do - add group and create user

- Two suggestions
  - configure `homeassistant` user to access share
  - add `homeassistant` group to an existing user
- remove existing entry from instruction to create dataset


## To do - samba share

- Add some basic detail and split to separate page
- update images
- remove existing entry from instruction to create dataset

## Create the SMB share

*SMB shares can be connected to any major operating systems including Windows, MacOS, and Linux.*

SMB (also known as CIFS) is the native file sharing system in Windows. SMB shares will appear by default in the Navigation Pane of Windows File Explorer.

Create the SMB with no preset purpose as shown below. You should select or deselect all the check boxes so they match what is shown in the screen shot.  By adding the user to the write list, you will override the read-only export setting. This will allow RW access, only for the user we have listed. The create mask and directory mask will ensure that new files and folder are created with the correct permissions for this setup.

**auxiliary parameters.**

The write list parameter overrides other Samba permissions to grant write access, but cannot grant write access if the user lacks write permissions for the file on the Unix system. Here, I am specifying a Unix group name by prefixing it with an at sign (@homeassistant).

create mask The default is 0744, which means that the Unix owner can at most read, write, and optionally execute her own files, while members of the user's group and others can only read or execute them. If you need to change 

They are used to help define the permissions that will be assigned to a file or directory at the time it is created. Samba's masks work differently in that the bits that can be set are set in the creation mask, while in Unix umasks, the bits cannot be set are set in the umask.

:information_source: You can set the `umask` used by the Home Assistant service using `sysrc` inside the jail! The value set by this plugin is `umask=002`. This means any files or folders created by Home Assistant, will have permission set to match the auxiliary parameters I have suggested.


```bash
# Users in this group will have write access
write list = @homeassistant

# New_Files are created with RW- RW- R--
create mask = 0664

# New_Folders are created with RWX RWX R-X
directory mask = 0775

# cifs mount in Linux
force user = homeassistant
```

After creating or editing the SMB share, you will be asked if you want to configure ACLs. _For this basic approach, we do need to configure ACL permissions._

[create_share_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_5-create_share.png
[[[img/v5_5-create_share.png]]][create_share_raw]


***Always press CANCEL when asked to configure ACLs for this share.***

[configure_acl_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_6a-cancel_acl.png
[[[img/v5_6a-cancel_acl.png]]][configure_acl_raw]

TrueNAS Docs: [Configuring a Windows SMB Share](https://www.truenas.com/docs/hub/sharing/smb/smb-share/)

#### About using ACLs

While easy to configure (and seems to work), *I do not know if setting ACLs will have any hidden side effects to the services inside the jail, which must also access these files.* Since _ACLs are not required_ for the basic approach suggested on this page, I will error on the side of caution and _suggest **not** using ACLs at this time_. I assume if you must have ACLs configured for this share, you already know how to proceed.

TrueNAS Docs: [Managing Access Control List](https://www.truenas.com/docs/hub/tasks/advanced/editingacls/)

---
