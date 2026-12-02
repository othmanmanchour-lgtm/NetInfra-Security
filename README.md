
# Conception et Sécurisation d’une Infrastructure Réseau Multi-Sites Haute Disponibilité
Réalisé par : Othman Manshour


<img width="1225" height="662" alt="cover" src="https://github.com/user-attachments/assets/d174cb63-13ae-4da8-bae4-b2f48ac50eae" />


## Architecture & Technologies
- **Segmentation & Haute Disponibilité :** Multi-VLAN (IEEE 802.1Q), Routage Inter-VLAN (SVI), EtherChannel, STP, HSRP (`DSW1` / `DSW2`).
- **Routage Dynamique :** OSPF multi-zones & RIPv2.
- **Infrastructure Wi-Fi :** Contrôleur sans-fil centralisé Cisco WLC (LWAPP) avec sécurisation WLAN.
- **Sécurité LAN (Couche 2) :** Port-Security, DHCP Snooping, Dynamic ARP Inspection (DAI), mitigation des attaques STP et VLAN.
- **Sécurité Périmétrique & Isolation :** Firewall Cisco ASA (`ISA0`), NAT/PAT, et ACLs étendues (isolation complète du Lab R&D `VLAN 100`).
  
<img width="1897" height="872" alt="Logical" src="https://github.com/user-attachments/assets/652ce4bc-08f6-4cd7-bc91-ba80aac73e3b" />

<img width="1902" height="945" alt="Physical" src="https://github.com/user-attachments/assets/babc3c59-d0bf-4afd-b581-646afba232c6" />


## Structure du Dépôt
- `/topology` : Fichier Cisco Packet Tracer (`.pkt`) et schéma réseau.
- `/configs` : Configurations complètes des routeurs, commutateurs L2/L3 et pare-feu.



