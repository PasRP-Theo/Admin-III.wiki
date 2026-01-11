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

## Définitions : 

1. Infrastructure & Virtualisation (Proxmox & pfSense)
• Hyperviseur (Proxmox VE) : Système bare-metal gérant les VMs ; permet l'interconnexion réseau via des Linux Bridges  
• Linux Bridge : Commutateur virtuel ; doit être configuré en "VLAN Aware" pour supporter la segmentation (tags VLAN)  
• Réseaux Dédiés : Séparation physique/logique des trafics : vmnets (VMs), mig (Migration), et san (Stockage)  
• pfSense (Pare-feu) : Assure le routage et la sécurité. L'assignation des interfaces se fait via les adresses MAC identifiées sur l'hyperviseur  
• Règle DHCP pfSense : Ne jamais activer le DHCP lors de la config CLI initiale ; le faire uniquement via l'interface Web sur le VLAN dédié 
• Configuration VLAN : Création d'une interface virtuelle (Tag 220) sur pfSense + Règle pare-feu "Pass All" pour autoriser le trafic  
2. Stockage & Clustering
• Cluster Proxmox : Regroupement de nœuds gérés centralement ; une fois créé, il est difficilement modifiable sans réinstallation  
• SAN (iSCSI) : Stockage réseau niveau bloc. Nécessite un MTU 9000 (Jumbo Frames) sur le pont réseau pour la performance  
• Stockage Partagé (LVM Shared) : Volume LVM créé sur l'iSCSI ; l'option "Shared" est impérative pour permettre la migration sans copie de disque  
• Migration à chaud (Live Migration) : Déplace la VM active (RAM) d'un nœud à l'autre sans interruption de service (le disque reste sur le SAN)  
• ZFS vs LVM : ZFS offre RAID/Compression/Intégrité (utilisé pour le boot/local) ; LVM est plus standard et léger (utilisé sur le SAN)  
3. Active Directory : Théorie & Contrôleur de Domaine
• Contrôleur de Domaine (DC) : Serveur exécutant le rôle AD DS, responsable du cycle de vie de la sécurité (Authentification & Autorisation)  
• Authentification vs Autorisation : L'authentification vérifie l'identité (via Kerberos) ; l'autorisation vérifie les accès (via les ACLs)  
• Global Catalog (GC) : Réplique partielle (lecture seule) de tous les objets de la forêt ; vital pour les recherches et les logons multi-domaines  
• Modèle Multi-Maître : Tout DC peut initier un changement qui sera répliqué aux autres (sauf pour les rôles FSMO)  
• Pilotes VirtIO (Windows) : Indispensables sur Proxmox. vioscsi pour voir le disque à l'install, NetKVM pour le réseau après l'install  
• GPO (Stratégie de groupe) : Configuration centralisée (Mots de passe, RDP, NTP) appliquée aux OUs (Unités d'Organisation)  
4. Les 5 Rôles FSMO (Maîtres d'Opérations)
• Schema Master (Forêt) : Unique maître en écriture de la structure AD (classes/attributs). Panne = Impossible de modifier le schéma  
• Domain Naming Master (Forêt) : Unique maître pour ajouter/supprimer des domaines. Panne = Création de domaine impossible  
• RID Master (Domaine) : Alloue des pools d'identifiants (RIDs) aux DC. Panne = Création d'objets échoue une fois le pool local vide  
• PDC Emulator (Domaine) : Source de temps (NTP), cible prioritaire des GPO, gère les mots de passe urgents. Panne = Dérive horaire, délai de m.à.j mot de passe  
• Infrastructure Master (Domaine) : Gère les références inter-domaines (fantômes). Panne = Groupes avec membres d'autres domaines incorrects  
• Contrainte IM : Ne pas placer l'Infrastructure Master sur un serveur GC (sauf si tous les DC sont GC) pour éviter les conflits de références  
5. Procédures Critiques & SNMP
• Transfert FSMO : Via PowerShell : Move-ADDirectoryServerOperationMasterRole -Identity <Cible> -OperationMasterRole <Role>  
• Option -Force : Utilisée uniquement pour saisir (seize) un rôle si le détenteur original est définitivement hors service  
• SNMP : Protocole de surveillance. Nécessite l'installation de l'agent snmpd sur les hôtes et sa configuration (écoute IP + communauté)  
• LibreNMS : Solution de monitoring (Stack Web Nginx/PHP/MariaDB) qui découvre l'infra via SNMP  

Ce texte reformulé, corrigé et structuré peut être utilisé directement dans un wiki technique ou une documentation d'administration réseau.
