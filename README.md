## smith

BSc Computer Science,I build networking tools.

### Tools

Small command-line checkers for home and small-office networks. Each one has tests, a sample
to try, and a ready-to-run download on its Releases page.

| Tool | What it checks | Language |
| --- | --- | --- |
| [sshdlint](https://github.com/subnetsmith/sshdlint) | an `sshd_config`: root login, passwords, weak ciphers, lines sshd silently ignores | Rust |
| [wglint](https://github.com/subnetsmith/wglint) | WireGuard configs: clashing AllowedIPs, bad keys, readable private keys | Rust |
| [arpdrift](https://github.com/subnetsmith/arpdrift) | two saved ARP tables: router MAC changed, one MAC answering for several IPs | Rust |
| [nginxlint](https://github.com/subnetsmith/nginxlint) | an nginx config: alias path traversal, old TLS, weak ciphers, dropped security headers | Java |
| [sshfails](https://github.com/subnetsmith/sshfails) | an SSH auth log: brute-force bursts, and logins that came after many failures | Java |

### Also

- [cardputer-nearby](https://github.com/subnetsmith/cardputer-nearby): beeps when another
  CardputerZero is close, using anonymous BLE beacons.
- Open source: a fix for fail2ban's slow jail shutdown
  ([fail2ban#4289](https://github.com/fail2ban/fail2ban/pull/4289), open).

