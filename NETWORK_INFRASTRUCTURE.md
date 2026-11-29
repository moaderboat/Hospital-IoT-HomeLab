# Home Network and Hospital Lab Network

**Last updated:** 2026-11-29
**Status:** Current. This is the single source of truth for the network.

This file replaces the February 2026 version of `NETWORK_INFRASTRUCTURE.md`
and the network parts of `Network_Topology_Diagrams.md` (section 1),
`FIREWALL_SETUP_SESSION_NOTES.md`, `SURICATA_PORT_MIRRORING_SETUP.md`,
`BALLOON_DEMO_NETWORK_CONFIG.md` and the `NETWORK_SETUP_PROGRESS*` files.
Where those disagree with this file, this file wins.

Sources: UniFi port screenshots from 2026-11-09 (`Queen_City_Con/backups/2026-11-09_1416/unifi/`),
`Queen_City_Con/CON_FIELD_GUIDE.md` (UDM-SE ports confirmed 2026-11-06),
`Queen_City_Con/CONFERENCE_REFRESHER.md`, and hardware David confirmed on 2026-11-28.

> **No secrets in this file.** The repo is public. Passwords, Wi-Fi keys, API keys
> and the public IP live only in `Queen_City_Con/CON_CREDENTIALS.md` (git-ignored).
> Never commit `.unifi` controller backups or TrueNAS `.tar` config backups.

Items marked **[confirm]** are still open questions; see the last section.

---

## 1. The big picture

There are two separate UniFi networks, one behind the other:

1. **Home network** (`192.168.1.0/24`): the house internet, Wi-Fi and personal devices.
2. **Hospital lab network**: its own UniFi gateway (UDM-SE) whose WAN port is
   plugged into the home network. Everything in the lab sits behind that gateway
   on VLAN 30, VLAN 2 and the Default management network.

```
Internet
   │
ISP modem / ONT  [confirm]
   │
Home gateway: UniFi Dream Machine Pro Max  [confirm: replaced the Dream Router 7]
   │   home LAN 192.168.1.0/24, gateway 192.168.1.1
   │
Home switch: UniFi Switch Pro HD  [confirm]
   ├── Main PC (desktop) ............ 192.168.1.200
   ├── other home devices ........... [confirm]
   └── Lab UDM-SE WAN1 (port 9) ...... 192.168.1.24 (DHCP reservation on the home gateway)
          │
   Lab gateway: UniFi Dream Machine SE (UDM-SE)
          ├── port 1  Admin laptop (VLAN 30)
          ├── port 3  TrueNAS server NIC eno1 → br0 (host + all VMs)
          ├── port 5  iDRAC 9
          ├── port 7  server eno3 (old IDS capture link, unused)
          ├── port 9  WAN1 "Internet 1" (home network, or the Mock WAN at events)
          ├── port 10 WAN2 "Internet 2" (empty, must stay DHCP)
          └── port 11 SFP+ 10G DAC ─── lab switch port 26 (SFP+)
                                          │
                         Lab switch: UniFi Switch Pro Max 24 PoE
                           Pis, Suricata laptop, U7 Lite AP (table in §4)
```

---

## 2. Home network

| Item | Value |
|------|-------|
| ISP | **[confirm]** |
| Modem / ONT | **[confirm]** (model, bridge mode or not) |
| Gateway | UniFi Dream Machine Pro Max **[confirm]** |
| Switch | UniFi Switch Pro HD **[confirm]** (model variant and where it sits) |
| LAN subnet | 192.168.1.0/24, gateway 192.168.1.1 |
| Home Wi-Fi APs | **[confirm]** |
| Home SSIDs | **[confirm]** (names only, no passwords) |
| Main PC | 192.168.1.200 |
| Lab UDM-SE WAN | 192.168.1.24, fixed by a DHCP reservation for the UDM-SE WAN MAC |

Rules that matter for the lab:

- **Never type 192.168.1.1 into a UDM-SE WAN field.** That address is the home gateway.
- **UDM-SE WAN2 must stay on DHCP.** On 2026-11-06 WAN2 had a leftover 192.168.1.x
  static config that overlapped the home LAN, so WAN1 rejected every address it was
  offered and the lab dropped off the home network.
- **Reaching the lab from the main PC** used temporary routes on the PC to
  10.30.0.0/24, 192.168.0.0/24 and 192.168.50.0/24 via 192.168.1.24, plus the UDM-SE
  firewall rule `TEMP - laptop to lab`. That rule opens the lab to the home network,
  so keep it **disabled** unless you need it. The PC routes are removed with
  `route delete 10.30.0.0`, `route delete 192.168.0.0`, `route delete 192.168.50.0`
  (admin PowerShell).

---

## 3. Lab networks (on the UDM-SE)

| Network | VLAN | Subnet | Gateway | DHCP | Purpose |
|---------|------|--------|---------|------|---------|
| Default | 1 (untagged) | 192.168.0.0/24 | 192.168.0.1 | Yes | UniFi device management (lab switch, AP adoption) |
| VLAN30 | 30 | 10.30.0.0/24 | 10.30.0.1 | Yes, 10.30.0.6–254 | Secure hospital network: server, VMs, heart-rate Pis, Secure Pi, admin laptop |
| VLAN2 | 2 | 192.168.50.0/24 | 192.168.50.1 | Yes, 192.168.50.10–254 | Intentionally vulnerable attack lab: Vulnerable Pi, Suricata/attacker laptop |

- DNS for each network is its UDM-SE gateway address.
- **NTP:** chrony on the MQTT VM (10.30.0.51) serves time to both VLANs
  (`local stratum 10`), so the lab keeps correct time with no internet.
  All VMs use TrueNAS VM "Time = UTC" (fixed 2026-11-12).
- Unused planned VLANs 10, 20 and 40 should be deleted from the UDM-SE if they still exist **[confirm]**.

### Firewall rules (UDM-SE)

| Rule | Action | Source → destination | Notes |
|------|--------|----------------------|-------|
| `ALLOW_VULNERABLE_PI_TO_MQTT` | Allow | 192.168.50.100 → 10.30.0.51 TCP 1883 | Priority 19998, must be below 20001 |
| `ALLOW_SURICATA_TO_ELASTICSEARCH` | Allow | 192.168.50.191 → 10.30.0.60 TCP 9200 | Priority 19999 |
| `ALLOW_VLAN2_TO_NTP` | Allow | VLAN2 → 10.30.0.51 UDP 123 | Lets VLAN 2 devices sync time |
| `ALLOW_VLAN30_TO_VLAN2` | Allow | VLAN30 → VLAN2 | Admin access into the attack lab |
| `BLOCK_VLAN2_TO_VLAN30` | Drop, logged | VLAN2 → VLAN30 (new connections) | Stops lateral movement. Priority 20001 |
| `BLOCK_VLAN2_TO_GATEWAY` | Drop, logged | VLAN2 → the UDM-SE itself | Protects the gateway |
| `TEMP - laptop to lab` | Allow | Home network → lab | Keep **disabled** (see §2) |

**Important quirk:** the UDM-SE only routes between VLANs when a WAN port has link.
At an event with no internet, plug WAN1 into a standalone dumb switch with nothing
else on it (the **Mock WAN**). Without it, VLAN 2 ↔ VLAN 30 traffic fails.

---

## 4. Lab port maps

### UDM-SE (confirmed 2026-11-06 and 2026-11-09)

| Port | Device | Native network | Notes |
|------|--------|----------------|-------|
| 1 | Admin laptop (built-in Ethernet) | VLAN30 | DHCP gives 10.30.0.122 |
| 3 | TrueNAS server `eno1` → `br0` | VLAN30 | Host 10.30.0.44 and **every VM**. No VMs without this cable |
| 5 | iDRAC 9 | VLAN30 | 10.30.0.45 |
| 7 | Server `eno3` | — | Old capture link for the retired `suricata_ids` VM. Unused, optional |
| 9 | WAN1 "Internet 1" | WAN | Home network (192.168.1.24) or the Mock WAN |
| 10 | WAN2 "Internet 2" | WAN | Nothing connected. Keep on DHCP |
| 11 (SFP+) | Lab switch uplink, 10G DAC | Default, tagged Allow All | Must match switch port 26 |

### Lab switch: USW Pro Max 24 PoE (from the 2026-11-09 screenshot)

| Port | Device | Native VLAN | PoE | Address |
|------|--------|-------------|-----|---------|
| 6 | Suricata laptop, management dongle (…53:e0) | VLAN2 | Off | 192.168.50.191 |
| 7 | Suricata laptop, mirror dongle (…43:70) | None | — | No IP. **Mirror destination of port 15** |
| 9 | Pi #1 | VLAN30 | PoE++ | 10.30.0.20 |
| 10 | Pi #2 | VLAN30 | PoE++ | 10.30.0.21 |
| 11 | Pi #3 | VLAN30 | PoE++ | 10.30.0.22 |
| 12 | Pi #4 | VLAN30 | PoE++ | 10.30.0.23 |
| 13 | Pi #5 | VLAN30 | Off (USB-C power) | 10.30.0.24 per docs; UniFi showed 10.30.0.15 **[confirm]** |
| 14 | Secure Pi `balloon-secure` | VLAN30 | Off (USB-C power) | 10.30.0.25 |
| 15 | Vulnerable Pi `balloon-vulnerable` | VLAN2 | Off (USB-C power) | 192.168.50.100 (static). **Mirror source** |
| 17 | U7 Lite Wi-Fi AP (port name still says "Us Pro Wi-Fi AP") | VLAN30 | PoE++ | 10.30.0.246, 2.5 GbE |
| 23 | Main laptop (spare drop) | Default | PoE++ | Usually disconnected |
| 26 (SFP+) | Uplink to UDM-SE port 11 | Default, tagged Allow All | — | 10 GbE |
| 1–5, 8, 16, 18–22, 24, 25 | Unused | Default | | |

- The switch management address is **192.168.0.130 by DHCP** on the Default network.
  **Never give it a static IP.** Static addresses stranded it twice
  (192.168.1.20, then 10.30.0.10).
- If VMs ping but Pis don't (or the reverse), the uplink native networks don't
  match. Both ends must be Native **Default**, Tagged **Allow All**.
- Suricata listens on the mirror dongle. If the two dongles are swapped it watches
  the wrong link. The dongle with the IP must be …53:e0.

---

## 5. Lab address plan

### VLAN30 (10.30.0.0/24)

| Range / address | Device |
|-----------------|--------|
| 10.30.0.1 | UDM-SE gateway |
| 10.30.0.20–24 | Heart-rate Pis #1–#5 |
| 10.30.0.25 | Secure Pi (balloon demo) |
| 10.30.0.30 | Admin laptop USB dongle (static, spare) |
| 10.30.0.44 | TrueNAS SCALE on the Dell PowerEdge R740XD2 |
| 10.30.0.45 | iDRAC 9 |
| 10.30.0.50 | PostgreSQL 16 (5432, SSL required) |
| 10.30.0.51 | MQTT Mosquitto (1883, auth) + NTP (chrony) |
| 10.30.0.52 | Node-RED (1880, dashboard `/ui`) |
| 10.30.0.53 | Grafana (3000) |
| 10.30.0.54 | Mirth Connect (8443 admin, channel on 8081) |
| 10.30.0.55 | Wazuh SIEM (443) |
| 10.30.0.56 | HAPI FHIR (8080 for Mirth, OAuth2 Proxy 4180) |
| 10.30.0.57 | Keycloak (8080, realm `hospital-homelab`) |
| 10.30.0.58 | HashiCorp Vault (8200) |
| 10.30.0.59 | Retired (old Suricata VM) |
| 10.30.0.60 | Elasticsearch (9200, TLS) |
| 10.30.0.122 | Admin laptop (DHCP on UDM-SE port 1) |
| 10.30.0.246 | U7 Lite Wi-Fi AP |

The server runs 10 VMs: .50 through .60, except the retired .59.

### VLAN2 (192.168.50.0/24)

| Address | Device |
|---------|--------|
| 192.168.50.1 | UDM-SE gateway |
| 192.168.50.100 | Vulnerable Pi (static) |
| 192.168.50.191 | Suricata / attacker laptop (management dongle) |

### Default (192.168.0.0/24)

| Address | Device |
|---------|--------|
| 192.168.0.1 | UDM-SE |
| 192.168.0.130 | Lab switch (DHCP) |

---

## 6. Lab Wi-Fi

The lab AP is a **U7 Lite** on switch port 17 (older docs say U6 Pro).
The February 2026 docs listed these SSIDs; which ones still exist is **[confirm]**:

| SSID | Network | Security |
|------|---------|----------|
| Hospital_Admin | VLAN30 | WPA2/WPA3 |
| Hospital_Guest | Guest, isolated | Open |
| Medical-IoT | VLAN2 | WPA2 |

---

## 7. Traffic paths worth knowing

- **Heart-rate data:** Pis → MQTT 10.30.0.51 → Node-RED 10.30.0.52 → PostgreSQL 10.30.0.50
  and Mirth 10.30.0.54 → HAPI FHIR 10.30.0.56; Grafana 10.30.0.53 reads PostgreSQL.
- **IDS:** switch port 15 mirrored to port 7 → Suricata `eve.json` → Filebeat →
  Elasticsearch 10.30.0.60 → Grafana IDS dashboard.
- **Cross-VLAN exceptions:** only the three allow rules in §3 let VLAN 2 reach VLAN 30.

---

## 8. Open questions [confirm]

1. Is the **UDM Pro Max + Switch Pro HD** the *home* gear that replaced the Dream Router 7,
   with the lab still on the UDM-SE + USW Pro Max 24 PoE? Or did they replace the lab gear?
2. ISP, plan speed, and the modem/ONT model (and whether it's in bridge mode).
3. Home Wi-Fi: AP models and SSID names.
4. Other home devices worth listing (NAS, printer, TVs, cameras, game consoles).
5. Is the home LAN still 192.168.1.0/24, and does the UDM-SE WAN still get 192.168.1.24?
6. Pi #5: 10.30.0.24 (docs) or 10.30.0.15 (UniFi on 2026-11-09)?
7. Which lab SSIDs still exist on the U7 Lite?
8. Are VLANs 10/20/40 deleted, and is `TEMP - laptop to lab` disabled?
