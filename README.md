<p align="center">
  <img src="assets/hero.svg" alt="skManux: networking · cybersecurity · homelab. Ubiquiti & MikroTik enthusiast from Italy." width="100%">
</p>

<p align="center">
  <a href="https://skmanux.dev"><img alt="skmanux.dev" src="https://img.shields.io/badge/skmanux.dev-1a1b27?style=for-the-badge&logo=googlechrome&logoColor=7aa2f7"></a>
  <img alt="status: open to work" src="https://img.shields.io/badge/status-open%20to%20work-9ece6a?style=for-the-badge&labelColor=1a1b27">
  <a href="https://github.com/skManux?tab=followers"><img alt="followers" src="https://img.shields.io/github/followers/skManux?style=for-the-badge&logo=github&logoColor=c0caf5&label=followers&labelColor=1a1b27&color=7aa2f7"></a>
</p>

<br>

## `ether1` &nbsp;about

```ini
[skManux@homelab] > /system identity export
/system identity
set name=skManux
/system note
set note="networking & cybersecurity nerd from Italy. ubiquiti + mikrotik at home, \
    and a homelab that gets a little better every day."
/interface list member
add interface=orizon-controls list=WORK comment="developer · home & building automation"
add interface=eraroleplay list=COMMUNITY comment="developer · FiveM roleplay server"
add interface=electronics-it list=SCHOOL comment="student"
```

## `ether2` &nbsp;the lab

<p align="center">
  <img src="assets/homelab.svg" alt="Homelab map: internet and Cloudflare, a MikroTik edge router with WireGuard tunnels, a UniFi core switch, UniFi wireless, Proxmox compute and a lab bench." width="100%">
</p>

Ubiquiti for switching and Wi-Fi, MikroTik at the edge, Proxmox for anything that needs a CPU.
It has been re-cabled, re-addressed and re-VLAN'd more times than I'd like to admit, and it's never finished.

## `ether3` &nbsp;rules I live by

```ini
[skManux@homelab] > /ip firewall filter export
/ip firewall filter
add chain=input action=accept connection-state=established,related comment="trust is earned"
add chain=input action=drop connection-state=invalid comment="malformed? dropped."
add chain=forward action=drop src-address-list=iot comment="IoT stays in its VLAN"
add chain=input action=accept in-interface=wg0 comment="come in through the tunnel"
add chain=input action=log log-prefix="curious" comment="log everything. read the logs."
add chain=input action=drop comment="default deny. no exceptions."
```

## `ether4` &nbsp;stack

| vlan | members |
|---|---|
| `network` | ![MikroTik](https://img.shields.io/badge/MikroTik_RouterOS-1a1b27?style=flat-square&logo=mikrotik&logoColor=7aa2f7) ![Ubiquiti](https://img.shields.io/badge/Ubiquiti_UniFi-1a1b27?style=flat-square&logo=ubiquiti&logoColor=7aa2f7) ![WireGuard](https://img.shields.io/badge/WireGuard-1a1b27?style=flat-square&logo=wireguard&logoColor=7aa2f7) ![Cloudflare](https://img.shields.io/badge/Cloudflare-1a1b27?style=flat-square&logo=cloudflare&logoColor=7aa2f7) |
| `homelab` | ![Proxmox](https://img.shields.io/badge/Proxmox_VE-1a1b27?style=flat-square&logo=proxmox&logoColor=9ece6a) ![LXC](https://img.shields.io/badge/LXC-1a1b27?style=flat-square&logo=linuxcontainers&logoColor=9ece6a) ![Docker](https://img.shields.io/badge/Docker-1a1b27?style=flat-square&logo=docker&logoColor=9ece6a) ![Pterodactyl](https://img.shields.io/badge/Pterodactyl-1a1b27?style=flat-square&logo=pterodactyl&logoColor=9ece6a) ![Nginx](https://img.shields.io/badge/Nginx-1a1b27?style=flat-square&logo=nginx&logoColor=9ece6a) |
| `security` | ![iptables](https://img.shields.io/badge/iptables-1a1b27?style=flat-square) ![UFW](https://img.shields.io/badge/UFW-1a1b27?style=flat-square) ![Cloudflare WAF](https://img.shields.io/badge/Cloudflare_WAF-1a1b27?style=flat-square&logo=cloudflare&logoColor=f7768e) ![router hacking](https://img.shields.io/badge/router_hacking-1a1b27?style=flat-square) |
| `systems` | ![Debian](https://img.shields.io/badge/Debian-1a1b27?style=flat-square&logo=debian&logoColor=c0caf5) ![Arch Linux](https://img.shields.io/badge/Arch_Linux_(btw)-1a1b27?style=flat-square&logo=archlinux&logoColor=c0caf5) ![Windows Server](https://img.shields.io/badge/Windows_Server-1a1b27?style=flat-square) |
| `code` | ![Java](https://img.shields.io/badge/Java-1a1b27?style=flat-square&logo=openjdk&logoColor=bb9af7) ![C#](https://img.shields.io/badge/C%23-1a1b27?style=flat-square&logo=dotnet&logoColor=bb9af7) ![TypeScript](https://img.shields.io/badge/TypeScript-1a1b27?style=flat-square&logo=typescript&logoColor=bb9af7) ![Lua](https://img.shields.io/badge/Lua-1a1b27?style=flat-square&logo=lua&logoColor=bb9af7) ![Python](https://img.shields.io/badge/Python-1a1b27?style=flat-square&logo=python&logoColor=bb9af7) ![Go](https://img.shields.io/badge/Go-1a1b27?style=flat-square&logo=go&logoColor=bb9af7) |
| `automation` | ![KNX](https://img.shields.io/badge/KNX-1a1b27?style=flat-square) ![Crestron](https://img.shields.io/badge/Crestron_SIMPL%23-1a1b27?style=flat-square) ![Niagara 4](https://img.shields.io/badge/Niagara_4-1a1b27?style=flat-square) |
| `data` | ![MySQL](https://img.shields.io/badge/MySQL-1a1b27?style=flat-square&logo=mysql&logoColor=e0af68) ![MongoDB](https://img.shields.io/badge/MongoDB-1a1b27?style=flat-square&logo=mongodb&logoColor=e0af68) ![SQLite](https://img.shields.io/badge/SQLite-1a1b27?style=flat-square&logo=sqlite&logoColor=e0af68) |

## `ether5` &nbsp;traffic

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=skManux&theme=tokyonight" alt="GitHub contributions" width="100%">
</p>
<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=skManux&hide_border=true&border_radius=14&background=1A1B27&ring=7AA2F7&fire=E0AF68&currStreakLabel=7AA2F7&sideLabels=7DCFFF&dates=565F89&stroke=2A2E42&sideNums=C0CAF5&currStreakNum=C0CAF5" alt="GitHub streak">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=skManux&theme=tokyonight" alt="Top languages by commit">
</p>

<br>

```ini
[skManux@homelab] > /system reboot
Reboot, yes? [y/N]: n
```
