## Labo 1 – Proxmox, pfSense, VLAN, VM

Objectif : construire les premiers “briques” de ton infra virtuelle: un firewall pfSense, un hyperviseur Proxmox et un premier réseau pour les VM.[4]

Points clés à comprendre/à expliquer à l’oral :  
- **Hyperviseur Proxmox** : c’est un système (KVM + Debian) qui permet de créer des VM, gérer leurs disques et leurs cartes réseau via une interface web.[4]
- pfSense comme *routeur/firewall* :  
  - 3 interfaces logiques (WAN vers Internet, MGM pour la gestion, OPT1/VMNet pour les VM).[4]
  - Tu donnes des IP statiques aux interfaces via la console, et tu crées un VLAN sur OPT1 pour le trafic des VM (10.GID.0.0/24, DHCP activé dessus).[4]
- Linux bridge dans Proxmox :  
  - Un bridge = un switch virtuel.  
  - Chaque VM a une carte réseau reliée à un bridge (par exemple vmbr pour stuVmNet), éventuellement taguée avec un VLAN ID.[4]
- Déploiement d’une VM Debian :  
  - ISO Debian montée, disque virtuel 8 Go sur le storage ZFS, interface réseau avec le bon VLAN.  
  - La VM obtient une IP via DHCP sur le pfSense, puis peut atteindre Internet.[4]

En démo : montrer l’interface de pfSense (WAN/LAN/OPT2), l’écran “Interfaces → Assignments → VLANs”, un bridge dans Proxmox, et le ping/apt update depuis ta VM.

## Labo 2 – Cluster Proxmox + SAN iSCSI/LVM

Objectif : relier deux hyperviseurs Proxmox en *cluster* et partager un espace de stockage central (SAN) pour pouvoir migrer des VM d’un nœud à l’autre.[1]

Concepts à maîtriser :  
- **Cluster Proxmox** :  
  - Plusieurs hyperviseurs fonctionnent comme un seul ensemble.  
  - Avantages : répartition de charge, haute dispo, gestion centralisée, migrations de VM à chaud/froid.[1]
- Réseaux dédiés :  
  - Bridge **san** pour le trafic iSCSI vers le stockage (IP 10.250.0.x, MTU 9000).[1]
  - Bridge **migration** pour les migrations de VM (IP 10.250.1.x).[1]
  - Bridge **vmNet** pour les VM, VLAN activés, pas d’IP sur le bridge (comme au labo 1).[1]
- **SAN + iSCSI + LVM** :  
  - Une baie de disques exporte des LUN via iSCSI, que les deux Proxmox voient comme des disques distants.[1]
  - Tu crées un “storage iSCSI” au datacenter, puis par dessus un LVM “shared” que tous les nœuds du cluster voient.[1]
- Migration de VM :  
  - En ayant le même storage partagé, tu peux migrer une VM d’un nœud au second sans recopier localement son disque.[1]

En démo : montrer “Datacenter → Cluster”, “Storage → iSCSI/LVM”, déplacer une VM d’un nœud à l’autre et montrer qu’elle répond encore au ping.

## Labo 3 – Active Directory, DNS, DHCP, GPO

Objectif : installer un Windows Server qui devient contrôleur de domaine (AD DS + DNS + DHCP + partage de fichiers) et un client qui rejoint ce domaine.[5]

Choses à bien comprendre :  
- **Active Directory** : annuaire central qui stocke utilisateurs, groupes, machines, et applique des stratégies (GPO) à tout le monde.[5]
- Rôles installés sur le serveur :  
  - AD DS pour le domaine.  
  - DNS pour que les clients trouvent le DC via le nom de domaine.  
  - DHCP pour distribuer des IP dans le sous-réseau du client.  
  - File Sharing pour les partages réseau.[5]
- Création du domaine :  
  - IP statique sur le serveur (dans le subnet des VMs), promotion en Domain Controller avec un FQDN en .lab, puis redémarrage.[5]
  - Vérification avec `dcdiag` et `dcdiag /test:DNS`.[5]
- ADUC (Active Directory Users and Computers) :  
  - Création d’OU (`users`, `Groups`, `Computers`) pour structurer l’annuaire.  
  - Création d’un utilisateur “toi”, d’un groupe `students` et ajout de ton utilisateur dedans.[5]
- Client Windows :  
  - Configure le DNS du client vers l’IP du DC.  
  - Joins le domaine, puis login avec ton compte de domaine.[5]
- GPO de base :  
  - Politique NTP, politique de mot de passe, autoriser RDP pour le groupe `Students` (via GPMC/Group Policy Management).[5]

En démo : montrer la console ADUC, une OU, un utilisateur, un groupe, une GPO appliquée, et une session ouverte sur le client avec le compte de domaine.

## Labo 4 – FSMO (rôles spéciaux AD)

Objectif : voir qu’AD n’est pas complètement “multi‑master”, mais qu’il y a 5 rôles FSMO critiques, chacun avec un impact spécifique quand le DC qui le porte tombe.[3]

Rappels à savoir expliquer :  
- **FSMO = Flexible Single Master Operations** : 5 rôles logiques dans AD, chacun doit être unique à l’échelle de la forêt ou du domaine.[3]
- Les scénarios du labo : pour chaque rôle, on éteint le DC qui le détient et on essaie une opération qui dépend de ce rôle :  
  - Schema Master : on tente de modifier le schéma AD (ajouter un attribut via ADSI Edit) → échec tant que le DC FSMO est down.[3]
  - Domain Naming Master : on essaie de créer un nouveau domaine dans la forêt → impossible.[3]
  - RID Master : on crée plein de nouveaux utilisateurs → au bout d’un moment, plus de RID disponibles, création en échec.[3]
  - PDC Emulator : on change un mot de passe et on regarde la réplication → les changements de mot de passe et certaines fonctions legacy peuvent poser problème.[3]
  - Infrastructure Master : on déplace un objet entre domaines et on vérifie les références → pas correctement mises à jour.[3]
- Failover : transférer (ou saisir) un rôle FSMO vers un autre DC via les consoles (ADUC, Domains and Trusts, Schema) ou PowerShell.[3]

En démo : montrer sur quel DC sont les rôles, couper un DC, montrer une opération qui ne marche plus, puis montrer le transfert d’un ou deux rôles vers l’autre DC.

## Labo 5 – SNMP + LibreNMS

Objectif : installer une plate‑forme de supervision (LibreNMS) et y ajouter tes deux Proxmox comme équipements supervisés via SNMP.[2]

Points essentiels :  
- **LibreNMS** : appli web qui stocke, graphe et alerte sur ce que les équipements exposent via SNMP (CPU, RAM, interfaces, etc.).[2]
- Déploiement LibreNMS :  
  - Sur une VM Linux avec Internet, soit installation classique de paquets, soit Docker/OVA, selon la doc officielle.[2]
- Concepts SNMP à comprendre et reformuler avec tes mots :  
  - OID/MIB :  
    - OID = identifiant numérique d’une info (ex. trafic d’une interface).  
    - MIB = description “humaine” de ces OID (nom, type, etc.).[2]
  - Authentification et *community* : en v1/v2c, une “community string” (genre un mot de passe en clair) permet de lire/écrire les infos sur l’équipement.[2]
  - Avantages SNMPv3 : chiffrement, authentification forte, contrôle d’accès plus fin par rapport à v2c.[2]
  - SNMP Traps : messages envoyés spontanément par l’équipement vers le serveur de supervision (pas besoin d’être interrogé) pour signaler un événement (lien down, etc.).[2]
- Dans LibreNMS :  
  - Activer SNMP sur tes Proxmox, configurer la community et/ou SNMPv3.  
  - Ajouter chaque Proxmox comme “Device” et vérifier que les graphes apparaissent.[2]

En démo : montrer l’interface LibreNMS, les devices Proxmox ajoutés, un graphe d’interface, et éventuellement un capture Wireshark d’un échange SNMP ou d’un trap.
f)