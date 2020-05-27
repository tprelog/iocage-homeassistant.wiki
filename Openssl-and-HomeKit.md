_Thanks goes to @RafalLukawiecki for providing the keys to this solution_ 

>HomeKit requires openssl 1.1.0 or later as the HomeKit Accessory Protocol (HAP) uses the ChaCha20 stream cipher and the Poly1305 authenticator. Please beware that the 11.3-RELEASE base only contains openssl 1.0.2.

The FreeNAS 11.3 Community plugin has been updated to use openssl 1.1.1 for Home Assistant Core. This should allow HomeKit to work again. If you installed the FreeNAS 11.3 plugin after 05/26/2020, HomeKit should work out of the box :tada:

---

### **To fix or update openssl in an existing install using the FreeNAS 11.3 plugin**

First "UPDATE" the plugin using the FreeNAS webui

![image](https://user-images.githubusercontent.com/35702532/82958816-504dd900-9f84-11ea-8f49-006d149e6424.png)

After the update, you will still need to reinstall the homeassistant virtualenv using the updated openssl. You can do this from the jail console using the service reinstall command.

**To reinstall the current HA version you are running**
```
iocage console $_JAIL_NAME
# Press `0` to exit the menu
service homeassistant reinstall
```

**To reinstall using the latest (stable) release available**
```
iocage console $_JAIL_NAME
# Press `0` to exit the menu
service homeassistant reinstall upgrade
```

**To reinstall using a specific version**

- example - Home Assistant 0.109.3
```
iocage console $_JAIL_NAME
# Press `0` to exit the menu
service homeassistant reinstall 0.109.3
```

---

### **To fix or update openssl in an existing install using a manually created jail**
- These manual steps can also be used in the FreeNAS 11.3 plugin

Connect to the jail console, stop the homeassistant service, then install the updated openssl
```bash
iocage console $_JAIL_NAME
service homeassistant stop
pkg install -y openssl
```

Switch to the user `hass` (or who ever runs HA) and create a `.profile` in that user's the home directory
```bash
su - hass
ee .profile
```

Add the following lines to `.profile`
```
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:~/bin
export CFLAGS=-I/usr/local/include
export LDFLAGS=-I/usr/local/include
```

You can `source` this file to apply the changes
```bash
source .profile
```

Now a quick check to make sure we have the updated openssl
```bash
openssl version

## output
OpenSSL 1.1.1g  21 Apr 2020
```

Next *you should* remove the `.cache` directory before reinstalling
```bash
rm -rf .cache
```

Finally, still as user `hass` (or who ever runs HA), activate the virtualenv and reinstall homeassistant using the updated openssl
```bash
source /srv/homeassistant/bin/activate
pip install --force-reinstall homeassistant
deactivate && exit
```

Start the homeassistant service
```bash
service homeassistant start
```

Try again to use HomeKit!