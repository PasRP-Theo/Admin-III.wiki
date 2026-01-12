# Révision Oral Administration Système

## ZFS (Zettabyte File System)

**Principe :**
ZFS est à la fois un gestionnaire de volumes et un système de fichiers. Il contrôle toute la chaîne du stockage afin de garantir l'intégrité des données.

### Concepts clés
*   **Pool** : Ensemble de disques physiques agrégés.
*   **Vdev** : Groupe de disques assurant la redondance (Mirror, RAID-Z).
*   **Dataset** : Système de fichiers ZFS monté dans le Pool.
*   **Zvol** : Volume bloc (utilisé pour les disques de VM ou iSCSI).

### Avantages vs Limites

| Avantages | Limites |
| :--- | :--- |
| Checksums et auto-réparation | Consommation RAM importante (ARC) |
| Snapshots instantanés | Difficulté de réduction d'un Pool |
| Réplication efficace (zfs send/recv) | Nécessite une conception initiale rigoureuse |
| Compression à la volée | |

> **Phrase clé pour l'oral :**
> "ZFS garantit l'intégrité des données en contrôlant le stockage du disque jusqu'au fichier."

---

## LVM (Logical Volume Manager)

**Principe :**
LVM est une couche d'abstraction logicielle entre les disques physiques et les systèmes de fichiers.

### Structure
1.  **Disque Physique** (Physical Volume - PV)
2.  **Groupe de Volumes** (Volume Group - VG)
3.  **Volume Logique** (Logical Volume - LV)
4.  **Système de Fichiers** (File System - FS)

### Avantages vs Limites

| Avantages | Limites |
| :--- | :--- |
| Extension à chaud | Pas de contrôle d'intégrité natif |
| Flexibilité du partitionnement | Snapshots peuvent être lourds en performances |
| Standard Linux universel | |

> **Phrase clé pour l'oral :**
> "LVM permet de séparer le stockage physique du stockage logique pour plus de flexibilité."

---

## Comparaison ZFS / LVM

| Caractéristique | ZFS | LVM |
| :--- | :--- | :--- |
| **Nature** | Volumes + Système de fichiers | Gestionnaire de volumes uniquement |
| **Sécurité** | Intégrité native (Checksums) | Aucune (dépend du matériel) |
| **Snapshots** | Instantanés et légers | Plus lents (COW au niveau bloc) |
| **Ressources** | Gourmand (RAM/CPU) | Simple et léger |
| **Usage** | Stockage critique, NAS, Proxmox | Serveurs Linux généralistes |

---

## iSCSI (Internet Small Computer Systems Interface)

**Principe :**
iSCSI fournit du stockage de type "bloc" à distance via le protocole IP.

### Concepts
*   **Target** : Le serveur qui partage le stockage (ex: NAS, SAN).
*   **Initiator** : Le client qui consomme le stockage (ex: Hyperviseur).
*   **LUN** (Logical Unit Number) : Le disque logique présenté.

### Points importants
*   Le disque est vu par le système d'exploitation client comme s'il était **local**.
*   Le système de fichiers (NTFS, EXT4, VMFS) est créé et géré **côté client**.
*   Fonctionne au niveau bloc (pas de notion de fichiers sur le réseau).

**Cas d'usage :**
*   Virtualisation (Stockage partagé pour migration de VM).
*   Clusters haute disponibilité.
*   Réseaux de stockage (SAN).

> **Phrase clé pour l'oral :**
> "iSCSI permet de présenter un disque distant comme un disque local via le réseau."

---

## Active Directory (AD)

**Principe :**
Active Directory est un service d'annuaire centralisé développé par Microsoft.

### Éléments constitutifs
*   **Domaine** : Frontière de sécurité et d'administration.
*   **Contrôleur de Domaine (DC)** : Serveur hébergeant la base de données AD.
*   **OU (Unité d'Organisation)** : Conteneur pour organiser les objets.
*   **Objets** : Utilisateurs, Groupes, Ordinateurs.

### Points clés
*   Utilise le protocole **Kerberos** pour l'authentification.
*   Dépendance critique envers le service **DNS**.
*   Réplication multi-maître entre les DCs.
*   Nécessite une synchronisation horaire précise (NTP).

> **Phrase clé pour l'oral :**
> "Active Directory centralise l'identité et les droits dans un environnement Windows."

---

## GPO (Group Policy Object)

**Principe :**
Les GPO permettent d'appliquer des configurations et des règles centralisées aux utilisateurs et aux ordinateurs du domaine.

### Ordre d'application (LSDOU)
1.  **L**ocal
2.  **S**ite
3.  **D**omaine
4.  **OU** (Unité d'Organisation)

### Notions clés
*   **Héritage** : Les règles descendent dans l'arborescence.
*   **Blocage** : Empêcher l'héritage d'une GPO parente.
*   **Priorité** : Ordre de traitement en cas de conflit.
*   **Loopback** : Appliquer des paramètres utilisateur selon l'ordinateur utilisé.

**Cas d'usage :**
*   Sécurité (Mots de passe, Firewall).
*   Restrictions (Panneau de config, USB).
*   Déploiement de scripts et logiciels.
*   Montage automatique de lecteurs réseau.

> **Phrase clé pour l'oral :**
> "Les GPO permettent une administration centralisée basée sur la structure hiérarchique de l'AD."
