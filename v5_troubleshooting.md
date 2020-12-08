<!-- markdownlint-disable MD001 -->
<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->

:warning: **Version 5 - WIP - This page may be incomplete!**

This page is here so I can start making notes on things I usually don't mention.

- If you care, feel free to open an issue with any feed back, suggestions or questions.

---

#### A plugin manifest matching homeassistant could not be found

```text
iocage set plugin_repository="https://github.com/ix-plugin-hub/iocage-plugin-index.git" $jail
```

#### No Z-wave or Zigbee USB on TrueNAS

```text
iocage set devfs_ruleset=4 $jail
iocage restart $jail
```
