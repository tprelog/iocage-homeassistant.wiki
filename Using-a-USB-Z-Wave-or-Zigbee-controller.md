# USB Z-Wave and Zigbee Controllers

**:information_source: The TrueNAS CORE Community Plugin includes the [`devfs_ruleset`](https://github.com/ix-plugin-hub/iocage-plugin-index/pull/87/commits/49cad60126a457e1509979b93c12c9a3c85e89be) in plugin manifest.**

- USB device are passed through automagically, when using the TrueNAS CORE Community Plugin :mage:

## Z-Wave JS integration

**At this time, [Z-Wave JS][zwjs] is the integration recommended Z-Wave integration for Home Assistant.**

> [Z-Wave JS Server][zjs] provides the connection between your Z-Wave USB stick and Home Assistant. This server runs separately from Home Assistant so your Z-Wave mesh will keep running if you restart or stop Home Assistant. The Home Assistant Z-Wave JS integration connects to this server via a web-socket connection. You need to run this Z-Wave server before you can use the integration.


### There is a new [Z-Wave JS to MQTT][zj2m] - TrueNAS CORE Community Plugin

- **Z-Wave JS to MQTT includes [Z-Wave JS Server][zjs]**
- USB Z-Wave Device are passed through automagically
- Includes a simple [console menu][console] to help with basic tasks

### App Directory

`zwavejs2mqtt_app_dir`  - Where zwavejs2mqtt is installed. The default for this plugin is  `/usr/local/share/zwavejs2mqtt`  - This directory is completely removed during an upgrade.  *Do not put  `zwavejs2mqtt_store_dir`  inside of  `zwavejs2mqtt_app_dir`  or it will be deleted.*

### Config Directory

`zwavejs2mqtt_store_dir`  - The directory where all files will be stored. The default for this plugin is `/usr/local/etc/zwavejs2mqtt`  - After installing the plugin, this directory will be empty! If you plan to use an external dataset (strongly encouraged) **I suggest you add your mount point *before* configuring your Z-Wave device for the first time.** By *adding your mount point first*, files will be stored externally from the start, avoiding the need to copy any pre-existing configuration from inside the jail!

### Related guides by @petro
Be sure to give these posts a like, if you find them helpful
- [Zwave & Home Assistant Overview](https://community.home-assistant.io/t/zwave-home-assistant-overview/277253?u=troy)
- [Switching from OpenZwave (Beta) to Zwave JS](https://community.home-assistant.io/t/switching-from-openzwave-beta-to-zwave-js/276723?u=troy)
- [Switching from OpenZwave (Beta) to ZwaveJS2MQTT](https://community.home-assistant.io/t/switching-from-openzwave-beta-to-zwavejs2mqtt/276724?u=troy)
- [Switching from Zwave 1.4 (Deprecated) to Zwave JS](https://community.home-assistant.io/t/switching-from-zwave-1-4-deprecated-to-zwave-js/276718?u=troy)
- [Switching from Zwave 1.4 (Deprecated) to ZwaveJS2MQTT](https://community.home-assistant.io/t/switching-from-zwave-1-4-deprecated-to-zwavejs2mqtt/276721?u=troy)

[console]: https://raw.githubusercontent.com/wiki/tprelog/iocage-zwavejs2mqtt/img/v1_zj2m_console_menu.png
[zjs]: https://github.com/zwave-js/zwave-js-server
[zwjs]: https://www.home-assistant.io/integrations/zwave_js
[zj2m]: https://zwave-js.github.io/zwavejs2mqtt/#/


---

## USB pass-through using a custom devfs_ruleset

:warning: To directly access devices like the Aeotec Gen-5 USB Stick, Nortek HUSZB-1 or similar USB controllers inside an iocage-jail, you will need to use a custom devfs_ruleset. Before a jail can use the custom ruleset, it must first be created on the FreeNAS host.

- This will use a script to create the custom devfs_ruleset on your FreeNAS
- The name of this script is trivial. In this example I use `zwave-ruleset.sh`

:radioactive: There is a [know issue][del_ruleset] that iocage deletes the `devfs_ruleset` when the jail is stopped ( and restarted ) - Typically, there is no need for frequently stopping or restarting the jail so this is usually not an issue, however, if your Z-Wave or Zigbee devices have suddenly stopped working after a plugin update or jail restart, this is the most likely cause. You'll need to stop the jail, re-run the `zwave-ruleset.sh` script on your FreeNAS to re-create this `devfs_ruleset`, and finally start jail. 

---

## Create a script `zwave-ruleset.sh` on your FreeNAS
- The script will create `devfs_ruleset 99` on your FreeNAS
- I use `99` because it seems unlikely this would otherwise be used
- To use a different ruleset number, change `RULE_NUM=99`

**I used the FreeNAS console to create the script in my user's home directory**
```bash
ee zwave-ruleset.sh
```

**Add the following contents**
```bash
#!/bin/sh

## Create custom devfs_ruleset RULE_NUM
RULE_NUM=99

/sbin/devfs rule -s ${RULE_NUM} add include 1
/sbin/devfs rule -s ${RULE_NUM} add include 2
/sbin/devfs rule -s ${RULE_NUM} add include 3
/sbin/devfs rule -s ${RULE_NUM} add path zfs unhide
/sbin/devfs rule -s ${RULE_NUM} add path 'bpf*' unhide
/sbin/devfs rule -s ${RULE_NUM} add path 'cua*' unhide
```

- To Save and Exit, press <kbd>ESC</kbd> then press <kbd>ENTER</kbd> twice

**Make the script executable**
```bash
chmod +x zwave-ruleset.sh
```

### Run the script from the FreeNAS console
- Keep this script handy for the issue mentioned above
```bash
sh zwave-ruleset.sh
```

**Check that your custom ruleset has been successfully created**
```bash
devfs rule -s 99
```

- You should see similar output

```bash
$ sudo devfs rule -s 99 show

100 include 1
200 include 2
300 include 3
400 path zfs unhide
500 path bpf* unhide
600 path cua* unhide
```

---

## Setting your jail to use the custom ruleset
- You can do this from the FreeNAS console or use the webui
- I find using the FreeNAS console quickest

For example, if your jail is named `homeassistant`

```bash
iocage set devfs_ruleset=99 homeassistant
iocage restart homeassistant
```

---

## Automatically creating the custom ruleset
- Set `zwave-ruleset.sh` to run at startup using the FreeNAS webui

__*This is required for FreeNAS to automatically (re)create the custom ruleset during (re)boot.*__

[[img/zwave-ruleset-11.2.png]]

[full size image][devfs_ruleset_raw]

---

[del_ruleset]: https://github.com/tprelog/iocage-homeassistant/issues/11
[devfs_ruleset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png


