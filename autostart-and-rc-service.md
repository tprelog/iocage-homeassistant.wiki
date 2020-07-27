[ha_init]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant
[init_L24]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant#L20
[ha_profile]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/root/.ha_profile

# Home Assistant Core - RC Service Quick Start

### Create a new jail
These examples use standard settings with DHCP. Replace `--name $jail` with the `--name NAME_OF_YOUR_JAIL`

- **TrueNAS Core 12.x**
```
iocage create -r 12.1-RELEASE dhcp=on bpf=yes vnet=on boot=on allow_raw_sockets=1 --name $jail
```

- **FreeNAS 11.3**
```
iocage create -r 11.3-RELEASE dhcp=on bpf=yes vnet=on boot=on allow_raw_sockets=1 --name $jail
```

### Connect to the jail's console and install the suggested requirements
- **Using Python 3.8** ( Default in TrueNAS Core 12.x Community Plugin )
- You can use Python 3.8 on FreeNAS 11.3
```
iocage console $jail
pkg install -y autoconf bash ca_root_nss ffmpeg gcc gmake pkgconf python38 py38-sqlite3 wget zip
```
- **Using Python 3.7** ( Default in FreeNAS 11.3 Community Plugin )
- You can still use Python 3.7 on TrueNAS Core 12.x
```
iocage console $jail
pkg install -y autoconf bash ca_root_nss ffmpeg gcc gmake pkgconf python37 py37-sqlite3 wget zip
```

### Create a non-root user to run the Home Assistant Core service
>Typically, the username is similar to the name of the service running inside the jail. Also, the user_uid usually matches the default port number used by the service. Here I'm using the username `homeassistant` with a UUID of `8123`, matching the default port. Since this account is only used for running a service inside this jail, `-w no` is used to disable password login. The argument `-G dialout` adds the user to the `dialout` group as required for using for Z-Wave and Zigbee USB sticks. I also assign a `-d /home/directory` to use as a location for the configuration.
- This is the default user for the FreeNAS / TrueNAS Core 12 Community Plugin
  - SHELL = `/usr/local/bin/bash` _This service requires the user's shell to be bash or zsh_
  - UUID = `8123` _This matches the default port used by the Home Assistant_
  - USER = `homeassistant`
  - HOME = `/home/homeassistant`
```
install -d -g 8123 -o 8123 -m 775 -- /home/homeassistant
pw adduser -u 8123 -n homeassistant -d /home/homeassistant -w no -s /usr/local/bin/bash -G dialer
```


---
## Home Assistant Core - RC Service Script

**Download the latest rc service script**
- [`/usr/local/etc/rc.d/homeassistant`](https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant)
- Make it executable
```
wget -O /usr/local/etc/rc.d/homeassistant https://raw.githubusercontent.com/tprelog/iocage-homeassistant/master/overlay/usr/local/etc/rc.d/homeassistant
chmod +x /usr/local/etc/rc.d/homeassistant
```

---
## Configure the Home Assistant Core service using `sysrc`

**Change the Python version used in the virtualenv**
- default : `/usr/local/bin/python3.8`
```
sysrc homeassistant_python=/usr/local/bin/python3.7
```

**Change the directory used for the virtualenv**
- default: `/usr/local/share/homeassistant`
```
sysrc homeassistant_venv=/srv/homeassistant
```

**Change the user this service will runs as**
- This should match the [previously created user](#create-a-non-root-user-to-run-the-service)
- default: `homeassistant`
```
sysrc homeassistant_user=hass
```

**Change the configuration directory**
- default: `~/.homeassistant`
```
sysrc homeassistant_config_dir=/home/hass/homeassistant
```

**Change the configuration backup directory**
- default: `~/.homeassistant_zip.d`
```
sysrc homeassistant_backup_dir=/path/to/directory
```



---
## Enable the service
```
sysrc -f /etc/rc.conf homeassistant_enable=yes
```



---
## Install Home Assistant Core
- Install the latest version
```
service homeassistant install homeassistant
```
- Install a different version
```
service homeassistant install homeassistant==0.109.3
```
- You can include any additional packages as well
```
service homeassistant install homeassistant colorlog
```

## Starting the service
- Initial startup may take an additional 5-10 minutes before the Home Assistant UI reachable
- Please allow additional time after updates as packages maybe updated during this time as well
```
service homeassistant start
```

- If you have enabled logging in `homeassistant/configuration.yaml`, you can can watch what's happening
- The TrueNAS Core community plugin has [enabled logging in the example configuration](https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/examples/homeassistant/configuration.yaml#L15) it provides
```
service homeassistant logs -f
```

## Check if the service is running
```
service homeassistant status

homeassistant is running as pid 19589.
http://10.10.1.223:8123
```

## Restart the service
- The service will run config check before restarting
- A failed config check does _not_ prevent a restart
```
service homeassistant restart

Testing configuration at /home/homeassistant/homeassistant
Stopping homeassistant.
Starting homeassistant.
homeassistant is running as pid 22512.
http://10.10.1.223:8123
```


---
## Upgrading Home Assistant Core
- This will stop the service ( if its running )
- Upgrade Home Assistant Core to the latest version
- Run a config check - A failed config check does _not_ prevent an attempt to restart
- Attempt to start Home Assistant ( only if it was running before the update )
```
service homeassistant upgrade
```
- You can also preform these steps separately 
```
service homeassistant stop
service homeassistant install --upgrade homeassistant
service homeassistant config --check
service homeassistant start
```


---
## Some basic functions to view the log file
- default: Show full log
  - `logs -f` Update view as new lines are added
  - `logs -h NUM` Show first NUM of lines
  - `logs -l` Show with `less` 
  - `logs -n NUM` Display the last NUM of lines
  - `logs -t NUM` Same as `-n NUM`
```
service homeassistant logs -f
```

## Do some stuff with the configuration
- The backup / restore functions require that `zip` has been installed
- default: Show help
  - `config [ -b | --backup ]` Create zip backup of the current configuration directory
  - `config -b /path/to/config` Create zip backup of a different configuration directory
  - `config [ -c | --check ]` Check the current configuration
  - `config -c /path/to/config` Check a different configuration
  - `config [ -e | --ensure ]` Create a default configuration if one does not already exist
  - `config -e /path/to/config` Create a default configuration in a different configuration
  - `config [ -cp | --copy ] /path/to/directory` Make a copy of the configuration
  - `config [ -h | --help ]` Show help
  - `config --restore` Restore zip backup to the current configuration directory
  - `config -r path/to/restore` Restore zip backup to a different directory
```
service homeassistant config --check
```


## Install HACS
 - Simple shortcut to download / install the latest [HACS](https://hacs.xyz/)
 - This function _must be used separately_ and requires both `wget` and `zip` have been installed
```
service homeassistant install hacs
```



---
## Reinstall Home Assistant Core
- This will recreate ( delete then clean install ) the virtualenv

**Reinstall the same version your are currently using**
 - This will first try to get the version from `$homeassistant_config_dir/.HA_VERSION`
 - This will second try to get the version from `$homeassistant_venv/bin/hass --version`
 - If no version can be determined, this will reinstall the latest version
```
service homeassistant reinstall

You are about to recreate the virtualenv: /usr/local/share/homeassistant
The following packages will be reinstalled: homeassistant==0.112.5
 Type 'YES' to continue:
```

**Reinstall using the latest version**
```
service homeassistant reinstall homeassistant

You are about to recreate the virtualenv: /usr/local/share/homeassistant
The following packages will be reinstalled: homeassistant
 Type 'YES' to continue:
```

**Reinstall a specific version**
```
service homeassistant reinstall homeassistant==0.109.3

You are about to recreate the virtualenv: /usr/local/share/homeassistant
The following packages will be reinstalled: homeassistant==0.109.3
 Type 'YES' to continue:
```

**Include other packages here as well**
 - You can include any additional packages as well
```
service homeassistant reinstall homeassistant colorlog

You are about to recreate the virtualenv: /usr/local/share/homeassistant
The following packages will be reinstalled: homeassistant colorlog
 Type 'YES' to continue: yes
```

**There's an option to clear the pip cache**
 - This is optional but should typically be safe in most cases
 - This is recommended if your using this service in a jail
 - This is required if you are reinstalling to use a different version of openssl 

```
Do you want to clear the pip cache?
 Type 'YES' to clear cache:
```
