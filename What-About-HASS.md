**:warning: Version 5 - WIP - Details on this page are incomplete!**

- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->


## TODO: what_about_hass
  - from hass to homeassistant
  - before installing version 5
  - what to change and where to look

# What's changed

- User name switched from `hass` to `homeassistant`
- Prefix to Python Virtualenv changed to `/user/local/share/`

## Change to user name

| **CHANGED** | **OLD VALUE** |     **NEW VALUE**     |   |   |
|:-----------:|:-------------:|:---------------------:|:-:|:-:|
| **`$USER`** |     `hass`    |    `homeassistant`    |   |   |
| **`$HOME`** |  `/home/hass` | `/home/homeassistant` |   |   |
|             |               |                       |   |   |

### Changes to configuration

|   CONFIGURATION<br>DIRECTORY  |       OLD VALUE       |        NEW VALUE       |                              ADDITIONAL<br>NOTES                             | HOW TO<br>RESOLVE |
|:-----------------------------:|:---------------------:|:----------------------:|:----------------------------------------------------------------------------:|:-----------------:|
|     Home Assistant<br>Core    | `$HOME/homeassistant` |  `$HOME/homeassistant` | Only the `$HOME` directory has changed<br>as result of switching the `$USER` |       [LINK]      |
| Configurator<br>(File Editor) |  `$HOME/configurator` |  `$HOME/configurator`  |            The configuration file was<br>renamed to `config.json`            |       [LINK]      |
|   Appdaemon /<br>HADashboard  |   `$HOME/appdaemon`   | `$HOME/appdaemon/conf` |            The configuration is no longer<br>in a nested directory           |       [LINK]      |