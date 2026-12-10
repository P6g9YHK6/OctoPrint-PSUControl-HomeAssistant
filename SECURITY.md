# Security policy

## Supported versions

Only the latest release gets fixes. Update before reporting.

## Reporting a vulnerability

Please don't open a public issue. Use **Report a vulnerability** on the [Security tab](https://github.com/P6g9YHK6/OctoPrint-PSUControl-HomeAssistant/security/advisories/new) instead, so it stays private until a fix is out.

Include the plugin, OctoPrint and PSU Control versions, and steps to reproduce. I'll reply within a few days.

## Scope

Things that matter most:

- The Home Assistant access token: leaking it to non-admin OctoPrint users, the logs or the browser
- The plugin's API endpoints (missing permission checks, SSRF through the Home Assistant URL)
- Anything that switches the printer's power without the user asking, or reports it off while it is on

Out of scope: the *Verify certificate* option being off (that's the user's choice for self-signed setups), and bugs in OctoPrint, PSU Control or Home Assistant themselves (report those upstream).
