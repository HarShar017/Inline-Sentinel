# Inline Sentinel

Inline Sentinel is an experimental, Linux-based gateway prototype for observing connected devices and applying DNS blocklist rules. It combines a Wi-Fi access point, DHCP, CoreDNS, lightweight device fingerprinting, and a small local dashboard.

> **Prototype status:** The current code provides network setup, DNS forwarding and blocklist handling, device identification, and read-only dashboard views. Behavior learning, per-device policy generation, anomaly detection, and automated user approvals described in [`context.md`](context.md) are design goals, not implemented features. DNS control currently depends on clients using the DNS server advertised by DHCP; hardcoded or encrypted DNS is not intercepted.

## How it works

```mermaid
flowchart TD
    A[Device joins Inline Sentinel Wi-Fi] --> B[Hostapd provides the access point]
    B --> C[Dnsmasq assigns an address and gateway DNS]
    C --> D[Device sends DNS query to gateway]
    D --> E{CoreDNS blocklist match?}
    E -- Yes --> F[Return configured sinkhole address]
    E -- No --> G[Forward query to upstream DNS]
    C --> H[Lease scanner reads device details]
    H --> I[Vendor lookup and hostname-based classification]
    I --> J[Save device registry and fingerprinting CSV]
    G --> K[Dashboard displays DNS logs and device list]
    F --> K
    J --> K
```

<details>
<summary>Explore the flow</summary>

1. **Connect:** Hostapd advertises the configured Wi-Fi network. Dnsmasq provides DHCP leases and tells clients to use the gateway for DNS.
2. **Resolve:** CoreDNS checks `files/blocklist.txt`. Matching domains receive their configured address; other queries are forwarded to `8.8.8.8` or `1.1.1.1`.
3. **Identify:** The scanner reads dnsmasq leases, looks up the MAC vendor using the MAC Vendors API with a local OUI fallback, and classifies devices using vendor and hostname hints.
4. **Inspect:** The local dashboard shows recent CoreDNS log lines, the discovered-device list, and entries derived from the static blocklist.

</details>

## Requirements

- Linux host with a Wi-Fi adapter capable of access-point mode and a separate upstream network interface.
- Python 3 and the `requests` package.
- `hostapd`, `dnsmasq`, `iptables`, `iw`, `rfkill`, `nmcli`, and `ss` (usually provided by `iproute2`).
- Permission to run the network and service commands through `sudo`.

The repository includes a CoreDNS binary at `bin/coredns`. Check that it is compatible with your system architecture before deployment.

## Configure

1. Clone the repository and install the Python dependency:

   ```bash
   git clone https://github.com/HarShar017/Inline-Sentinel.git
   cd Inline-Sentinel
   python3 -m pip install -r requirements.txt
   ```

2. Edit `files/main.conf` for your host's interfaces and gateway address:

   ```ini
   WIFI_IFACE="wlan0"
   TETHER_IFACE="usb0"
   GATEWAY_IP="192.168.0.1"
   SUBNET_MASK="24"
   ```

   `WIFI_IFACE` is the access-point interface; `TETHER_IFACE` is the upstream interface. The DHCP range is currently hard-coded in `core/services.py` as `192.168.0.2`–`192.168.0.254/24`; update it there if you change the gateway subnet.

3. Edit `files/hostapd.conf` for your adapter, regulatory country, channel, and Wi-Fi network name. Set a strong, unique `wpa_passphrase` before starting; the checked-in configuration leaves it blank.

4. Review `files/blocklist.txt` and `files/Corefile`. The blocklist maps domains to addresses, and non-blocked DNS queries are forwarded to the upstream resolvers listed in the Corefile.

## Run

Start with elevated command permission available to the current user. The program invokes `sudo` for network setup and managed services:

```bash
sudo -v
python3 main.py
```

When startup completes, connect a test device to the configured access point. Open `http://<GATEWAY_IP>/` from a device that can reach the gateway to view the dashboard. Stop the program with **Ctrl+C**; it attempts to stop its services and restore NetworkManager control of the Wi-Fi interface.

## What is currently available

- Access-point and NAT setup using the configured interfaces.
- DHCP with the gateway advertised as the DNS server.
- CoreDNS forwarding and static blocklist responses.
- Device discovery from dnsmasq leases, with vendor lookup and basic hostname/vendor classification.
- JSON device registry at `data/devices.json` and a generated `logs/fingerprinting.csv`.
- Dashboard at the web server root, with recent DNS logs, discovered devices, and blocklist-derived entries.

The dashboard's configuration form is currently a mockup: submitting it only logs the entered values in the browser and does not change gateway configuration. The blocked-domain view is derived from the static blocklist, not a record of actual block events.

## Important limitations and safety

- This is a prototype; test it on a dedicated Linux device and a non-critical network.
- Startup changes interface state, enables IPv4 forwarding, and manages firewall rules. The service manager also stops existing processes named `hostapd` and `dnsmasq`, and matching CoreDNS and web-server processes.
- Only traffic from clients that use the advertised DNS server is handled by CoreDNS. The `GodModeDNSRedirect` helper exists in the codebase but is not invoked by `main.py`; hardcoded DNS resolvers are therefore not redirected by the current startup flow. DoH/DoT and other encrypted DNS are not controlled.
- The dashboard server listens on port 80 on all interfaces and has no authentication. Restrict access to a trusted network; do not expose it to the public internet.
- MAC vendor lookups may contact `api.macvendors.com`. Non-blocklisted DNS queries are forwarded to the public resolvers configured in `files/Corefile`.
- Device classifications are heuristic and should not be treated as verified identities or security decisions.

## Project layout

| Path | Purpose |
| --- | --- |
| `main.py` | Starts network setup and managed services |
| `core/` | Configuration, network setup, and service lifecycle |
| `fingerprinting/` | Lease scanning, vendor lookup, classification, and device registry |
| `files/` | Runtime configuration, CoreDNS configuration, and blocklist |
| `webserver/` | Local dashboard and its HTTP server |
| `logs/` | Runtime logs and generated fingerprinting CSV |
| `context.md` | Broader project goals and future design |

## Author

**HarShar017**
