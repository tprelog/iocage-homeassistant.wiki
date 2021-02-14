<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->

[FreeNAS_Alert]: https://github.com/tprelog/iocage-homeassistant/wiki/Attention-FreeNAS-Users
[version_5]: https://github.com/tprelog/iocage-homeassistant/wiki/About-Version-5
[no_more_hass]: https://github.com/tprelog/iocage-homeassistant/wiki/No-More-HASS

[external_dataset]: https://github.com/tprelog/iocage-homeassistant/wiki/external_dataset
[smb_share]: https://github.com/tprelog/iocage-homeassistant/wiki/smb_share

[install_script]: https://github.com/tprelog/iocage-homeassistant/blob/master/post_install.sh
[overlay]: https://github.com/tprelog/iocage-homeassistant/tree/master/overlay

*always under construction*

:warning: **Attention FreeNAS users**

- [Support for this plugin on FreeNAS has depreciated!][FreeNAS_Alert]
- [No More HASS - See breaking changes in version 5][no_more_hass]

# [**Plugin Version 5**][version_5]

Let me get straight to the point, I'm just a regular user who has been running Home Assistant Core on my <s>FreeNAS</s> TrueNAS server since 2017. The information shared here outlines some *basic examples* of what I have learned through experience over that time. To be clear, *I am not an expert to any of this!* When I say "learned through experience", I mean figuring it out as I go, usually with *a lot* of trail and error :smile:

This wiki is intended to provide some additional information related to the setup and running of the Home Assistant Core, community plugin on <s>FreeNAS</s> TrueNAS CORE. This is not an in depth guide or replacement for any official documentation. I only intend to outline a basic setup in order to help new users get started. Hopefully, this will also provide enough information for an experienced user to further configure this plugin to fit their needs.

**First, let me briefly say what this plugin provides**

This plugin provides a scripted installation method to install [Home Assistant Core][core_adr]. _This is considered an advanced installation method and using this plugin is not an exception._ Home Assistant Core is Python application that runs inside the jail, using a Python Virtualenv created during the installation. **Updates for this plugin refer to the [installation script][install_script] and files provided in the [overlay][overlay]. _Updates to this plugin are not related to updates for Home Assistant Core._** Updates for Home Assistant are preformed using the jail's console. A simple console menu has been provided to help simplify this task.

:warning: **_This plugin does not provide a fully managed system like Home Assistant OS. There is no Supervisor hence addons are not available. You are still in control and there will be occasions that require manual intervention!_**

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



## Wiki Pages

- [About Version 5][version_5]
- [No More HASS - Breaking Changes in Version 5][no_more_hass]
- [Moving Configuration to an External Dataset][external_dataset]
- [Access Configuration Using a SMB Share][smb_share]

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
