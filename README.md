<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Terminal: cat about.txt prints subnetsmith, small command-line checkers for home and small-office networks; ls tools/ lists sshdlint, wglint, arpdrift, nginxlint and sshfails" src="assets/banner-light.svg">
</picture>

## smith

BSc Computer Science, I build networking tools.

</div>

### Tools

Small command-line checkers for home and small-office networks. Point one at a config, a log
or a saved ARP table and it tells you what looks wrong. Each one ships a sample to try.

<table>
<tr>
<td width="50%" valign="top">

**[sshdlint](https://github.com/subnetsmith/sshdlint)** &nbsp;![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

Checks an `sshd_config` for root login, password logins, weak ciphers and lines sshd silently ignores.

[![tests](https://github.com/subnetsmith/sshdlint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/sshdlint/actions/workflows/ci.yml) &nbsp;[Download](https://github.com/subnetsmith/sshdlint/releases/latest)

</td>
<td width="50%" valign="top">

**[wglint](https://github.com/subnetsmith/wglint)** &nbsp;![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

Checks WireGuard configs for clashing AllowedIPs, bad keys and private keys others can read.

[![tests](https://github.com/subnetsmith/wglint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/wglint/actions/workflows/ci.yml) &nbsp;[Download](https://github.com/subnetsmith/wglint/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[nginxlint](https://github.com/subnetsmith/nginxlint)** &nbsp;![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

Checks an nginx config for alias path traversal, old TLS, weak ciphers and dropped security headers.

[![tests](https://github.com/subnetsmith/nginxlint/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/nginxlint/actions/workflows/ci.yml) &nbsp;[Download](https://github.com/subnetsmith/nginxlint/releases/latest)

</td>
<td width="50%" valign="top">

**[arpdrift](https://github.com/subnetsmith/arpdrift)** &nbsp;![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

Compares two saved ARP tables: router MAC changed, one MAC answering for several IPs.

[![tests](https://github.com/subnetsmith/arpdrift/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/arpdrift/actions/workflows/ci.yml) &nbsp;[Download](https://github.com/subnetsmith/arpdrift/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[sshfails](https://github.com/subnetsmith/sshfails)** &nbsp;![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

Reads an SSH auth log: brute-force bursts, and logins that came after many failures.

[![tests](https://github.com/subnetsmith/sshfails/actions/workflows/ci.yml/badge.svg)](https://github.com/subnetsmith/sshfails/actions/workflows/ci.yml) &nbsp;[Download](https://github.com/subnetsmith/sshfails/releases/latest)

</td>
<td width="50%" valign="top">

**How they're built**

- No dependencies: Rust standard library, or Java 17+
- Tested on every push with GitHub Actions
- Downloads for Windows, Linux and macOS, or one `.jar`

</td>
</tr>
</table>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/subnetsmith/sshdlint/raw/main/docs/demo-dark.svg">
  <img alt="Terminal: sshdlint run on its risky sample config, listing 9 findings" src="https://github.com/subnetsmith/sshdlint/raw/main/docs/demo-light.svg">
</picture>

<sub>A real run of sshdlint on its sample. Each tool's README opens with its own.</sub>

</div>

### Homescar

**[homescar](https://github.com/subnetsmith/homescar)** &nbsp;![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

A desktop music player for your own files that you can wear as a limpet, a tape recorder, an old television or twelve
other things. It's cut to its own shape and moves with the music. An early version, for Windows and Linux.

<div align="center">

<a href="https://github.com/subnetsmith/homescar"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/homescar-still.webp">
  <img width="400" alt="Homescar as a limpet shell, glowing orange from inside in time with the music, with its buttons set into the shell and a paper label showing the song" src="assets/homescar.webp">
</picture></a>

<sub>The limpet, one of fifteen players. Click it to see the rest.</sub>

</div>

[![build](https://github.com/subnetsmith/homescar/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/subnetsmith/homescar/actions/workflows/build.yml) &nbsp;[Download](https://github.com/subnetsmith/homescar/releases/latest)

### Also

- **[cardputer-nearby](https://github.com/subnetsmith/cardputer-nearby)**: beeps when another CardputerZero is close, using anonymous BLE beacons.
- **[bryce-classic](https://github.com/subnetsmith/bryce-classic)**: runs Bryce 3D and Bryce 4, the 1990s 3D landscape programs, on Windows 10/11
  from your own disc. One-step installer and a full-screen scaler, no VM.
- **Open source**: a fix for fail2ban's slow jail shutdown
  ([fail2ban#4289](https://github.com/fail2ban/fail2ban/pull/4289), open).
