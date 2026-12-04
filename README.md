## smith

BSc Computer Science (Year 1), Swansea University. I build defensive security tools for home
networks, and run the network I test them on. Open to summer 2027 internships in security or
networking.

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
- **Homelab:** a Raspberry Pi 4 gateway (nftables, NAT, Pi-hole DNS and DHCP, two access
  points) with rollback-safe firewall changes, plus a rack running self-hosted GitLab,
  Nextcloud and Jellyfin.
