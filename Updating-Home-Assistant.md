### :warning: Since this plugin has been removed from TrueNAS CORE, running a Plugin UPDATE is no longer available

If Home Assistant requires a Python upgrade, please see [Upgrading Python](https://github.com/tprelog/iocage-homeassistant/wiki/Upgrading-Python) instead.

---

>When will I be able to update Home-Assistant to the newest version? Is the release of the update coming soon to the community plugin on TrueNAS?

A **Plugin UPDATE** is typically not required to update Home Assistant or other included services. In this plugin, each service is installed in a separate python virtualenv.

A **Plugin UPDATE** <s>is</s> was for everything outside of the virtualenvs, like the [system requirements](https://github.com/ix-plugin-hub/iocage-plugin-index/blob/master/homeassistant.json), [startup scripts](https://github.com/tprelog/iocage-homeassistant/tree/master/overlay/usr/local/etc/rc.d) and [console menu](https://github.com/tprelog/iocage-homeassistant/tree/master/overlay/root/.plugin/bin).

![](https://community-assets.home-assistant.io/original/4X/f/9/3/f93d331902da866943a0ec816791d674b212d3df.png)

*Most of the time*, you can update Home Assistant (and other services) as soon as a new version is released. Here we are updating the application inside each virtualenv. This can be done using the jail's console menu.

![image|690x352](https://community-assets.home-assistant.io/original/4X/5/b/0/5b01a82fdd08aaa458ff16ab70fd14a9a14be918.png)

![image|690x361](https://community-assets.home-assistant.io/original/4X/c/8/4/c844ca1103219e4d87e92065a1db02feeb87eac2.png)

![image|690x290](https://community-assets.home-assistant.io/original/4X/1/b/c/1bc3e65cc8d52955625df1768fc954d9b0666417.png)
