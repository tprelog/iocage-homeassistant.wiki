## From FreeNAS to TrueNAS Core - Upgrading Home Assistant Core

This plugin only provides a scripted installation method and some basic helper functions for added convenience. It does not provide a fully managed system like Home-Assistant OS or the Supervisor, and can at times require manual intervention -- Home Assistant _Core_ is installed in a Python Virtualenv. The virtualenv is intended to be disposable and can recreated at anytime. In other words, you can _usually_ reinstall Home Assistant, without reinstalling the entire plugin.

After upgrading your server to TrueNAS Core, plugins can be updated to current release using the TrueNAS console.

```
iocage upgrade $_JAIL_NAME
```

After the jail has been upgraded, these remaining steps should be taken to complete the entire upgrade process.

<details><summary>Z-Wave and Zigbee users - Click here</summary>

<p>

The `devfs_ruleset` used for USB pass through is now created from the plugin manifest. Using a custom ruleset is no longer required and you should set your jail back to the default `devfs_ruleset=4`
```
iocage set devfs_ruleset=4 $_JAIL_NAME
```

</p>

</details>


<details><summary>HomeKit users - Click here</summary>

<p>

_OpenSSL-1.1.1 is now included by default._ If you previously installed or updated openssl following [openssl and HomeKit](https://github.com/tprelog/iocage-homeassistant/wiki/openssl-and-HomeKit), you should undo those changes now.
- if present, remove `/home/${homeassistant_user}/.profile`
- uninstall `openssl` and reset the `homeassistant_openssl` variable
```
iocage console $_JAIL_NAME
# Press 0 to exit the menu

mv /home/${homeassistant_user}/.profile /home/${homeassistant_user}/.profile.old
package delete openssl
sysrc -X homeassistant_openssl
```

To complete this process, you will need to rebuild the Home Assistant virtualenv.


</p>

</details>


### Python has been updated and the virtualenv location has changed

You will need to rebuild the virtualenv (reinstall Home Assistant) with the updated Python version.

Enter the jails console and exit the menu.
```
iocage console $_JAIL_NAME
# Press 0 to exit the menu
```

If you have recently installed this plugin, Home Assistant may have been installed with the updated defaults. You can use this command to list the rcvars that are currently set.
```
sysrc -a | grep ^homeassistant
```


- Example from the _previous settings_.
```
homeassistant_python: /usr/local/bin/python3.7
homeassistant_venv: /srv/homeassistant
```

- Example from the _updated settings_. 
```
homeassistant_python: /usr/local/bin/python3.8
homeassistant_venv: /usr/local/share/homeassistant
```


**If your plugin is using the previous settings**, they should be changed.

Stop the homeassistant service and remove the old virtualenv and cache directory.
```
service homeassistant stop
rm -r /srv/homeassistant
rm -r /home/hass/.cache
```

Set the updated virtualenv location and Python version to use.
```
sysrc homeassistant_venv=/usr/local/share/homeassistant
sysrc homeassistant_python=/usr/local/bin/python3.8
```

Install Home Assistant and run the `check_config` script. (Running a config check at this point will cause Home Assistant to finish installing any additional Python packages it may require. This will help speed-up the initial startup.)
```
service homeassistant install homeassistant
service homeassistant check_config
```

Start Home Assistant.
```
service homeassistant start
```

**If your plugin is using the updated setting**, you can use the reinstall command to rebuild the virtualenv.
```
service homeassistant stop
service homeassistant reinstall
```

Running a config check at this point will cause Home Assistant to finish installing any additional Python packages it may require. This will help speed-up the initial startup.
```
service homeassistant check_config
```

Start Home Assistant.
```
service homeassistant start
```

---

### Trouble in paradise

A few users have reported errors (issues that started on 11.3-RELEASE) after upgrading to TrueNAS Core _and_ upgrading the jail to the current release. In these cases, the following two commands were used inside the jail, after which the virtualenv was able to be successfully rebuilt and Home Assistant was saved!
```
pkg-static update -f
pkg-static upgrade -f
```

---

**If anything has gone wrong, please remember, your configuration is stored separately in the `/home/${homeassistant_user}` directory. Even if it becomes impossible to recover Home Assistant, as long as you _do not destroy the jail_, you configuration can still be saved.**
