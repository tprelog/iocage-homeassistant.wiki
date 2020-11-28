# Test page

[devfs_ruleset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png

## Test five

- holy brackets `[![[img/png]][link_2_raw]][link_2_raw]`
- for the added confusion we gain working markdown preview in vs-code (after raw image has been uploaded)

```bash
# create reference link to raw image on GitHub
[devfs_ruleset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png

# create link to raw image, using some sort of linking magic
[![[img/zwave-ruleset-11.2.png]][devfs_ruleset_raw]][devfs_ruleset_raw]
```

[![[img/zwave-ruleset-11.2.png]][devfs_ruleset_raw]][devfs_ruleset_raw]

## Test four

- short form, easier to understand
- does not preview in vs-code

```bash
# create reference link to raw image on GitHub
[devfs_ruleset_raw]: https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png

# create link to raw image, using relative link to image stored in repository
[[[img/zwave-ruleset-11.2.png]]][devfs_ruleset_raw]
```

[[[img/zwave-ruleset-11.2.png]]][devfs_ruleset_raw]

---

same result, just harder to read the links

## Test three

[[[img/zwave-ruleset-11.2.png]]](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)

## Test two

[![[img/zwave-ruleset-11.2.png]](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)

## Test one

[[img/zwave-ruleset-11.2.png]]
[full size image][devfs_ruleset_raw]
