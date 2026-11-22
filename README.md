## smith

BSc Computer Science (Year 1), Swansea University. I build defensive security tools for home
networks, and run the network I test them on. Open to summer 2027 internships in security or
networking.

**Portfolio:** https://subnetsmith.github.io

### Featured: [iot-posture](https://github.com/subnetsmith/iot-posture)

Finds every device on a home network, audits it for common IoT weaknesses (Telnet, FTP,
plain-HTTP admin pages, anonymous MQTT) with a 0–100 risk score and a plain-English fix, and
learns each device's normal DNS traffic from Pi-hole so it can alert when that changes.
Python, no dependencies, 57 tests.

### Also

- [bleshark-nano](https://github.com/subnetsmith/bleshark-nano): ESP32-C3 firmware with a BLE
  watchlist, evil-twin flagging and a receive-only deauth detector.
- [vuln-lab](https://github.com/subnetsmith/vuln-lab): a deliberately vulnerable Flask app and the
  scanner that finds its bugs.
- **Homelab:** a Raspberry Pi 4 gateway (nftables, NAT, Pi-hole DNS and DHCP, two access
  points) with rollback-safe firewall changes, plus a rack running self-hosted GitLab,
  Nextcloud and Jellyfin.
