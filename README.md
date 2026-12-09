<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="subnetsmith: small checkers for home and small-office networks" src="assets/banner-light.svg">
</picture>

## smith

BSc Computer Science, I build networking tools.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

### Tools

Small command-line checkers for home and small-office networks. Each one has tests, a sample
to try, and a ready-to-run download on its Releases page.

| Tool | What it checks | Language | Tests | Download |
| --- | --- | --- | --- | --- |
| **[sshdlint](https://github.com/subnetsmith/sshdlint)** | an `sshd_config`: root login, passwords, weak ciphers, lines sshd silently ignores | Rust | [![tests](https://github.com/subnetsmith/sshdlint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/sshdlint/actions/workflows/ci.yml) | [latest](https://github.com/subnetsmith/sshdlint/releases/latest) |
| **[wglint](https://github.com/subnetsmith/wglint)** | WireGuard configs: clashing AllowedIPs, bad keys, readable private keys | Rust | [![tests](https://github.com/subnetsmith/wglint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/wglint/actions/workflows/ci.yml) | [latest](https://github.com/subnetsmith/wglint/releases/latest) |
| **[arpdrift](https://github.com/subnetsmith/arpdrift)** | two saved ARP tables: router MAC changed, one MAC answering for several IPs | Rust | [![tests](https://github.com/subnetsmith/arpdrift/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/arpdrift/actions/workflows/ci.yml) | [latest](https://github.com/subnetsmith/arpdrift/releases/latest) |
| **[nginxlint](https://github.com/subnetsmith/nginxlint)** | an nginx config: alias path traversal, old TLS, weak ciphers, dropped security headers | Java | [![tests](https://github.com/subnetsmith/nginxlint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/nginxlint/actions/workflows/ci.yml) | [latest](https://github.com/subnetsmith/nginxlint/releases/latest) |
| **[sshfails](https://github.com/subnetsmith/sshfails)** | an SSH auth log: brute-force bursts, and logins that came after many failures | Java | [![tests](https://github.com/subnetsmith/sshfails/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/sshfails/actions/workflows/ci.yml) | [latest](https://github.com/subnetsmith/sshfails/releases/latest) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/subnetsmith/sshdlint/raw/main/docs/demo-dark.svg">
  <img alt="Terminal: sshdlint run on its risky sample config, listing 9 findings" src="https://github.com/subnetsmith/sshdlint/raw/main/docs/demo-light.svg">
</picture>

<sub>A real run of sshdlint on its sample config. Each tool's README shows its own.</sub>

### How they're built

- **No dependencies.** The Rust tools use only the standard library. The Java tools need only Java 17 or newer.
- **Tested on every push** with GitHub Actions. The badges above are live.
- **Ready to run.** The Rust tools have downloads for Windows, Linux and macOS. The Java tools are a single `.jar`.

### Also

- **[cardputer-nearby](https://github.com/subnetsmith/cardputer-nearby)**: beeps when another
  CardputerZero is close, using anonymous BLE beacons.
- **[bryce-classic](https://github.com/subnetsmith/bryce-classic)**: runs Bryce 3D and Bryce 4, the 1990s 3D landscape
  programs, on Windows 10/11 from your own disc. One-step installer and a full-screen scaler, no VM.
- **Open source**: a fix for fail2ban's slow jail shutdown
  ([fail2ban#4289](https://github.com/fail2ban/fail2ban/pull/4289), open).
