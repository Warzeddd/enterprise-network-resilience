# High-Availability & Hardened Campus Network Architecture

Conception, modélisation et recette d'une infrastructure réseau multi-bâtiments hautement disponible, sécurisée et redondante pour un environnement d'entreprise moderne[cite: 3, 5].

---

## 🗺️ Architecture de l'Infrastructure

L'infrastructure s'articule autour de trois bâtiments géographiquement proches, interconnectés via un cœur de réseau redondant et un réseau d'opérateur (WAN) simulé[cite: 3, 4] :
*   **Bâtiment Principal (Core/RED)** : Héberge la couche d'accès utilisateurs, le cœur de réseau (D1/D2) et le serveur DNS local[cite: 4].
*   **Bâtiment Datacenter Ouest (BLUE)** : Héberge le serveur de messagerie d'entreprise (SMTP/POP3)[cite: 3, 4].
*   **Bâtiment Datacenter Est (GREEN)** : Héberge le serveur Web public de l'organisation[cite: 3, 4].

---

## 🛠️ Spécifications Techniques & Mécanismes de Résilience

### 1. Haute Disponibilité (HA) & Redondance de Couche 2/3
*   **HSRP (Hot Standby Router Protocol)** : Implémentation d'une redondance de passerelle par défaut sur les commutateurs de distribution (D1 en actif pour les VLANs de priorité haute, D2 en secours, et inversement) assurant un failover transparent sans perte de session utilisateur[cite: 3, 5].
*   **LACP (Link Aggregation Control Protocol)** : Configuration d'un EtherChannel (Po1) agrégeant 4 liens physiques entre D1 et D2 pour maximiser la bande passante inter-cœur et garantir la tolérance aux pannes physiques de câblage[cite: 3, 4, 5].
*   **Rapid Spanning-Tree (PVST+)** : Ajustement chirurgical des priorités d'instance STP par VLAN pour éviter les boucles de commutation de Couche 2 tout en optimisant les chemins logiques vers les switchs de distribution racine[cite: 5].

### 2. Routage Dynamique & Redondance WAN
*   **OSPF Multi-Zone (Open Shortest Path First)** : Configuration du protocole de routage dynamique sur l'ensemble de la maille WAN (WAN-1 à WAN-5) pour calculer dynamiquement le chemin le plus court vers les Datacenters distants et converger instantanément en cas de perte de liaison opérateur[cite: 3, 4, 5].
*   **Redondance Active/Active avec Coût Métrique** : Utilisation de routes statiques d'administration flottantes combinées à la redistribution OSPF pour équilibrer la charge et basculer à chaud sur les liens secondaires[cite: 5].

### 3. Contrôle d'Accès, Segmentation & Hardening (SecOps)
*   **Segmentation VLAN stricte** : Isolation complète des flux métiers au plus proche de l'accès[cite: 5].
*   **ACLs d'Infrastructure (Access Control Lists)** :
    *   *ACL_USERS* (Utilisateurs finaux) : Filtrage "Deny by Default" interdisant de manière stricte le protocole ICMP (ping) à des fins de reconnaissance réseau interne, tout en autorisant sélectivement les services critiques (DNS, HTTP/HTTPS, SMTP/POP3, DHCP)[cite: 3, 5].
    *   *ACL_IT* (Administrateurs) : Droits étendus incluant l'autorisation ICMP et d'administration SSH pour les diagnostics d'ingénierie[cite: 3, 5].
*   **DHCP Centralisé & Sécurisé** : Pools DHCP configurés directement sur le cœur de réseau (D1/D2) avec exclusion des adresses de passerelles virtuelles (.254) et physiques (.252/.253) pour éliminer les risques de conflits d'IP[cite: 5].

---

## 📊 Plan d'Adressage IP & Segmentation VLAN

| VLAN | Usage / Département | Sous-Réseau | Passerelle Virtuelle (VIP) |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | Direction | `192.168.10.0/24` | `192.168.10.254` (HSRP)[cite: 5] |
| **VLAN 20** | Ressources Humaines | `192.168.20.0/24` | `192.168.20.254` (HSRP)[cite: 5] |
| **VLAN 30** | Finance | `192.168.30.0/24` | `192.168.30.254` (HSRP)[cite: 5] |
| **VLAN 40** | Service IT | `192.168.40.0/24` | `192.168.40.254` (HSRP)[cite: 5] |
| **VLAN 50** | Commercial | `192.168.50.0/24` | `192.168.50.254` (HSRP)[cite: 5] |
| **VLAN 60** | Zone Serveur DNS | `192.168.60.0/24` | `192.168.60.254` (HSRP)[cite: 5] |
| **VLAN 80** | Zone Serveur Mail | `192.168.80.0/24` | `192.168.80.254` (Statique)[cite: 5] |
| **VLAN 90** | Zone Serveur Web | `192.168.70.0/24` | `192.168.70.254` (Statique)[cite: 5] |

---

## 🧪 Recette & Validation (Tests Fonctionnels)

L'intégralité de la maquette a été validée suivant un protocole de recette rigoureux consigné dans le document de validation[cite: 3] :
1.  **Validation des Services Noyaux** : Résolution DNS active (`nslookup`), accès HTTP/HTTPS au serveur web et tests transactionnels SMTP/POP3 fonctionnels[cite: 3].
2.  **Audit de Sécurité Inter-VLAN** : Tentatives d'ICMP d'un utilisateur standard bloquées par ACL (`Destination host unreachable`), tandis que le VLAN IT conserve ses capacités de diagnostic complet[cite: 3].
3.  **Simulation de Crash de Cœur de Réseau (Failover HSRP)** : Coupure physique du commutateur de distribution D1 entraînant une bascule automatique des passerelles vers D2 avec une perte maximale de 2 paquets ICMP (convergence < 3s)[cite: 3].
4.  **Bascule de Lien WAN (Convergence OSPF)** : Rupture artificielle de lien d'interconnexion WAN, entraînant la reconfiguration instantanée de la table de routage vers les Datacenters via les chemins redondants[cite: 3].

---

## 📂 Organisation des Livrables

```text
.
├── 01_network_topology          # Schémas physiques, diagrammes logiques des flux et matrices d'interconnexion
├── 02_cisco_simulation          # Lab Cisco Packet Tracer complet (.pkt) intégrant les configurations de production
├── 03_device_configurations     # Documentation technique des running-configs par équipement (Switchs, Routeurs)
└── 04_quality_assurance         # Cahier de recette exhaustif, tests unitaires et captures d'écran de validation
```
