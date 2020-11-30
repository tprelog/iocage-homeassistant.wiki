:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

## TODO: external_dataset
  - list some reasons
  - move creating smb share to a separate page
  - update this page to reword reference to smb share
  - stuff mentioned in issue #31
  - add more things to this list

# Create an external dataset for configuration

:warning: **WIP** - _**Details on this page are incomplete and subject to change!**_

The goal of this page is to offer a basic and relatively easy approach for moving the files to an external dataset. 

Once you have successfully completed the entire setup outlined on this page, you will have moved your configuration directories for the Home Assistant Core plugin, to an external dataset. Your configuration files will be safely separated from the jail. Most import, having a separate dataset allows for the plugin to be destroyed/recreated at any time. If configured, you will retain access to the configuration using the SMB share, even when the jail is destroyed! Configuration can be restored by simply adding the dataset to a new jail.

## Create the group

To ensure the group is created using the desired GID, it must be created before adding the user.

Create the `homeassistant` group with a GID of `8123` as shown below. This should match the group inside the jail.

[add_group_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_1-add_group.png
[[[img/v5_1-add_group.png]]][add_group_raw]

TrueNAS Docs: [Managing Groups](https://www.truenas.com/docs/hub/tasks/administrative/groups/)

## Add the user

The name and UID should match the user inside the jail. Typically, the username is similar to the name of the primary service and the UID usually matches the default port number used by the service. Create the `homeassistant` user with a UID of `8123` as shown below. Be sure to select or deselect all the check boxes so they match what is shown in the screen shot.

It is important the box to create a new primary group is *not checked*. To ensure the correct GID is also used, you must assign the primary group by selecting the existing `homeassistant` group created in the first step.

I'm going to recommend this `homeassistant` user should be created with a `/nonexistent` home directory.

**Image is not accurate** *Using this account for SMB authentication is optional. You should disable the password login and samba authentication.*

[add_user_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_2-add_user.png
[[[img/v5_2-add_user.png]]][add_user_raw]

TrueNAS Docs: [Managing Users](https://www.truenas.com/docs/hub/tasks/administrative/users/)

---

## Create the dataset

Create an new dataset to store the jail's configuration directories. 

_Most importantly_, this dataset should be _**created using a generic share type**_ as shown below. Other setting were left at the default values.

[create_dataset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_3-create_dataset.png
[[[img/v5_3-create_dataset.png]]][create_dataset_raw]

#### Edit the dataset permissions

Under Owner, set and check the boxes to apply the user and group to `homeassistant`. Under Access, set the permissions as shown below and press save. ***Do not use the ACL Manager*** unless you already know what your are doing.

[dataset_permissions_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_4-dataset_permissions.png
[[[img/v5_4-dataset_permissions.png]]][dataset_permissions_raw]

TrueNAS Docs: [ZFS Datasets](https://www.truenas.com/docs/hub/initial-setup/storage/datasets/)

## Copy existing configuration

From the TrueNAS console, copy the *contents* of the jail's existing `/home/homeassistant/` directory to the new dataset.

This is likely the most tricky part. The full path to the existing homeassistant directory will vary depending on your setup.

- Replace `$ZPOOL` with the name of the zpool where iocage has been activated
- Replace `$JAIL` with the name of your Home Assistant jail
- Note, this command is the only time in on this page, paths *should include* a trailing forward slash (`/`) at the end

```bash
cp -a /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant/ /mnt/path/to/dataset/
```

## Adding a mount point

We are finally ready to add the dataset to the jail! I have intentionally left this for last. If there is ever a need to destroy/recreate this jail in the future, only these remaining steps will need to be repeated in order to add your configuration to the new jail.

We will need an empty directory to mount the dataset. Stop the jail and move (or delete) the existing directory out of the way. Then use the `install` command to create an empty directory with the correct permissions.

The full path to the existing directory will vary depending on your setup.

- Replace `$ZPOOL` with the name of the zpool where iocage has been activated
- Replace `$JAIL` with the name of your Home Assistant jail

```text
iocage stop $JAIL
mv /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant_old
install -d -g homeassistant -m 775 -o homeassistant -- /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant
```

If you know the `/mnt/path/to/dataset`, you can quickly finish from here, or you can [use the TrueNAS UI instead.](https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset_and_samba#using-the-truenas-ui) To finish in the console, simply add the mount point to the jail. Finally, you can start the jail.

```text
iocage fstab -a $JAIL "/mnt/path/to/dataset /home/homeassistant nullfs rw 0 0"
iocage start $JAIL
```

#### Using the TrueNAS UI

Mount the dataset with your configuration, to the empty `/home/homeassistant` directory you created inside the jail. Finally, you can start the jail.

[mount_point_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_7-mount_point.png
[[[img/v5_7-mount_point.png]]][mount_point_raw]

TrueNAS Docs: [Additional Storage](https://www.truenas.com/docs/hub/tasks/advanced/jails/#additional-storage)

---

## Reset permissions

I have included these commands but still need brief explanation. As I understand, because we are copying the config while logged in as root, everything should get copied regardless permissions. IMO, it makes the most sense to fix permissions after the config have been moved. 

Generally speaking, resetting the permissions should be safe for everyone, however I will point out certain files for example, if you have any shell scripts, they will need to made executable again.

If you do not know what these commands are for, you should skip this section unless otherwise told.

*For reference only*

```bash
chown -R homeassistant:homeassistant /path/to/dataset
find /path/to/dataset -exec setfacl -b {} \;
find /path/to/dataset -type d -exec chmod 775 {} \;
find /path/to/dataset -type f -exec chmod 664 {} \;
```
