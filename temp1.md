- copy from 11.2 quick start


## Connect to the Jails SHELL
``` 
iocage console homeassistant
```   

##### Control the installed service(s)

Home Assistant Core

    service homeassistant [check_config|start|stop|status|restart|upgrade]

AppDaemon\HA-Dashboard

    service appdaemon [start|stop|status|restart|upgrade]

Hass Configurator -- :wrench: **File Editor**

    service configurator [start|stop|status|restart|upgrade]


---
##### Upgrade FreeBSD packages
```
pkg update && pkg upgrade
```

---
#### Backup Home-Assistant config directory using `zip`

`zip` may not installed by default. To use this command you will need to first install zip

    pkg update && pkg install -y zip

create backup as user `homeassistant`
```
su - homeassistant
zip -9 -q -r homeassistant-backup /home/hass/homeassistant -x"components/*" -x"deps/*" -x"home-assistant.log"
```