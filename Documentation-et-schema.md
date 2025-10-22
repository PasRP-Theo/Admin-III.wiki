Schéma : 
https://lucid.app/lucidchart/f29ac8c8-3a52-4421-b219-1b80aab62927/edit?viewport_loc=-3161%2C-1067%2C3698%2C1701%2C0_0&invitationId=inv_9701b4ff-87f3-435a-9362-49ab8d6d92c0

# Network Administration – Lab 1

### Installation and discovery of the Proxmox hypervisor

**Étudiants :** *[Theo, Barish, Liam, Edward]*



---

## 1. Introduction

Ce premier atelier consiste à découvrir et installer **Proxmox VE**, un hyperviseur open-source basé sur **KVM** et **Debian**, permettant la gestion de machines virtuelles et de réseaux virtuels.
Ce TP sert de base pour construire progressivement une infrastructure complète comprenant un **pare-feu pfSense**, deux **hyperviseurs interconnectés via SAN**, et plusieurs machines virtuelles (contrôleur de domaine, client Windows, etc.).

---

## 2. État actuel de l’infrastructure

### Schéma réseau (vue logique)


https://lucid.app/lucidchart/f29ac8c8-3a52-4421-b219-1b80aab62927/edit?viewport_loc=-3161%2C-1067%2C3698%2C1701%2C0_0&invitationId=inv_9701b4ff-87f3-435a-9362-49ab8d6d92c0

### Adressage

| Interface / VM       | Rôle            | Adresse IP       | VLAN / Réseau | Passerelle    | DNS           |
| -------------------- | --------------- | ---------------- | ------------- | ------------- | ------------- |
| pfSense WAN          | Accès internet  | 172.31.90.XX/24  | stuWan        | 172.31.90.254 | 172.31.90.254 |
| pfSense LAN (MGM)    | Management      | 172.31.80.2XX/24 | stuMgm        | -             | -             |
| pfSense OPT1 (VMNet) | Réseau VMs      | 10.XX.0.254/24   | VLAN GID0     | -             | -             |
| Proxmox VE           | Hyperviseur     | 172.31.80.XX/24  | stuMgm        | 172.31.80.254 | 172.31.80.254 |
| VLAN GID0            | Sous-réseau VMs | 10.XX.0.0/24     | VLAN GID0     | 10.XX.0.254   | 8.8.8.8       |

---

## 3. Procédure d’installation et de configuration

### Étape 1 – Installation de pfSense

1. Accéder à [https://hyp-01.lab.ephec-ti.be/](https://hyp-01.lab.ephec-ti.be) avec les identifiants :

   * **Utilisateur :** `stuXX`
   * **Mot de passe :** `Test1234!` (à modifier immédiatement)
2. Démarrer la VM `fwnsXX01`.
3. Identifier les adresses MAC pour repérer les interfaces (stuWan, stuMgm, stuVmNet).
4. Installer pfSense CE :

   * WAN → interface reliée à **stuWan** : `172.31.90.XX/24`
   * LAN → interface reliée à **stuMgm** : `172.31.80.2XX/24`
   * OPT1 → interface reliée à **stuVmNet**
   * Passerelle et DNS : `172.31.90.254`
5. Une fois l’installation terminée :

   * Renommer **LAN → MGM** et **OPT1 → VMNet**
   * Désactiver DHCP sur toutes les interfaces sauf OPT2 (VMNet VLAN)

---

### Étape 2 – Configuration réseau et VLAN dans pfSense

1. Créer une interface VLAN :

   * Tag : `GID0`
   * Parent : `VMNet`
2. Activer l’interface correspondante (OPT2) :

   * IP : `10.XX.0.254/24`
3. Sous **Firewall → Rules**, ajouter une règle *allow any/any* sur l’interface VLAN.
4. Sous **Services → DHCP Server**, activer DHCP sur OPT2.

   * Plage : `10.XX.0.100 → 10.XX.0.200`
5. Vérifier :

   * Ping vers `www.google.com` depuis Proxmox (connectivité internet)
   * Accès au GUI de pfSense depuis le Jump Server via `172.31.80.2XX`

---

### Étape 3 – Installation de Proxmox VE

1. Depuis le portail, démarrer la VM `hypXX01`.
2. Installer Proxmox VE avec interface graphique (GUI).

   * Disque : 8 Go
   * IP : `172.31.80.XX/24`
   * Passerelle/DNS : `172.31.80.254`
   * FQDN : `hypXX01.lab.ephec-ti.be`
3. Ignorer l’avertissement d’espace disque.
4. Se connecter à la GUI Proxmox :
   `https://172.31.80.XX:8006`

---

### Étape 4 – Configuration du réseau dans Proxmox

1. Créer un **Linux Bridge** nommé `vmnets` :

   * Pas d’adresse IP
   * VLAN aware : activé
   * Interface liée : `stuVmNet`
2. Appliquer les changements.
3. Créer un **ZFS volume** en RAID 1 (mirror) avec les deux disques.
4. Télécharger une image Debian NetInstall :
   [https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso)

---

### Étape 5 – Vérification de la connectivité VLAN

1. Créer une interface VLAN dans Proxmox :

   * Nom : `vmnets.GID0`
   * IP : `10.XX.0.253/24`
2. Vérifier la connectivité :

   * `ping 10.XX.0.254` (vers pfSense)
   * Si OK → VLAN fonctionnel.

---

### Étape 6 – Déploiement d’une VM Debian

1. Créer une nouvelle VM :

   * ISO : Debian téléchargé précédemment
   * Disque : 8 Go, type VirtIO
   * Réseau : `vmnets`, VLAN tag = `GID0`
2. Installer Debian normalement.
3. Vérifier :

   * Adresse IP reçue via DHCP (10.XX.0.X)
   * Accès Internet fonctionnel (`ping 8.8.8.8`)
   * Accès Web via navigateur depuis la VM.

---

## 4. Validation finale

- pfSense installé et configuré (3 interfaces fonctionnelles)
- VLAN GID0 opérationnel
- Proxmox VE accessible via GUI
- Première VM Debian déployée et connectée à Internet

