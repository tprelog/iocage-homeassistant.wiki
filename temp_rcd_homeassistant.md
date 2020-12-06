:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

## TODO: rcd_homeassistant
  - should cover all the available setting
  - basic example to setup using `sysrc`
  - rcvars for setup
  - rcvars for hass [link]
  - I think a separate page for describing extra commands?

rcvars (with default value) used by the homeassistant service

```bash
${homeassistant_enable:="NO"}
${homeassistant_rc_debug:="OFF"}
${homeassistant_umask:-"022"}
${homeassistant_user:="homeassistant"}

${homeassistant_group:="$(id -gn ${homeassistant_user})"}

${homeassistant_user_dir:="${HOME}"}
${homeassistant_config_dir:="${homeassistant_user_dir}/.${name}"}

${homeassistant_python:="/usr/local/bin/python3.8"}
${homeassistant_venv:="/usr/local/share/homeassistant"}

${homeassistant_log_file:-}
${homeassistant_log_rotate_days:-}
${homeassistant_safe_mode:="NO"}
${homeassistant_debug:="NO"}
${homeassistant_skip_pip:="NO"}
${homeassistant_verbose:="NO"}
${homeassistant_color_log:="YES"}

${homeassistant_cpath:-}
${homeassistant_library_path:-}
${homeassistant_path:-}
```

Cosmetic Only (used by status_cmd)
```bash
${homeassistant_secure:="NO"}
${homeassistant_port:-"8123"}
```
