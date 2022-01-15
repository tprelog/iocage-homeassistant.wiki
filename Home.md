<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->

[FreeNAS_Alert]: https://github.com/tprelog/iocage-homeassistant/wiki/Attention-FreeNAS-Users
[version_5]: https://github.com/tprelog/iocage-homeassistant/wiki/About-Version-5
[no_more_hass]: https://github.com/tprelog/iocage-homeassistant/wiki/No-More-HASS

[external_dataset]: https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset
[smb_share]: https://github.com/tprelog/iocage-homeassistant/wiki/smb_share

[updates]: https://github.com/tprelog/iocage-homeassistant/wiki/Updating-Home-Assistant

*always under construction*

:warning: **_This plugin does not provide a fully managed system like Home Assistant OS. There is no Supervisor hence addons are not available. You are still in control and there will be occasions that require manual intervention!_**

This plugin provides a scripted installation of [Home Assistant Core][core_adr]. _This is considered an advanced installation method and using this plugin is not an exception._ Home Assistant Core is Python application that runs inside the jail, using a Python Virtualenv created during the installation.

[Updates for Home Assistant are performed using the jail's console][updates]

### This plugin will create an iocage jail for Home Assistant Core
- Home Assistant Core will be installed using a Python Virtualenv
- Also includes options to create *separate* Python Virtualenvs for the following
  - [AppDaemon][AD] -- *includes [HADashboard][HD]*
  - [Hass Configurator][HC] -- :wrench: **File Editor**
- A separate directory for each virtualenv ( service ) will be created under `/usr/local/share`
- The plugin's provided services run as non-root user `homeassistant` with a uid of `8123`
-  Separate configuration directories for each service are located in `/home/homeassistant`

***This Community Plugin provides [these basic configuration files][config_overlay] to help get started***



:information_source: **A simple console menu is provided to help with *basic tasks***

[core_adr]: https://github.com/home-assistant/architecture/blob/master/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core
[ha_console_menu]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/v5_ha_console_menu.png
[[[img/v5_ha_console_menu.png]]][ha_console_menu]

## Home Assistant Community

- [Home Assistant Core -- <s>FreeNAS</s> TrueNAS Core Community Plugin][ha_113qs]
- [My (outdated) Quick Start for Home Assistant Core on FreeNAS 11.2][ha_112qs]

[ha_113qs]: https://community.home-assistant.io/t/home-assistant-core-freenas-community-plugin/170542?u=troy
[ha_112qs]: https://community.home-assistant.io/t/my-outdated-quick-start-for-home-assistant-core-on-freenas-11-2/71882?u=troy

[ha_docs]: https://www.home-assistant.io/docs/

[HC]: https://www.home-assistant.io/docs/ecosystem/hass-configurator/
[AD]: https://www.home-assistant.io/docs/ecosystem/appdaemon/
[HD]: https://www.home-assistant.io/docs/ecosystem/hadashboard/
[config_overlay]: https://github.com/tprelog/iocage-homeassistant/tree/master/overlay/usr/local/examples
