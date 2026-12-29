<div align="center">

<img src="https://raw.githubusercontent.com/ferrixd/ferrixd/main/docs/public/logo.svg" alt="ferrixd — Fe, element 26" width="100">

# ferrixd

**The Ferrous IRC Daemon**: a memory-safe, IRCv3-complete IRC server in Rust,
TLS-first, federated over mutual TLS, extensible with sandboxed WASM plugins.

**[📖 Documentation](https://ferrixd.github.io/ferrixd/)** ·
[Quick Start](https://ferrixd.github.io/ferrixd/guide/quick-start) ·
[Releases](https://github.com/ferrixd/ferrixd/releases)

</div>

## Repositories

| Repository | What it is |
|------------|------------|
| [**ferrixd**](https://github.com/ferrixd/ferrixd) | The server: IRC daemon, S2S federation, web client and admin dashboard, WASM plugin host |
| [**ferrixd-plugin-sdk**](https://github.com/ferrixd/ferrixd-plugin-sdk) | Plugin SDKs for ten WebAssembly languages, a mock host and a conformance suite |
| [**ferrixd-plugins**](https://github.com/ferrixd/ferrixd-plugins) | Ready-made plugins: antiflood, linkguard, greeter, karma, seen, chanbot, raidguard, faq, remind, poll |

## Get started

```bash
curl -fsSL https://raw.githubusercontent.com/ferrixd/ferrixd/main/scripts/install.sh | sh
```

or `docker pull ghcr.io/ferrixd/ferrixd:latest`. See the
[installation guide](https://ferrixd.github.io/ferrixd/guide/installation)
for Windows, releases and building from source.

## Contributing

Bug reports, protocol conformance findings and pull requests are welcome.
Read the [contributing guide](https://github.com/ferrixd/ferrixd/blob/main/CONTRIBUTING.md)
and the [code of conduct](https://github.com/ferrixd/.github/blob/main/CODE_OF_CONDUCT.md).
Security problems go through private reporting, never a public issue: see the
[security policy](https://github.com/ferrixd/.github/blob/main/SECURITY.md).
