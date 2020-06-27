_Thanks goes to @RafalLukawiecki for providing the keys to this solution_ 

>HomeKit requires openssl 1.1.0 or later as the HomeKit Accessory Protocol (HAP) uses the ChaCha20 stream cipher and the Poly1305 authenticator. Please beware that the 11.3-RELEASE base only contains openssl 1.0.2.

An 11.3-RELEASE jail, including the FreeNAS 11.3 Community plugin can be updated to use openssl 1.1.1 following these steps. This should allow HomeKit to work again, however using this current approach will break the Z-Wave (1.4) integration. A second workaround will also be required if you want to use both Z-Wave and HomeKit in the same 11.3-RELEASE jail.

### **To fix or update openssl in a manually created jail**
- These steps can also be used in the FreeNAS 11.3 Community plugin

Connect to the jail console, stop the homeassistant service, then install the updated openssl
```bash
iocage console $_JAIL_NAME
service homeassistant stop
pkg install -y openssl
```

Switch to the user `hass` (or who ever runs HA) and create a `.profile` in that user's home directory
```bash
su - hass
ee .profile
```

Add the following lines to `.profile`
```
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:~/bin
export CPATH=/usr/local/include
export LIBRARY_PATH=/usr/local/lib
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