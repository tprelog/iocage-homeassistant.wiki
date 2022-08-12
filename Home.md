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


:warning: Home Assistant only supports Linux, OSX and Windows using WSL. FreeBSD is not supported. This plugin runs in a FreeBSD jail, therefore it is not supported. Some integrations will not work as expected!

:warning: In light of recent changes to Home Assistant, I’ve decided to have this removed from the community plugins on TrueNAS CORE. As Home Assistant continues to grow and add new features, installation on FreeBSD no longer “just works” as it had for so many years in the past. I will leave this artifact repo on GitHub for those who wish to continue using the plugin or add the files to a regular jail. However, I can not leave this so easily accessible when Home Assistant’s own default configuration no longer works as expected. Existing plugin installations will continue to work and can be maintained as you would any regular jail.

:warning: This plugin provides a scripted installation of [Home Assistant Core](https://github.com/home-assistant/architecture/blob/6da4482d171f2ef04de9320d313526653b5818b4/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core). This is considered an advanced installation method, using this plugin will not be an exception. This plugin does not provide a fully managed system like Home Assistant OS. There is no Supervisor hence addons are not available. Manual intervention and use of the command line will be required!

:warning: This plugin is not actively maintained. At this time I am no longer using TrueNAS CORE or any iocage jails. As a consequence I may not be aware of, and proactively fixing any issues that could arise. If you're having trouble with the installation of this plugin you can still open an issue and I will do my best to help. While no further development is currently planned I will continue trying to support this plugin for as long as it remains feasible.

---

### This plugin will create an iocage jail for Home Assistant Core
- Home Assistant Core will be installed using a Python Virtualenv
- [Updates for Home Assistant are performed using the jail's console][updates]
- Also includes options to create *separate* Python Virtualenvs for the following
  - [AppDaemon][AD] -- *includes [HADashboard][HD]*
  - [Hass Configurator][HC] -- :wrench: **File Editor**
- A separate directory for each virtualenv ( service ) will be created under `/usr/local/share`
- The plugin's provided services run as non-root user `homeassistant` with a uid of `8123`
-  Separate configuration directories for each service are located in `/home/homeassistant`

***This plugin provides [these basic configuration files][config_overlay] to help get started***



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

[HC]: https://github.com/danielperna84/hass-configurator#hass-configurator
[AD]: https://appdaemon.readthedocs.io/en/latest
[HD]: https://appdaemon.readthedocs.io/en/latest/DASHBOARD_INSTALL.html
[config_overlay]: https://github.com/tprelog/iocage-homeassistant/tree/master/overlay/usr/local/examples
