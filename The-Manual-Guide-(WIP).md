This guide is based on the [Manual Installation for a Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/), also referred to as the "Advanced Guide" for a virtual environment install. The installation will be installed in a with minimal overhead.

## Creating a jail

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
pkg install -y autoconf bash ca_root_nss gcc gmake pkgconf python37 py37-av py37-sqlite3
```

## Create a user account

Typically, the username is similar to the name of the service running inside the jail. Also, the user_id usually matches the default port number used by the service. I'm using the username `homeassistant` with a UID of `8123`, matching the default port. Since this account is only used for running Home Assistant Core and the related services inside this jail, `-w no` is used to disable login. A home directory is created as a location for the configuration. The argument `-G dialout` adds the user to the `dialout` group required for using for USB Z-Wave and Zigbee controllers.



The next commands, create a home directory if it does not already exist, as well as adding the group and user. I will add `homeassistant` to the `dialer` group as required for using USB Z-Wave and ZigBee radios.

```bash
install -d -g 8123 -o 8123 -m 775 -- /home/homeassistant
pw adduser -u 8123 -n homeassistant -d /home/homeassistant -w no -s /usr/local/bin/bash -G dialer
```

Next we will create a directory for the installation of Home Assistant and change the owner to the `homeassistant` account.

```bash
install -d -g homeassistant -o homeassistant -m 775 -- /srv/homeassistant
```

Next up is to create and change to a virtual environment for Home Assistant. This will be done as the `homeassistant` account.

```bash
su - homeassistant
python3.7 -m venv /srv/homeassistant
source /srv/homeassistant/bin/activate
```

Once you have activated the virtual environment, you need to install a required python package.

```bash
pip3 install --upgrade pip
pip3 install wheel
```

Once you have installed the required python package it is now time to install Home Assistant!

```bash
pip3 install homeassistant
```

Starting Home Assistant for the first time will complete the installation for you, installing any basic dependencies and creating a default configuration.
```bash
hass
```

The default location for the connfiguration files will be `/home/homeassistant/.homeassistant` *Note:* The leading `.` in `.homeassistant` means this directory will be hidden. You can use the `--config` option in order specify an alternate directory directory. *For example*
```bash
hass --config /home/homeassistant/config
```


<div class='note'>

>When you run the `hass` command for the first time, it will download, install and cache the necessary libraries/dependencies. This procedure may take anywhere between 5 to 10 minutes. During that time, you may get "site cannot be reached" error when accessing the web interface. This will only happen for the first time, and subsequent restarts will be much faster.

</div>

When Home Assistant has started, you can reach your installation on `http://ipaddress:8123`.

If you want to setup `hass` as a daemon and auto-start it on boot please refer... to be continued

### Updating

To update to the latest version of Home Assistant follow these simple steps:

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install --upgrade homeassistant
```

Once the last command executes, restart the Home Assistant service to apply the latest updates. Please keep in mind that some updates may take longer to start up than others. If Home Assistant fails to start, make sure you check the **Breaking Changes** from the [Release Notes](https://github.com/home-assistant/home-assistant/releases).

### Run a specific version

In the event that a Home Assistant version doesn't play well with your hardware setup, you can downgrade to a previous release.

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install homeassistant==0.XX.X
```

### Run the beta version

If you would like to test next release before anyone else, you can install the beta version released every two weeks, for example:

```bash
su - homeassistant
source /srv/homeassistant/bin/activate
pip3 install --pre --upgrade homeassistant
```

### Run the development version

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