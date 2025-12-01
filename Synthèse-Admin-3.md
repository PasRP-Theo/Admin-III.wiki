# Hyperviseur

Un hyperviseur est un logiciel ou firmware qui permet de créer, gérer et exécuter des machines virtuelles (VM) sur un ordinateur physique appelé hôte. Il assure l'isolation des VM et la gestion des ressources comme le CPU, la RAM ou le stockage. Grâce à lui, plusieurs systèmes d’exploitation peuvent fonctionner simultanément sur la même machine physique.

## Fonctions principales

- Isolation : Chaque VM fonctionne indépendamment des autres.
- Gestion des ressources : Allocation et contrôle des ressources matérielles entre les VM.

## Types d'hyperviseurs

### Type 1 (Bare-metal)

- S'installe directement sur le matériel, sans système d'exploitation hôte.
- Accès direct au CPU, RAM, et stockage, ce qui optimise les performances et la sécurité des VM.
- Utilisé principalement dans les environnements professionnels ou datacenters.
- Exemples : Proxmox, VMware ESXi, KVM.

### Type 2 (Hosted)

- S'installe comme une application sur un système d'exploitation pré-existant.
- Les ressources sont gérées via l'OS, ce qui peut introduire une légère latence et diminuer l'efficacité.
- Utilisé surtout sur des postes de travail ou pour le développement.

## VirtIO

Dans une VM, le matériel réel n'est pas visible. Le matériel présenté (ex. contrôleur disque, carte réseau) nécessite des drivers spécifiques (ex. VirtIO pour Windows). Contrairement à un PC physique, Windows ne reconnaît pas automatiquement les disques VirtIO. Il est donc obligatoire d’installer les drivers pour accéder au disque virtuel.

---

# Stockage

## File storage (stockage en mode fichier)

- Stockage des données sous forme de dossiers et fichiers.
- Accessible via des protocoles comme SMB/CIFS (Windows), NFS (Linux) ou SMB (MacOS).
- Idéal pour des fichiers bureautiques, multimédias et documents.

## Bloc storage (stockage en mode bloc)

- Fournit un volume brut (disque vierge non formaté) à distance.
- Le client doit initialiser, partitionner et formater le disque.
- Utilise des protocoles tels que iSCSI, Fibre Channel.
- Utilisé pour serveurs, hyperviseurs (Proxmox, VMware, Hyper-V).

## Volume

- Un volume est un espace de stockage logique créé à partir d’un ou plusieurs disques physiques (HDD, SSD, NVMe).
- Sa taille est flexible; il peut être ajusté indépendamment des limites physiques des disques.
- Un volume peut être attaché dynamiquement à n’importe quel serveur.

---

# SAN (Storage Area Network)

Un SAN est un réseau dédié au stockage en mode bloc via Fibre Channel ou iSCSI. Il comprend des baies de stockage regroupant des disques dans des pools protégés par RAID. Les volumes créés deviennent des Logical Units (LU) identifiés par un LU Number, accessibles par les serveurs autorisés.

## iSCSI

iSCSI (Internet Small Computer System Interface) est un protocole réseau basé sur TCP/IP, offrant à un ordinateur l’accès à des périphériques de stockage distants comme s’ils étaient locaux. Il centralise le stockage et facilite le partage entre serveurs, notamment en virtualisation.

---

# Réseau & gestion de volumes

## Linux Bridge

Un linux bridge est un logiciel intégré au noyau Linux, qui simule le fonctionnement d’un switch Ethernet. Il relie plusieurs interfaces réseau, physiques ou virtuelles, et reste actif en permanence pour assurer la communication sur le même LAN. Il ne nécessite aucun câble et permet de lier des interfaces purement logicielles.

## LVM (Logical Volume Manager)

LVM est un système de gestion du stockage sous Linux, qui permet de regrouper plusieurs disques physiques (Physical Volumes, PV) au sein d’un groupe de volumes (Volume Group). Ce mécanisme rend le stockage flexible et modulable pour répondre aux besoins des serveurs ou VM.

---

Ce texte reformulé, corrigé et structuré peut être utilisé directement dans un wiki technique ou une documentation d'administration réseau.
