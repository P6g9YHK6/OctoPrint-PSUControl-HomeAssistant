# OctoPrint PSU Control - Home Assistant

[![CI](https://github.com/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant/actions/workflows/ci.yml/badge.svg)](https://github.com/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant)](https://github.com/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant/releases/latest)
[![License](https://img.shields.io/github/license/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant)](LICENSE)

Adds Home Assistant support to [OctoPrint-PSUControl](https://github.com/kantlivelong/OctoPrint-PSUControl) as a sub-plugin.

> [!NOTE]
> This is a maintained fork of [edekeijzer/OctoPrint-PSUControl-HomeAssistant](https://github.com/edekeijzer/OctoPrint-PSUControl-HomeAssistant), which is no longer maintained upstream.

<img width="707" height="909" alt="image" src="https://github.com/user-attachments/assets/8bfdf8d7-2532-4435-ba4c-e08439578e9d" />

## Install
- In OctoPrint, open Settings > Plugin Manager > Get More, and install from this URL:
  `https://github.com/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant/archive/main.zip`
  (The plugin repository entry still points at the unmaintained upstream.)
- Configure this plugin
- Select this plugin as Switching *and* Sensing method in [PSU Control](https://github.com/kantlivelong/OctoPrint-PSUControl)

## Configuration
* Enter the URL of your Home Assistant Installation
* Click "Create a Token"
* Click *Create Token* on your Home Assistant page, give the token a name (suggestion: OctoPrint PSUControl) and click *OK*
* Copy the token and paste it into the *Access token* field in the plugin settings
* At *Entity ID* select the ID of the Home Assistant entity you want to control (for example: *switch.my_smart_outlet*)
* If your HA installation is running HTTPS with a self-signed certificate, uncheck the *Verify certificate* option
* Use WebSocket for live updates: subscribes to the entity's state over a persistent WebSocket connection instead of polling REST on every sense interval, and automatically falls back to REST if the connection drops. Requires the `websocket-client` Python package (installed automatically as a dependency).
* Return last known state if Home Assistant is unreachable: when a REST request fails, return the last confirmed state instead of reporting the PSU as off.

## Development

CI runs ruff, `node --check` on the settings script, a `python -m build` of the package, and actionlint. Locally:

```bash
pip install ruff build
ruff check --isolated --select E4,E7,E9,F .
python -m build
```

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, and [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## Support
Please check your logs first. If they do not explain your issue, open an issue in GitHub. Please set *octoprint.plugins.psucontrol* and *octoprint.plugins.psucontrol_homeassistant* to **DEBUG** and include the relevant logs. Feature requests are welcome as well.

## License

[AGPL-3.0-or-later](LICENSE), same as upstream.
