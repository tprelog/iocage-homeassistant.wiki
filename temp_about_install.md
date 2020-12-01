:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

:warning: **WIP** - _**Details on this page are incomplete and subject to change!**_

[core_adr]: https://github.com/home-assistant/architecture/blob/master/adr/0016-home-assistant-core.md#0016-installation-method-home-assistant-core

# About installing this plugin

The goal is to get Home Assistant installed, providing a basic configuration to start from. I will try to provide further tips when possible. 

:information_source: Installing Home Assistant Core, is considered an advanced installation method [link] and that is no different when using this plugin. This plugin provides a [scripted installation method for installing Home Assistant Core][core_adr] using a Python Virtualenv. For convenience, a simple console menu has been added, providing basic functions to help manage Home Assistant and the virtualenv where it is contained. This plugin does not provide a fully managed system like Home Assistant OS or the Supervisor.

_You are still in control and there will be occasions that require manual intervention._

## A plugin is still a jail

- TO DO: Find and link something explaining the general difference


In the world of Home Assistant, saying this is a "plugin" refers to an _installation method_ only. This is a scripted installation of the manual guide [link] -- The main focus is getting Home Assistant installed and to provide some basic convenience in order to help manage some common tasks for a virtualenv (install, update, run at boot) with Home Assistant.

### This is very simple

For Home Assistant, the term "plugin" means
- Pressing a button in the TrueNAS UI to install Home Assistant Core

**What installing this plugin does**
- Creates a FreeBSD based jail (at time of writing 12.1-RELEASE)
  - Z-Wave and Zigbee USB sticks are pass through automagically
- Install required system packages (like Python [like_to_ADR]) inside the jail
  - list of packages can be viewed in the manifest [link]
- Adds a user who will run the service
  - user/group `homeassistant` with ID `8123`
- Provides `rc.d/homeassistant` and other files in the overlay [link]

**What upgrading this plugin does**
- Update the FreeBSD base system and other packages inside the jail
  - list of packages can be viewed in the manifest [link]
- Updates rc.d/homeassistant and other files in the overlay [link]

---

:thinking: Notice I have not mentioned anything about actually installing, upgrading or running Home Assistant Core itself - That is because those tasks handled by the `rc.d/homeassistant` script. I am explaining it this way to help demonstrate that there is nothing special, or different about Home Assistant when you are using the "plugin" as apposed to a "jail". A plugin is still a jail and the `rc.d/homeassistant` script works exactly same in both!


