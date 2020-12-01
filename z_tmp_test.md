:see_no_evil: **Don't look here -- This is just a page fir testing :hankey:**

---

# Image links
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


## Test three
- same as test 4, just harder to read the links , just harder to read the links
- not worth showing code

[[[img/zwave-ruleset-11.2.png]]](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)

## Test two
- same as test 5, just harder to read the links
- not worth showing code

[![[img/zwave-ruleset-11.2.png]](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)](https://raw.githubusercontent.com/wiki/tprelog/iocage-homeassistant/img/zwave-ruleset-11.2.png)

## Test one
- displays image stored in repo, but clicking does not it show full size
- requires a second, separate link under picture :disappointed:
```
[[img/zwave-ruleset-11.2.png]]
[full size image][devfs_ruleset_raw]
```
[[img/zwave-ruleset-11.2.png]]
[full size image][devfs_ruleset_raw]
