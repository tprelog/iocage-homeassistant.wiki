
*always under construction*

:information_source: Let me get straight to the point, I'm just a regular user who has been running Home Assistant Core on my <s>FreeNAS</s> TrueNAS server since 2017. The information shared here outlines some *basic examples* of what I have learned through experience over that time. To be clear, *I am not an expert to any of this!* When I say "learned through experience", I mean figuring it out as I go, usually with *a lot* of trail and error :smile:

This wiki is intended to provide some additional information related to the setup and running of the Home Assistant Core, community plugin on <s>FreeNAS</s> TrueNAS CORE. This is not an in depth guide or replacement for any official documentation. I only intend to outline a basic setup in order to help new users get started. Hopefully, this will also provide enough information for an experienced user to further configure this plugin to fit their needs.

:warning:  **Attention FreeNAS users**  –  **The FreeBSD 11.3-RELEASE is now past it’s EOL date** .

This has been causing various issues for  *this plugin on FreeNAS* , that seem beyond my control. To my understanding, as packages in the FreeBSD repos have been updated, some are no longer compatible with the 11.3-RELEASE. From the limited number of Google results I can find, the solution is upgrading to a supported RELEASE.

*I am not able to support using this plugin with the expired 11.3-RELEASE base.*

At this time, ix-systems has no plans for switching the ***FreeNAS** plugins* to the 11.4-RELEASE and I have not found another way to make a plugin use the next release. To my knowledge, using the 11.4-RELEASE can only be accomplished by manually creating jail.

This leaves two options for Home Assistant:

1. Manually creating an 11.4-RELEASE jail on FreeNAS 11.3
2. Switch your FreeNAS to the TrueNAS-12.0-Stable train

There are several people who have opted for upgrading to TrueNAS Core. So far, everyone has been able to restore Home Assistant to full functionality after doing so. *If your ready to upgrade*, I think this is the best option. An updated version of OpenSSL is already included in the FreeBSD base, which requires no workarounds for Home Assistant. Other issue that are appearing in the 11.3-RELEASE, simply do not exist.

I've started a wiki page to help get your existing plugin working again on TrueNAS Core

[Plugin Upgrade from FreeNAS to TrueNAS Core](https://github.com/tprelog/iocage-homeassistant/wiki/Plugin-Upgrade---From-FreeNAS-to-TrueNAS-Core)

---

## Home Assistant Community
- [Home Assistant Core -- <s>FreeNAS</s> TrueNAS Core Community Plugin][ha_113qs]
- [My (outdated) Quick Start for Home Assistant Core on FreeNAS 11.2][ha_112qs]

[ha_113qs]: https://community.home-assistant.io/t/home-assistant-core-freenas-community-plugin/170542?u=troy
[ha_112qs]: https://community.home-assistant.io/t/my-outdated-quick-start-for-home-assistant-core-on-freenas-11-2/71882?u=troy

[ha_docs]: https://www.home-assistant.io/docs/

[HC]: https://www.home-assistant.io/docs/ecosystem/hass-configurator/
[AD]: https://www.home-assistant.io/docs/ecosystem/appdaemon/
[HD]: https://www.home-assistant.io/docs/ecosystem/hadashboard/
