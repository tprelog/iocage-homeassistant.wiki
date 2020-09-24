


*always under construction*

This wiki is intended to provide some additional information related to running Home Assistant Core, using a python virtualenv, on FreeNAS 11.3 and TrueNAS Core 12 or later. _This is not a replacement for the [official docs][ha_docs]_.

## Home Assistant Community Guides
- [Home Assistant Core -- FreeNAS Community Plugin][ha_113qs]
- [My (outdated) Quick Start for Home Assistant Core on FreeNAS 11.2][ha_112qs]

[ha_113qs]: https://community.home-assistant.io/t/home-assistant-core-freenas-community-plugin/170542?u=troy
[ha_112qs]: https://community.home-assistant.io/t/my-outdated-quick-start-for-home-assistant-core-on-freenas-11-2/71882?u=troy


## Attention HomeKit Users

>:warning: FreeNAS 11.3 - HomeKit requires openssl 1.1.0 or later as the HomeKit Accessory Protocol (HAP) uses the ChaCha20 stream cipher and the Poly1305 authenticator. Please beware that the 11.3-RELEASE base only contains openssl 1.0.2. A Home Assistant jail ( including this plugin ) can be manually updated to use openssl 1.1.1 in order to allow HomeKit to work again. Thanks goes to @RafalLukawiecki for providing the keys to this solution
>
>:information_source: TrueNAS Core 12.x - This does not apply to FreeBSD 12 / TrueNAS Core. The 12.1-RELEASE base already contains openssl-1.1.1. HomeKit should work without intervention.

- [Using updated openssl for HomeKit][HK]

[HK]: https://github.com/tprelog/iocage-homeassistant/wiki/openssl-and-HomeKit#to-fix-or-update-openssl-in-an-existing-install-using-the-freenas-113-plugin


## Using USB Z-Wave and Zigbee controllers

>:warning: To directly access USB devices like the Aeotec Gen-5 Z-Stick, Nortek HUSBZB-1 or similar USB controllers inside an iocage jail, you will need to use a custom devfs_ruleset. Before a jail can use the custom devfs_ruleset, it must first be created on the FreeNAS host.
>
>:information_source: The TrueNAS Core 12.x Community Plugin now creates the custom ruleset from the plugin manifest. No additional steps are required to access Z-Wave or Zigbee USB controllers!

- [Using a USB Z-Wave or Zigbee controller][add_ruleset]

[add_ruleset]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-USB-Z-Wave-or-Zigbee-controller



## Using the OpenZWave (beta) integration

>The [OpenZwave (beta)](https://www.home-assistant.io/integrations/ozw/) integration for Home Assistant requires that [ozwdaemon][ozw1] is running somewhere on your network. (ozwdaemon is provided by qt-openzwave)

- [Outline steps to use a RPI and docker for ozwdaemon][ozw2]
- [Create a separate iocage jail for ozwdaemon][ozw3]

[ozw1]: https://github.com/OpenZWave/qt-openzwave#qt-openzwave
[ozw2]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-RPI-for-Z-Wave
[ozw3]: https://github.com/tprelog/iocage-ozwdaemon/wiki

---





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
