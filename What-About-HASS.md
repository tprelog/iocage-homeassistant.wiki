**:warning: Version 5 - WIP - Details on this page may be incomplete!**

- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

# What's changed

With long term use, things in this plugin have changed several times. For example, I recently dropped the old `hass` username and refactored the installation, [based on the manual guide for FreeNAS](https://community.home-assistant.io/t/installation-of-home-assistant-on-your-freenas/195158). Previously, this was based on the [guide for the Raspberry Pi](https://www.home-assistant.io/docs/installation/raspberry-pi/). These changes were made [back in July of 2020](https://github.com/tprelog/iocage-homeassistant/commit/3f7538cc8bd1d0ef77080b089b15ccb5bb439c1a), in time for the release of TrueNAS Core BETA. So if you installed this plugin after that, you are likely using the new defaults already.

**These changes will effect any users who have initially installed this plugin _on FreeNAS before August 2020._**

- User name switched from `hass` to `homeassistant`
- Prefix to Python Virtualenv changed to `/user/local/share/`

## Change of User Name

| **CHANGED** | **OLD VALUE** |     **NEW VALUE**     |
|:-----------:|:-------------:|:---------------------:|
| **`$USER`** |     `hass`    |    `homeassistant`    |
| **`$HOME`** |  `/home/hass` | `/home/homeassistant` |


### Changes to Configuration

|   CONFIGURATION<br>DIRECTORY  |       OLD VALUE       |        NEW VALUE       |                              ADDITIONAL<br>NOTES                             | HOW TO<br>RESOLVE |
|:-----------------------------:|:---------------------:|:----------------------:|:----------------------------------------------------------------------------:|:-----------------:|
|     Home Assistant<br>Core    | `$HOME/homeassistant` |  `$HOME/homeassistant` | Only the `$HOME` directory has changed as result of switching the `$USER` |      see below      |
| Configurator<br>(File Editor) |  `$HOME/configurator` |  `$HOME/configurator`  |            The configuration file was<br>renamed to `config.json`            |       see below      |
|   Appdaemon /<br>HADashboard  |   `$HOME/appdaemon/conf`   | `$HOME/appdaemon` |            The configuration is no longer<br>in a nested directory           |       see below      |

[LINK1]: https://github.com/tprelog/iocage-homeassistant/wiki/What-About-HASS#home-assistant-core
[LINK2]: https://github.com/tprelog/iocage-homeassistant/wiki/What-About-HASS#configurator-file-editor
[LINK3]: https://github.com/tprelog/iocage-homeassistant/wiki/What-About-HASS#appdaemon--hadashboard

---

#### Home Assistant Core

This should not affect the function of Home Assistant Core directly. However, it is possible this change could affect certain integrations. For example if you are using a shell script, the path to the script may have changed.

**To resolve this issue:** You will need to change any paths referencing `/home/hass` to `/home/homeassistant`

The path to the Home Assistant configuration directory can be overridden using `sysrc`

- _This is not recommended_ and will not be supported
- To manually restore the previous `hass` settings

```
sysrc homeassistant_config_dir="/home/hass/homeassistant"
```

---

#### Configurator (File Editor)

The configuration file for the configurator was renamed to `config.json`. The `.json` extension was added simply to provide syntax highlighting when viewing in a capable editor.

**To resolve this issue**: Rename `configurator/configurator.conf` to `configurator/config.json`

The path to the Configurator configuration file can be overridden using `sysrc`

- _This is not recommended_ and will not be supported
- To manually restore the previous `hass` settings

```
sysrc configurator_config="/home/hass/configurator/configurator.conf"
```

---

#### AppDaemon / HaDashboard

The nested `appdaemon/conf` configuration directory for AppDaemon has been removed.

**To resolve this issue**: Simply move the contents out of `appdaemon/conf` to `appdaemon`. Paths to other directories such as `appdaemon/dashboards` and `appdaemon/apps` are set in the `appdaemon.yaml` configuration file. You will also need to go through this file and change any paths referencing `/home/hass` to `/home/homeassistant`.

The path to the AppDaemon configuration directory can be overridden using `sysrc`

- _This is not recommended_ and will not be supported
- To manually restore the previous `hass` settings

```
sysrc appdaemon_config_dir="/home/hass/appdaemon/conf"
```
