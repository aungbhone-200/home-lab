# home-lab
Self-hosted home lab on Raspberry Pi 5

# 🏠 Home Lab — Raspberry Pi 5

Personal home lab built on Raspberry Pi 5 8GB for learning networking, cybersecurity, and DevOps.

## 🖥️ Hardware
- Raspberry Pi 5 8GB + 256GB NVMe SSD
- GL-iNet AR300M Router (repeater mode)
- TP-Link TL-SG108E Managed Switch (coming soon)
- ALFA AWUS1900 WiFi Adapter

## 🐳 Self-Hosted Services

| Service | Purpose | Access |
|---------|---------|--------|
| Nginx | Portfolio website | [aungbhone.co.uk](https://aungbhone.co.uk) |
| Grafana | System monitoring | [grafana.aungbhone.co.uk](https://grafana.aungbhone.co.uk) |
| Prometheus | Metrics collection | Internal |
| Pi-hole | Network-wide ad blocking | Internal |
| Uptime Kuma | Service monitoring | Internal |
| DVWA | Penetration testing practice | Internal |

## 🔒 Security
- Cloudflare Tunnel — no open ports
- UFW Firewall — restricted access
- Fail2ban — brute force protection
- SSL/TLS — via Cloudflare

## 🌐 Networking
- Custom DNS via Pi-hole
- Cloudflare upstream DNS
- VLAN segmentation (in progress)
- Inter-VLAN routing (in progress)

## 💻 OS & Stack
- Ubuntu 26.04 LTS
- Docker
- Linux Kernel 7.0.0

## 📚 Skills Practiced
- Docker container management
- Linux server administration
- Network security and firewall rules
- DNS management
- Monitoring and observability
- Web application penetration testing
- Cloudflare Zero Trust networking
