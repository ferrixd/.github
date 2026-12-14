# Security Policy

This policy covers every repository of the ferrixd organization that does not
ship its own `SECURITY.md`. The server's own policy, with its scope and
supported versions, is in
[ferrixd/SECURITY.md](https://github.com/ferrixd/ferrixd/blob/main/SECURITY.md).

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Report it privately through GitHub's private vulnerability reporting in the
affected repository (Security → Report a vulnerability):

- [ferrixd](https://github.com/ferrixd/ferrixd/security/advisories/new)
- [ferrixd-plugin-sdk](https://github.com/ferrixd/ferrixd-plugin-sdk/security/advisories/new)
- [ferrixd-plugins](https://github.com/ferrixd/ferrixd-plugins/security/advisories/new)

Include the affected version, what an attacker can achieve and what access
they need, and a reproduction.

You will get an acknowledgement within **72 hours** and an assessment within
**7 days**. Fixes ship as a patch release with an advisory crediting you,
unless you prefer otherwise.

## Plugins and SDKs

Plugins run inside ferrixd's WASM sandbox (fuel, memory cap, capability
grants). A plugin or SDK that escapes those limits, or gets a capability it
was not granted, is a ferrixd vulnerability: report it to
[ferrixd](https://github.com/ferrixd/ferrixd/security/advisories/new).
