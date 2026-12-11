# Security

lidawake runs as your user, takes a logind inhibitor over D-Bus and never needs root at runtime. The installers use `sudo` only for `apt`.

## Reporting a vulnerability

Please report privately through GitHub: **Security** tab -> **Report a vulnerability**. Don't open a public issue for security problems.

Include what you found, how to reproduce it and the version (`apt-cache policy lidawake`, or the commit you installed from).

## Supported versions

Only the latest release gets fixes.
