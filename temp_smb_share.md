:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---

:warning: **WIP** - _**Details on this page are incomplete and subject to change!**_


## TODO: smb_share

- Provide a basic setup to access HA configuration
- Two suggestions
  - configure `homeassistant` user to access share
  - add `homeassistant` group to an existing user
- add some basic explanation and links
- update images
- remove existing entry from instruction to create dataset

---

***SMB shares can be connected to any major operating systems including Windows, MacOS, and Linux.***

SMB (also known as CIFS) is the native file sharing system in Windows. SMB shares will appear by default in the Navigation Pane of Windows File Explorer.

You should have already added the `homeassistant` user/group and moved the plugin's configuration directories to a separate dataset [link]. _I strongly encourage the use of an external dataset._ If you have not done so already, please start there first [link_again]

## Setup user access

**option 1** 

Add the `homeassistant` group to your own existing user account, that is used to connect SMB shares


**option 2**

Enable password login and samba authentication for the `homeassistant` user. _Make sure to set a password after you enable login!_


## Create the SMB share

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

# For using a cifs mount in Linux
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
