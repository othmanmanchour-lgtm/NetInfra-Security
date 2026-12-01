
# Conception et Sécurisation d’une Infrastructure Réseau Multi-Sites Haute Disponibilité

Réalisé par : Othman Manshour

## Architecture & Technologies
- **Segmentation & Haute Disponibilité :** Multi-VLAN (IEEE 802.1Q), Routage Inter-VLAN (SVI), EtherChannel, STP, HSRP (`DSW1` / `DSW2`).
- **Routage Dynamique :** OSPF multi-zones & RIPv2.
- **Infrastructure Wi-Fi :** Contrôleur sans-fil centralisé Cisco WLC (LWAPP) avec sécurisation WLAN.
- **Sécurité LAN (Couche 2) :** Port-Security, DHCP Snooping, Dynamic ARP Inspection (DAI), mitigation des attaques STP et VLAN.
- **Sécurité Périmétrique & Isolation :** Firewall Cisco ASA (`ISA0`), NAT/PAT, et ACLs étendues (isolation complète du Lab R&D `VLAN 100`).

## Structure du Dépôt
- `/topology` : Fichier Cisco Packet Tracer (`.pkt`) et schéma réseau.
- `/configs` : Configurations complètes des routeurs, commutateurs L2/L3 et pare-feu.
