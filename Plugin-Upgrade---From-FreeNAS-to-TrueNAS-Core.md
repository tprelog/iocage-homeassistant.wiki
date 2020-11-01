## Reinstalling Home Assistant Core with the new defaults
This plugin installs Home Assistant Core in a Python Virtualenv. The virtualenv is intended to be disposable and can recreated at anytime. In other words, you can usually reinstall Home Assistant, without reinstalling the entire plugin.

### Python has been updated and the virtualenv location has changed!

_OpenSSL-1.1.1 is now included by default. If you previously installed or updated openssl (HomeKit users) [Start here](https://github.com/tprelog/iocage-homeassistant/wiki/Plugin-Upgrade---From-FreeNAS-to-TrueNAS-Core#homekit-users---using-openssl-from-the-package-repo-no-longer-required)_

Stop the homeassistant service and remove the old virtualenv
```
iocage console $_JAIL_NAME
# Press 0 to exit the menu
service homeassistant stop
rm -r /srv/homeassistant
```

Set new virtualenv location and Python version to use.
```
sysrc homeassistant_venv=/usr/local/share/homeassistant
sysrc homeassistant_python=/usr/local/bin/python3.8
```

Install Home Assistant and run the check_config script. (Running config_check at this point will cause Home Assistant to finish installing any additional Python packages it requires. This will help speed up the initial startup.)
```
service homeassistant install
service homeassistant check_config
```

Start Home Assistant.
```
service homeassistant start
```

---

#### HomeKit users - Using OpenSSL from the package repo no longer required.
- if present, remove `/home/${homeassistant_user}/.profile`
- uninstall openssl and reset the homeassistant variable
```
iocage console $_JAIL_NAME
# Press 0 to exit the menu
mv /home/${homeassistant_user}/.profile /home/${homeassistant_user}/.profile.old
package delete openssl
sysrc -X homeassistant_openssl
```
Finally, reinstall the Home Assistant virtualenv, as [shown above](https://github.com/tprelog/iocage-homeassistant/wiki/Plugin-Upgrade---From-FreeNAS-to-TrueNAS-Core#python-has-been-updated-and-the-virtualenv-location-has-changed)

---

#### Z-Wave and Zigbee users - The `devfs_ruleset` is now created from the plugin manifest.
- using a custom ruleset is no longer required
- you should set your jail back to the default `devfs_ruleset=4`
```
iocage set devfs_ruleset=4 $_JAIL_NAME
```
