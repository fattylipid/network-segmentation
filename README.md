# Home Network Segmentation

Home network segmentation using VLANs and stateful firewall rules to isolate management, trusted, untrusted, and guest devices.

## Network Topology
- OPNsense firewall/router running on Protectli Vault
- TP-Link managed switch (802.1Q)
- Four VLAN-backed SSIDs
- Centralized DNS via Unbound

## VLAN Design
| VLAN | Purpose | Subnet |
|----|--------|--------|
| 10 | mgmt | 192.168.10.0/24 |
| 20 | gaming | 192.168.20.0/24 |
| 30 | IoT | 192.168.30.0/24 |
| 40 | guest | 192.168.40.0/24 |