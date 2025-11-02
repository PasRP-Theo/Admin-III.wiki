## Groupe
- Liam Gérard
- Théo Mertens
- Edward Gay
- Barish Oczelik

Utilisation de l'IA pour la mise en forme du wiki et la traduction.

# Documentation Technique - Infrastructure Proxmox VE

## Introduction et Périmètre

Ce manuel détaille l'architecture mise en place ainsi que les méthodes d'administration pour :
- Un cluster Proxmox composé de deux nœuds
- Une séparation réseau pour l'administration, les migrations de VMs et l'accès au stockage SAN
- Un pare-feu pfSense assurant la protection du réseau des machines virtuelles
- Un bastion d'accès depuis le réseau de gestion

## Architecture Réseau

### Vue d'ensemble

L'infrastructure repose sur deux hyperviseurs Proxmox (hyps2101 et hyps2102) organisés en cluster. Quatre segments réseau distincts ont été configurés :

- **StuMgm** : réseau dédié à l'administration et la gestion
- **StuMig** : canal optimisé pour les migrations à chaud et le trafic inter-cluster
- **StuSAN** : backbone de stockage pour les disques virtuels
- **VMStuNet** : réseau des VMs, sécurisé par pfSense

Le pare-feu pfSense assure la segmentation et l'application des politiques de sécurité. L'accès administratif s'effectue via un serveur bastion situé sur le réseau de gestion.

## Plan d'adressage IP

### Réseau StuMgm (Gestion)

| Équipement | Adresse IP |
|-----------|------------|
| hyps2101  | 172.31.80.21 |
| hyps2102  | 172.31.80.121 |
| fwns2101  | 172.31.80.221 |
| jmps0001  | 172.31.80.151 |

### Réseau StuMig (Migration)

| Équipement | Adresse IP |
|-----------|------------|
| hyps2101  | 10.250.1.21 |
| hyps2102  | 10.250.1.121 |

### Réseau VMStuNet (VMs)

| Équipement | Adresse IP |
|-----------|------------|
| zucchini  | DHCP |
| mango     | DHCP |

### Réseau StuSAN (Stockage)

| Équipement | Adresse IP |
|-----------|------------|
| hyps2101  | 10.250.0.21 |
| hyps2102  | 10.250.0.121 |
| SAN       | 10.250.0.205 |

## Définition des rôles

- **hyps2101 & hyps2102** : Nœuds Proxmox VE formant le cluster
- **fwns2101** : Pare-feu pfSense protégeant le réseau des VMs
- **jmps0001** : Serveur bastion permettant l'accès administratif sécurisé
- **zucchini & mango** : Machines virtuelles de test

## Procédures d'administration

### Configuration du cluster Proxmox

1. Aller dans `Datacenter > Cluster > Create cluster`
2. Copier les informations de configuration générées
3. Se connecter au second hyperviseur
4. Rejoindre le cluster avec les informations copiées

### Configuration du réseau de migration

1. `Datacenter > Options > Migration Settings`
2. Type : `Secure`
3. Réseau : `10.250.1.0/24`
4. Vérifier les adresses IP de `vmbr1` sur chaque nœud

### Intégration du stockage SAN

#### Ajout de la cible iSCSI

1. `Datacenter > Storage > Add > iSCSI`
2. Portail : `10.250.0.205`
3. Activer pour les deux nœuds

#### Configuration du volume LVM

1. `Datacenter > Storage > Add > LVM`
2. Sélectionner le groupe de volumes iSCSI détecté
3. Nommer le pool : `vmdata`
4. Contenu autorisé : `Disk image`, `Container`
