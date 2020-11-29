<!-- markdownlint-disable MD001 -->

# Create an external dataset and SMB share

:warning: WIP - This page is incomplete :warning:

The goal of this page is to offer a basic and relatively easy approach for moving the Home Assistant configuration to an external dataset and accessing the files using an SMB network share for editing. SMB shares can be connected to any major operating systems including Windows, MacOS, and Linux. Once you have successfully completed (and tested with use) the entire setup outlined on this page, you will have successfully configured a SMB share using an external dataset to hold your Home Assistant (and other service) configuration directories. Your configuration files will be safely separated from the jail and you will retain access to the configuration using the SMB share, even if the jail is destroyed!

## Create group

To ensure the group is created using the desired GID, it must be created before adding the user.

Create the `homeassistant` group with a GID of `8123` as shown below. This should match the group inside the jail.

[add_group_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_1-add_group.png
[[[img/v5_1-add_group.png]]][add_group_raw]

TrueNAS Docs: [Managing Groups](https://www.truenas.com/docs/hub/tasks/administrative/groups/)

## Add user

Typically, the username is similar to the name of the primary service running inside the jail. Also, the UID usually matches the default port number used by the service.

Create the `homeassistant` user with a UID of `8123` as shown below. This name and UID should match the user inside the jail.

[add_user_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_2-add_user.png
[[[img/v5_2-add_user.png]]][add_user_raw]

TrueNAS Docs: [Managing Users](https://www.truenas.com/docs/hub/tasks/administrative/users/)

---

## Create dataset

Create a new dataset to store the jail's configuration directories. Most importantly, this dataset should be created using a generic share type as shown below. Other setting were left at the default values.

[create_dataset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_3-create_dataset.png
[[[img/v5_3-create_dataset.png]]][create_dataset_raw]

#### Set the dataset permissions

Under Owner, set the user and group to `homeassistant`. Under Access, set the user and group permissions to RWX as shown below.

[dataset_permissions_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_4-dataset_permissions.png
[[[img/v5_4-dataset_permissions.png]]][dataset_permissions_raw]

TrueNAS Docs: [ZFS Datasets](https://www.truenas.com/docs/hub/initial-setup/storage/datasets/)

## Copy existing configuration

From the TrueNAS console, copy the *contents* of the jail's existing `/home/homeassistant/` directory to the new dataset.

This is likely the most tricky part. The full path to the existing homeassistant directory will vary depending on your setup.

- Replace `$ZPOOL` with the name of the zpool where iocage has been activated
- Replace `$JAIL` with the name of your Home Assistant jail
- Note, this is the only time in this guide, paths *should include* a trailing forward slash (`/`) at the end

```bash
cp -a /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant/ /mnt/path/to/dataset/
```

---

## Create the SMB share

*SMB shares can be connected to any major operating systems including Windows, MacOS, and Linux.*

SMB (also known as CIFS) is the native file sharing system in Windows. SMB shares will appear by default in the Navigation Pane of Windows File Explorer.

Create the SMB with no preset purpose as shown below. You should select or deselect all the check boxes so they match what is shown in the screen shot. Note the auxiliary parameters. By adding the user to the write list, you will override the read-only export setting. This will allow RW access, only for the user we have listed. The create mask and directory mask will ensure that new files/folder are created with the correct permissions for this setup.

```text
write list = homeassistant
create mask = 0664
directory mask = 0775
```

[create_share_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_5-create_share.png
[[[img/v5_5-create_share.png]]][create_share_raw]

After creating or editing the SMB share, you will be asked if you want to configure ACLs. For this basic approach, we do need to configure ACL permissions.

*Always press cancel when asked to configure ACLs for this share.*

[configure_acl_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_6-configure_acl.png
[[[img/v5_6-configure_acl.png]]][configure_acl_raw]

TrueNAS Docs: [Configuring a Windows SMB Share](https://www.truenas.com/docs/hub/sharing/smb/smb-share/)

#### About using ACLs

While easy to configure (and seems to work), *I do not know if setting ACLs will have any hidden side effects to the services inside the jail, which must also access these files.* Since ACLs are not required for the basic approach suggested on this page, I will error on the side of caution and suggest *not* using them at this time. I assume if you must have ACLs configured for this share, you already know how to proceed.

TrueNAS Docs: [Managing Access Control List](https://www.truenas.com/docs/hub/tasks/advanced/editingacls/)

---

## Adding a mount point

We are finally ready to add the dataset's mount point to the jail!

I have intentionally left this for last. If there is a need to destroy/recreate the jail in the future, only these remaining steps will need repeated to add your configuration to the new jail.

We need an empty directory to mount the dataset. Stop the jail and move (or delete) the existing directory out of the way. Then use the `install` command to create an empty directory with the correct permissions.

The full path to the existing directory will vary depending on your setup.

- Replace `$ZPOOL` with the name of the zpool where iocage has been activated
- Replace `$JAIL` with the name of your Home Assistant jail

```text
iocage stop $JAIL
mv /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant_old
install -d -g homeassistant -m 775 -o homeassistant -- /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant
```

If you know the `/mnt/path/to/existing/dataset`, you can quickly finish from here, or you can [use the trueNAS UI instead.](https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset_and_samba#using-the-truenas-ui) To finish in the console, simply add the mount point to the jail. Finally, you can start the jail.

```text
iocage fstab -a $JAIL "/mnt/path/to/existing/dataset /home/homeassistant nullfs rw 0 0"
iocage start $JAIL
```

#### Using the TrueNAS UI

Mount the dataset with your configuration, to the empty `/home/homeassistant` directory you created inside the jail. Finally, you can start the jail.

[mount_point_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_7-mount_point.png
[[[img/v5_7-mount_point.png]]][mount_point_raw]

TrueNAS Docs: [Additional Storage](https://www.truenas.com/docs/hub/tasks/advanced/jails/#additional-storage)

---

## Reset permissions

If you do not know what these commands are for, you should skip this section unless otherwise told.

*For reference only.*

```bash
iocage console $JAIL_NAME
chown -R homeassistant:homeassistant /home/homeassistant
find /home/homeassistant -type d -exec chmod 775 {} \;
find /home/homeassistant -type f -exec chmod 664 {} \;
```
