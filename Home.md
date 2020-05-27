
*always under construction*

This wiki is intended to provide additional information related to running Home Assistant Core on FreeNAS. This is not a replacement for the [official docs][ha_docs]. This wiki _should eventually contain_ the all the steps used to create the FreeNAS Community Plugin for Home Assistant Core.

---

### Attention HomeKit Users

>HomeKit requires openssl 1.1.0 or later as the HomeKit Accessory Protocol (HAP) uses the ChaCha20 stream cipher and the Poly1305 authenticator. Please beware that the 11.3-RELEASE base only contains openssl 1.0.2. -- The FreeNAS 11.3 Community plugin has been updated to use openssl 1.1.1 for Home Assistant Core. This should allow HomeKit to work again. If you installed the FreeNAS 11.3 plugin after 05/26/2020, HomeKit should work out of the box :tada:

Thanks goes to @RafalLukawiecki for providing the keys to this solution

- [Using updated openssl for HomeKit][HK]

[HK]: https://github.com/tprelog/iocage-homeassistant/wiki/openssl-and-HomeKit#to-fix-or-update-openssl-in-an-existing-install-using-the-freenas-113-plugin

---

### Using USB Z-Wave and Zigbee controllers

>To directly access devices like the Aeotec Gen-5 USB Stick, Nortek HUSZB-1 or similar USB controllers inside an iocage-jail, you will need to use a custom devfs_ruleset. Before a jail can use the custom ruleset, it must first be created on the FreeNAS host.

- [Using a USB Z-Wave or Zigbee controller][add_ruleset]

[add_ruleset]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-USB-Z-Wave-or-Zigbee-controller


---


### Using the *new* OpenZWave (beta)

>The [OpenZwave (beta)](https://www.home-assistant.io/integrations/ozw/) integration for Home Assistant requires that [ozwdaemon][ozw1]] is running somewhere on your network. (ozwdaemon is provided by qt-openzwave) Unfortunately,  *there is currently no easy solution for running [ozwdaemon][ozw1] on FreeNAS* , but do not despair, there is a relatively simple solution. As I mentioned before, I have moved my Z-Stick, from my FreeNAS, to a RPI 3B+ running Raspbian Buster Lite with Docker to provide ozwdaemon. There are already, many guides and videos around the internet to provide details about installing and using both Raspbian and Docker. Based on such guides, I have put together this outline of the minimal steps I used to setup my RPI for running ozwdaemon.

- [Minimal steps to use a RPI for ozwdaemon][ozw2]

[ozw1]: https://github.com/OpenZWave/qt-openzwave#qt-openzwave
[ozw2]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-RPI-for-Z-Wave


---


### Home Assistant Community
- [Home Assistant Core -- FreeNAS Community Plugin][ha_113qs]
- [My (outdated) Quick Start for Home Assistant Core on FreeNAS 11.2][ha_112qs]

[ha_113qs]: https://community.home-assistant.io/t/home-assistant-core-freenas-community-plugin/170542?u=troy
[ha_112qs]: https://community.home-assistant.io/t/my-outdated-quick-start-for-home-assistant-core-on-freenas-11-2/71882?u=troy



**The current release is intended for FreeNAS 11.3 but should work with FreeNAS 11.2-U7 or later**
- The current artifact files for this FreeNAS plugin can be found [HERE][4]
- All of my FreeNAS plugin manifests can be found [HERE][3]

[3]: https://github.com/tprelog/freenas-plugin-index
[4]: https://github.com/tprelog/iocage-homeassistant/tree/11.3-RELEASE

[ha_docs]: https://www.home-assistant.io/docs/

[HC]: https://www.home-assistant.io/docs/ecosystem/hass-configurator/
[AD]: https://www.home-assistant.io/docs/ecosystem/appdaemon/
[HD]: https://www.home-assistant.io/docs/ecosystem/hadashboard/

[config]: https://github.com/tprelog/iocage-homeassistant/tree/11.3-RELEASE/overlay/root/.hass_overlay
