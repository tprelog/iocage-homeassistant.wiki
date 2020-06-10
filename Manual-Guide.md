This guide is based on the [Manual Installation for a Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/), also referred to as the "Advanced Guide" for a virtual environment install. The installation will be installed in a with minimal overhead.

_(WIP) transfer to 11.3-RELEASE in progress_
A more complete guide from the 11.2-RELEASE is available in the Home Assistant Forums
- [My (outdated) Quick Start for Home Assistant Core on FreeNAS 11.2][ha_112qs]

[ha_112qs]: https://community.home-assistant.io/t/my-outdated-quick-start-for-home-assistant-core-on-freenas-11-2/71882?u=troy

### Creating a jail

Starting with FreeNAS 11.2 [new jails can be created](http://doc.freenas.org/11.2/jails.html#creating-jails) and [datasets mounted](http://doc.freenas.org/11.2/jails.html#additional-storage) using the GUI. This can be an advantage if you'd like to customize many options.

To quickly create a jail with default settings it is still much quicker to use the FreeNAS console.

I will `--name` name this jail `homeassistant` and since I manage ip-address from my router I set the jail to use dhcp.
```bash
iocage create -r 11.3-RELEASE dhcp=on bpf=yes vnet=on boot=on allow_raw_sockets=1 --name homeassistant
```

Access the jail console. Replace JAIL_NAME with the name you chose.
```bash
iocage console JAIL_NAME
```

Install the suggested dependencies.
```bash
pkg install -y autoconf bash ca_root_nss gcc gmake openssl pkgconf python37 py37-av py37-sqlite3
```

### Create a user account

> Typically, the username is similar to the name of the service running inside the jail. Also, the user_id usually matches the default port number used by the service. Here I'm using the username `homeassistant` with a UID of `8123`, matching the default port. Since this account is only used for running Home Assistant Core and the related services inside this jail, `-w no` is used to disable login. I also create home directory to use as a location for the configuration. The argument `-G dialout` adds the user to the `dialout` group as required for using for USB Z-Wave and Zigbee controllers.

Create home directory and add user
```bash
install -d -g 8123 -o 8123 -m 775 -- /home/homeassistant
pw adduser -u 8123 -n homeassistant -d /home/homeassistant -w no -s /usr/local/bin/bash -G dialer
```

Next we will create a directory for the installation of Home Assistant Core virtualenv, owned by the `homeassistant` user account.

```bash
install -d -g homeassistant -o homeassistant -m 775 -- /srv/homeassistant
```

### Installing Home Assistant Core
Next up, switch to the `homeassistant` user account then create and activate the virtual environment for Home Assistant Core.
```bash
su - homeassistant
python3.7 -m venv /srv/homeassistant
source /srv/homeassistant/bin/activate
```

Once you have activated the virtual environment, first upgrade `pip`, then you need to install some required Python packages.

```bash
pip install --upgrade pip
pip install wheel 
```

Once you have installed the required Python packages it's finally time to install Home Assistant Core!

```bash
pip install SQLAlchemy homeassistant
```

### Running Home Assistant Core
Starting Home Assistant for the first time will complete the installation for you, installing any basic dependencies and creating a default configuration. The default location for the configuration files will be `/home/homeassistant/.homeassistant` *Note:* The leading `.` in `.homeassistant` means this directory will be hidden.
```bash
hass
```

You can also use the `--config` option in order specify an alternate directory directory.
For example, this folder would not be hidden by default
```bash
hass --config /home/homeassistant/homeassistant
```


<div class='note'>

>When you run the `hass` command for the first time, it will download, install and cache the necessary libraries/dependencies. This procedure may take anywhere between 5 to 10 minutes. During that time, you may get "site cannot be reached" error when accessing the web interface. This will only happen for the first time, and subsequent restarts will be much faster.

</div>

When Home Assistant Core has started, you can reach your installation on `http://ipaddress:8123`.

### Running Home Assistant Core as a Daemon ( service )
If you want to setup the `hass` command (Home Assistant Core) as a daemon and auto-start it on boot, there is a [rc.d init script available here][ha-rc]... *to be continued*

> This file is setup with defaults used by the FreeNAS 11.3 Community plugin. At this time some configuration variables such as user and configuration directory do not match the values used in the manual guide and will likely need to be adjusted to match your setup

[ha-rc]:https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant

---

### Updating

To update to the latest version of Home Assistant follow these simple steps:

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install --upgrade homeassistant
```

Once the last command executes, restart the Home Assistant service to apply the latest updates. Please keep in mind that some updates may take longer to start up than others. If Home Assistant fails to start, make sure you check the **Breaking Changes** from the [Release Notes](https://github.com/home-assistant/home-assistant/releases).

#### Run a specific version

In the event that a Home Assistant version doesn't play well with your hardware setup, you can downgrade to a previous release.

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install homeassistant==0.XX.X
```

#### Run the beta version

If you would like to test next release before anyone else, you can install the beta version released every two weeks, for example:

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install --pre --upgrade homeassistant
```

#### Run the development version

If you want to stay on the bleeding-edge Home Assistant development branch, you can upgrade to `dev`.

<div class='note warning'>
  The "dev" branch is likely to be unstable. Potential consequences include loss of data and instance corruption.
</div>

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install --upgrade git+git://github.com/home-assistant/home-assistant.git@dev
```

### Activating the virtual environment

When instructions tell you to activate the virtual environment, the following commands will do this:

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
```

Notice the prompt change to `(homeassistant) [homeassistant@homeassistant ~]$` when the virtualenv is activated.

```
root@homeassistant:~ # su - homeassistant
[homeassistant@homeassistant ~]$ source /srv/homeassistant/bin/activate
(homeassistant) [homeassistant@homeassistant ~]$ 
```

---
### Upgrade FreeBSD packages
```
iocage console $_JAIL_NAME
pkg update && pkg upgrade
```

---
#### Backup Home-Assistant config directory using `zip`

`zip` may not installed by default. To use this command you will need to first install zip

    pkg update && pkg install -y zip

create backup as user `homeassistant`
```
iocage console $_JAIL_NAME

su - homeassistant
zip -9 -q -r homeassistant-backup /home/hass/homeassistant -x"components/*" -x"deps/*" -x"home-assistant.log"
```

- [Link to official docs][-]