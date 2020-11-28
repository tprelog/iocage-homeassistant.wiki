# Create an external dataset and SMB share

:warning: WIP - This page is incomplete :warning:

This should offer a relatively easy approach to store the configuration in an external dataset and access the files using a Windows SMB network share.

## Create group

To ensure the group is created using the correct GID, it must be created before adding the user.

Create the `homeassistant` group with a GID of `8123` as shown below

[add_group_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_1-add_group.png
[[[img/v5_1-add_group.png]]][add_group_raw]

TrueNAS Docs: [Managing Groups](https://www.truenas.com/docs/hub/tasks/administrative/groups/)

## Add user

Create the `homeassistant` user with a UID of `8123` as shown below

[add_user_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_2-add_user.png
[[[img/v5_2-add_user.png]]][add_user_raw]

TrueNAS Docs: [Managing User](https://www.truenas.com/docs/hub/tasks/administrative/users/)

## Create dataset

[create_dataset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_3-create_dataset.png
[[[img/v5_3-create_dataset.png]]][create_dataset_raw]

TrueNAS Docs: [ZFS Datasets](https://www.truenas.com/docs/hub/initial-setup/storage/datasets/)

### Set the dataset permissions

[dataset_permissions_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_4-dataset_permissions.png
[[[img/v5_4-dataset_permissions.png]]][dataset_permissions_raw]

TrueNAS Docs: [Managing Access Control List](https://www.truenas.com/docs/hub/tasks/advanced/editingacls/)

## Create Windows SMB share

Creating the share now (while the dataset is still empty), helps to avoid accidentally changing permissions or setting ACLs on the existing configuration files.

[samba_share_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_5-samba_share.png
[[[img/v5_5-samba_share.png]]][samba_share_raw]

After creating or editing the SMB share, you will be asked if you want to configure ACLs. For this basic approach, we are not using ACL permissions.

*Always press cancel when asked to configure ACLs for this dataset.*

[add_img_here]

TrueNAS Docs: [Configuring a Windows SMB Share](https://www.truenas.com/docs/hub/sharing/smb/smb-share/)

## Copy existing configuration

Using the TrueNAS console, copy the *contents* of the existing `/home/homeassistant` directory to the new dataset

This is likely the most tricky part. The full path to the existing directory will vary depending on your setup.

- Replace $ZPOOL with the name of the zpool where iocage has been activated
- Replace $JAIL with the name of your Home Assistant jail
- Note, the following command *should include* a trailing forward slash (`/`) after the source and destination as shown

```bash
cp -a /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant/ /path/to/dataset/
```

## Adding a mount point

We are finally ready to add the dataset to the jail!

First, stop the jail.
Next, we need an empty directory to mount the dataset, so we will move the existing configuration out of the way.

```text
iocage stop $JAIL
mv /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant.old
```

### Using the TrueNAS console

If you comfortable using the console, we can quickly finish from here. Continue by using the `install` command to create an empty directory with the correct permissions inside the jail  (you can only mount an external dataset to an empty directory), then add the mount point to the jail. Finally start the jail.

```text
install -d -g homeassistant -m 775 -o homeassistant -- /mnt/$ZPOOL/iocage/jails/$JAIL/root/home/homeassistant
iocage fstab -a $JAIL "/path/to/dataset /home/homeassistant nullfs rw 0 0"
iocage start $JAIL
```

### Using the TrueNAS UI

[add_img_here]

TrueNAS Docs: [Additional Storage](https://www.truenas.com/docs/hub/tasks/advanced/jails/#additional-storage)

---

### Resetting directory and file permissions

Unless told otherwise, this section should be optional.

```bash
iocage console $JAIL_NAME
chown -R homeassistant:homeassistant /home/homeassistant
find /home/homeassistant -type d -exec chmod 775 {} \;
find /home/homeassistant -type f -exec chmod 664 {} \;
```

#### About using ACLs

While easy to configure (and seems to work), *I do not know if setting ACLs will have any hidden side effects to the services running inside the jail.* Since ACLs are not required for the basic approach on this page, I am (at this time) erroring on the side of caution and not suggesting their use. I assume if you must have ACLs *for this share*, you will already know how to proceed.

TrueNAS Docs: [Managing Access Control List](https://www.truenas.com/docs/hub/tasks/advanced/editingacls/)
