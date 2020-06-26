[ha_init]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant
[init_L24]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant#L20
[ha_profile]: https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/root/.ha_profile

# Home Assistant Core RC Service Guide

_**[now testing](https://github.com/tprelog/iocage-homeassistant/tree/temp3)**_

### Create a new jail
- Replace `$_JAIL_NAME` with a `--name` of your own
```
iocage create -r 11.3-RELEASE dhcp=on bpf=yes vnet=on boot=on allow_raw_sockets=1 --name $_JAIL_NAME
```

### Using the jails console, install some requirements
- Using Python 3.7 ( Default in FreeNAS 11.3 Community Plugin )
```
iocage console $_JAIL_NAME
pkg install -y autoconf bash ca_root_nss ffmpeg gcc gmake pkgconf python37 py37-sqlite3 wget zip
```
- Using Python 3.8 ( Default in TrueNAS Core 12.x Community Plugin )
```
iocage console $_JAIL_NAME
pkg install -y autoconf bash ca_root_nss ffmpeg gcc gmake pkgconf python38 py38-sqlite3 wget zip
```

### Create a non-root user to run the service
- This is the default user for the TrueNAS Core 12 Community Plugin
  - UUID = `8123`
  - USER = `homeassistant`
  - HOME = `/home/homeassistant`
  - SHELL = `/usr/local/bin/bash`
```
install -d -g 8123 -o 8123 -m 775 -- /home/homeassistant
pw adduser -u 8123 -n homeassistant -d /home/homeassistant -w no -s /usr/local/bin/bash -G dialer
```


---
## Home Assistant Core - RC Service Script
- version 3.0

**Download the latest rc service script**
- [`/usr/local/etc/rc.d/homeassistant`](https://github.com/tprelog/iocage-homeassistant/blob/master/overlay/usr/local/etc/rc.d/homeassistant)
- Make it executable
```
curl -o /usr/local/etc/rc.d/homeassistant https://raw.githubusercontent.com/tprelog/iocage-homeassistant/master/overlay/usr/local/etc/rc.d/homeassistant
chmod +x /usr/local/etc/rc.d/homeassistant
```


---
<details><summary>question for future possibility -- click here</summary>
<p>

####  Config using ha_profile
- Do we want to offer a profile to configure this from a file ?
- Variables set using `ha_profile` would override `sysrc` settings

**Change the path to ha_profile**
```
sysrc homeassistant_profile=/path/to/profile
```

**Download the latest homeassistant_profile**
```
wget -O /path/to/profile http://just_an_idea.com
```

**Configure the Home Assistant Core Service**
- Lines beginning with a `#` will be ignored
```
ee /path/to/profile
```
To save and exit, press <kbd>ESC</kbd> then press <kbd>ENTER</kbd> twice

</p>
</details>



---
## Configure Home Assistant Core using sysrc

**Change the Python version used in the virtualenv**
- default : `/usr/local/bin/python3.7`
```
sysrc homeassistant_python=/usr/local/bin/python3.8
```

**Change the Python Virtualenv directory**
- default: `/usr/local/srv/homeassistant`
```
sysrc homeassistant_venv=/srv/homeassistant
```

**Change the user this service will runs as**
- default: `homeassistant`
```
sysrc homeassistant_user=hass
```

**Change the configuration directory**
- default: `~/.homeassistant`
```
sysrc ha_config_dir=/home/hass/homeassistant
```

**Change the configuration backup directory**
- default: `~/.homeassistant_backups`
```
sysrc ha_backup_dir=/path/to/directory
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
service homeassistant install
```
- Install a different version
```
service homeassistant install 0.109.3
```


---
## Updating Home Assistant Core
```
service homeassistant upgrade
```


---
## View the log file
- default: Show full log
  - `logs -f` Update view as new lines are added
  - `logs -h NUM` Show first NUM of lines
  - `logs -l` Show with `less` 
  - `logs -n NUM` Display the last NUM of lines
  - `logs -t NUM` Same as `-n NUM`
```
service homeassistant logs
```

## Do some stuff with the configuration
- default: Show help
  - `config -b` Create zip backup of the current configuration directory
  - `config -b /path/to/config` Create zip backup of a different configuration directory
  - `config -c` Check the current configuration
  - `config -c /path/to/config` Check a different configuration
  - `config -cp /path/to/directory` Make a copy of the configuration
  - `config -h` Show help
  - `config -r` Restore zip backup to the current configuration directory
  - `config -r path/to/restore` Restore zip backup to a different directory
```
service homeassistant config
```


## Install HACS
```
service homeassistant install hacs
```

## Check if the service is running
```
service homeassistant status
```

## Restart the service
```
service homeassistant restart
```


---
## Reinstall Home Assistant Core
- This _will delete_ an existing `/path/to/venv` and `~/.cache`

**Reinstall the same version**
```
service homeassistant reinstall
```

**Reinstall a different version**
```
service homeassistant reinstall 0.109.3
```

