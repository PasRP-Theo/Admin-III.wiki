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
- Exemples : Proxmox, ESXi, KVM.

### Type 2 (Hosted)

- S'installe comme une application sur un système d'exploitation pré-existant.
- Les ressources sont gérées via l'OS, ce qui peut introduire une légère latence et diminuer l'efficacité.
- Utilisé surtout sur des postes de travail ou pour le développement.
- Exemple : VMware Workstation

<img width="669" height="456" alt="image" src="https://github.com/user-attachments/assets/7e424ff4-838c-496e-ab51-01991fd3da08" />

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

Il dispose de 3 couche :

### physical volume (PV)

c'est la couche "matériel", Un PV correspond à un disque ou une partition initialisée pour être utilisée par LVM.

### Volume Group (VG)

C’est un pool de stockage, construit à partir d’un ou plusieurs PV.
Il représente l’espace total disponible à partir duquel on va créer des volumes.

### Logical Volume (LV)

C’est l’équivalent d’une partition logique, créée à l’intérieur du VG.
Un LV peut ensuite être formaté (ext4, xfs, etc.) et monté comme une partition classique.

## ZFS

ZFS permet de fournir à la fois du stockage fichiers (file storage) et du stockage en mode bloc (block storage).

Le ***file storage*** est assuré grâce aux ***datasets***, qui sont des systèmes de fichiers ZFS montables (comme /home, /data, etc.).

Le ***block storage*** est assuré grâce aux ***zvols***, qui sont des volumes en mode bloc (semblables à des disques virtuels),  utilisés par exemple pour les VM ou iSCSI.

Ces deux types de stockage sont créés à l’intérieur d’un zpool, qui regroupe un ou plusieurs disques physiques et constitue le pool de stockage principal.

---

# Aide-Mémoire : Administration Système & Réseaux

## 1. Infrastructure & Virtualisation (Proxmox & pfSense)

*   **Hyperviseur (Proxmox VE)** : Système *bare-metal* gérant les machines virtuelles (VMs). Il permet l'interconnexion réseau via des *Linux Bridges*.
*   **Linux Bridge** : Commutateur virtuel. Il est impératif de le configurer en mode **"VLAN Aware"** pour supporter la segmentation (tags VLAN).
*   **Réseaux Dédiés** : Séparation physique ou logique des trafics critiques :
    *   `vmnets` (Trafic des VMs)
    *   `mig` (Réseau de migration)
    *   `san` (Réseau de stockage)
*   **pfSense (Pare-feu)** : Assure le routage et la sécurité.
    *   *Astuce* : L'assignation des interfaces se fait en identifiant les adresses MAC visibles sur l'hyperviseur.
*   **Configuration VLAN** : Création d'une interface virtuelle (ex: Tag 220) sur pfSense + ajout d'une règle pare-feu **"Pass All"** pour autoriser le trafic initialement.

>  **Attention DHCP** : Ne jamais activer le DHCP lors de la configuration CLI (console) initiale de pfSense. Configurez-le uniquement via l'interface Web sur le VLAN dédié.

---

## 2. Stockage & Clustering

*   **Cluster Proxmox** : Regroupement de nœuds gérés de manière centralisée.
    *   *Note* : Une fois créé, il est difficilement modifiable sans réinstallation complète.
*   **SAN (iSCSI)** : Stockage réseau au niveau bloc.
    *   **Performance** : Nécessite un **MTU 9000** (Jumbo Frames) sur le pont réseau pour optimiser les transferts.
*   **Stockage Partagé (LVM Shared)** : Volume LVM créé sur l'iSCSI.
    *   L'option **"Shared"** est impérative pour permettre la migration sans copie de disque.
*   **Migration à chaud (Live Migration)** : Déplacement de la VM active (RAM) d'un nœud à l'autre sans interruption de service (le disque restant fixe sur le SAN).

| Technologie | Usage recommandé | Avantages |
| :--- | :--- | :--- |
| **ZFS** | Boot / Stockage Local | RAID logiciel, Compression, Intégrité des données. |
| **LVM** | SAN / Stockage Partagé | Standard Linux, plus léger, idéal pour le stockage partagé. |

---

## 3. Active Directory : Théorie & Contrôleur de Domaine

*   **Contrôleur de Domaine (DC)** : Serveur exécutant le rôle **AD DS**, responsable du cycle de vie de la sécurité.
*   **Authentification vs Autorisation** :
    *   *Authentification* : Vérifie l'identité (via le protocole **Kerberos**).
    *   *Autorisation* : Vérifie les accès aux ressources (via les **ACLs**).
*   **Global Catalog (GC)** : Réplique partielle (lecture seule) de *tous* les objets de la forêt. Vital pour les recherches et les authentifications multi-domaines.
*   **Modèle Multi-Maître** : Tout DC peut initier un changement qui sera répliqué aux autres (exception faite des rôles FSMO).
*   **GPO (Stratégie de groupe)** : Configuration centralisée (Mots de passe, RDP, NTP) appliquée aux OUs (Unités d'Organisation).

### Pilotes VirtIO (Windows sur Proxmox)
Indispensables pour la performance et la détection du matériel :
*   `vioscsi` : Nécessaire à l'installation pour voir le disque dur.
*   `NetKVM` : Nécessaire après l'installation pour la connectivité réseau.

---

## 4. Les 5 Rôles FSMO (Flexible Single Master Operations)

Les rôles FSMO (Flexibel Single Master Operation) sont des rôles spéciaux dans Active Directory (AD) qui doivent être détenus par un seul contrôleur de domain (DC) à la fois afind 'éviter des conflits lors de certaines opération critiques

Active directory est "multi-maître" 

Plusieurs controleurs de domaine peuvent faire des modifications sur l'annaure en même temps. 
Sauf pour certaines tâches qu necessitent un maitre unique c'est exactlement le but des rôles FSMO

| Rôle | Portée | Fonction Principale | Impact en cas de Panne |
| :--- | :--- | :--- | :--- |
| **Schema Master** | Forêt | Unique maître en écriture de la structure AD (classes/attributs). | Impossible de modifier le schéma (ex: installer Exchange). |
| **Domain Naming** | Forêt | Unique maître pour ajouter/supprimer des domaines. | Impossible de créer ou supprimer un domaine. |
| **RID Master** | Domaine | Alloue des pools d'identifiants (RIDs) aux DC. | La création d'objets échoue une fois le pool local vide. |
| **PDC Emulator** | Domaine | Source de temps (NTP), cible prioritaire GPO, gestion m.d.p urgents. | Dérive horaire, délai de mise à jour des mots de passe. |
| **Infrastructure** | Domaine | Gère les références inter-domaines (fantômes). | Les groupes contenant des membres d'autres domaines deviennent incorrects. |

> **Contrainte Infrastructure Master** : Ne pas placer ce rôle sur un serveur qui est aussi **Global Catalog (GC)**, sauf si *tous* les DC sont GC. Cela évite les conflits de références.

### C'est quoi PDC ?

PDC Emulateur (Primary Domain Controller Emulator)

c'est en pratique le plus important il s'occupe de 

* la référence de temps ⏱️
* la gestion des mots de passes 🔒
* la gestion des verrouillages de comptes

#### référence de temps

Il veille a ce que le controlleur de domaine DC et les postes client aient une heure synchronisé, pour que Kerberose puisse fonctionner correctement

Lorsqu'un utilisateur s'authentifie sur un poste dans le domaine Active directory, il saisit son login et son mot de passe, puis il reçoit un ticket kerberos qui lui accorde un accès temporaire

ce ticket contient une heure de début et une heure de fin ce qui permet de se proteger des attaque comme le replay attack 

#### gestion des mots de passes 

Dans un domaine Active Directory, tous les contrôleurs de domaine (DC) possèdent une copie de la base Active Directory.
Lorsqu’un utilisateur change son mot de passe sur un contrôleur de domaine, ce DC réplique immédiatement (de façon urgente/prioritaire) la modification vers le contrôleur qui détient le rôle PDC Emulator, afin que celui-ci soit rapidement à jour.

Ensuite, les autres DC récupèrent également ce changement, mais via la réplication Active Directory normale (donc pas forcément instantanée).

---

### C’est quoi le RID Master ?

Dans **Active Directory**, chaque objet (utilisateur, groupe, ordinateur…) reçoit un identifiant unique appelé **SID** (*Security Identifier*).

Un **SID** est composé de deux parties :

- **Domain SID** : identifie le domaine
- **RID (Relative ID)** : numéro unique attribué à chaque objet du domaine

✅ **Exemple :**

- Domaine : `S-1-5-21-AAAA-BBBB-CCCC`
- Utilisateur : `S-1-5-21-AAAA-BBBB-CCCC-1105`

👉 Ici, **1105 = RID**

#### Rôle du RID Master

Dans un domaine, il peut y avoir **plusieurs contrôleurs de domaine (DC)** qui créent des comptes en même temps.  
Il faut donc éviter que deux DC créent un objet avec le **même RID**.

✅ Le **RID Master** permet d’assurer l’unicité des RID :

#### 🔹 Distribution des “blocs de RID” aux DC

- Le **RID Master** attribue à chaque DC un **bloc (pool) de RID** (ex : `1000–1999`)
- Chaque DC utilise ensuite les RID de ce bloc pour créer des nouveaux objets
- Lorsqu’un DC n’a plus de RID disponibles, il demande un **nouveau bloc** au RID Master

➡️ **Résultat :** les objets créés dans le domaine ont des **SID uniques**, sans risque de doublon.

---

## 5. Procédures Critiques & Surveillance

### Transfert des rôles FSMO
Se fait via PowerShell.
powershell
Move-ADDirectoryServerOperationMasterRole -Identity <Cible> -OperationMasterRole <Role>


## gpo
pour cette qestion (image 1), 


sur le service manager, sur le dashboard en haut a gauche appuyez sur 
tool
 Group Policy Managment (image 2)

déplier le folder Domains et faite un clique droit sur le domaine stu1601.lab puis cliquer sur 
Create a GPO in this domain, and Link it here ...

Donner un nom clair et concis a votre nom de gpo et pour 
Source Starter GPO :
 vous pouvez le laissez en 
none

une fois créer vous le verrez lorsque vous vous rendez dans 
Linked Group POlicy Objects
 (dans stu1601.lab)

faites un clique droit puis 
edit


ensuite rendez vous dans 
Computer Configuration --> Windows Settings --> Security Settings --> Password Policy


vous appliquer les différent règle qui doivent s'appliquer au mot de passe (longueur minimum, longueur max, etc ...)

à noter que l'age du mot de passe corresond a une période pendant laquelle le mot de passe reste valide (age min combien de temps attendre avant de changer le mdp et age max le temps maximum pour laquel il reste valable)


entrez en cmd puis entrez la commande 
gpupdate /force



sur la machine client par exemple (client-1601) entrez la commande 
gpresult -r
 vous devriez voir le nom de votre gpo (note vous devez surement scroller pour le voir donc si vous voyez N/A ne vous inquiétez pas c'est surement plus haut dans une autre section Applied Group Policy Object) 



<img width="716" height="471" alt="image" src="https://github.com/user-attachments/assets/a322b70d-fc02-48f2-86a2-be61ab8f8a96" />


<img width="716" height="471" alt="image2" src="https://github.com/user-attachments/assets/6827ebbd-c407-41be-9911-7e5a85d8b275" />


<img width="716" height="471" alt="image3" src="https://github.com/user-attachments/assets/a6dee2b3-38b2-485e-8147-a5b0a7655940" />


<img width="748" height="544" alt="image4" src="https://github.com/user-attachments/assets/28aa81a7-32a7-4c65-9e8f-e860e34da516" />



## pdc

pour répondre à cette question (image 1) rendez vous dans l'une des deux machines windows server (dc-1601) ou (client-1601) peut importe (dans mon cas je me rend sur dc-1601)

une fois que vous vous êtes log rendez vous sur le cmd, puis entrez la commande 
query fsmo


et vous aurez une résultat comme ca qui va apparaitre (voir image 2)

vous verrez PDC et vous verrez lequel des vm possède le role fsmo PDC ici dans notre cas on vois que DC-1601 le possède 


si par exemple je souhaite le migrer vers CLIENT-1601 on se rend sur le client 1601 (la machine qui va se voir attriibué le role)


je peux tapper netdom query fsmo et je verrai la même chose car on a pas encore migrer à mon controlleur de domain (client-1601)

ce que vous faite c'est dans la barre de menu en bas écrivez "Active directory Users and Computer" puis sur la page faite un clique droit sur le domaine "stu1601.lab" puis cliquer sur opération master

rendez vous sur PDC puis cliquez sur change 

si vous retaper netdom query fsmo sur le terminal vous verrez que ca a changé et que ca a bien migrer !

<img width="429" height="150" alt="image" src="https://github.com/user-attachments/assets/726f15b6-25bc-4343-9cdb-2b720b1700f8" />

<img width="720" height="507" alt="image" src="https://github.com/user-attachments/assets/8b7264af-7fc9-4cb7-8835-672c87969870" />

<img width="373" height="434" alt="image" src="https://github.com/user-attachments/assets/dcb07099-0882-4af6-9e64-43e3a4d88aa3" />

<img width="425" height="146" alt="image" src="https://github.com/user-attachments/assets/e6f713e7-7233-4c36-b065-c077755cd9a3" />

Ce texte reformulé, corrigé et structuré peut être utilisé directement dans un wiki technique ou une documentation d'administration réseau.

# Questions

Q1. ```Créer un gpm avec des critères de mots de passes précis```

sur le service manager, sur le dashboard en haut a gauche appuyez sur ```tool```

déplier le folder Doamins et faite un clique droit sur le domaine stu1601.lab puis cliquer sur 

```Create a GPO in this domain, and Link it here ...```

<img width="716" height="471" alt="image" src="https://github.com/user-attachments/assets/f5e756d0-0c31-4cca-a527-95b6aeb6c803" />

Donner un nom clair et concis a votre nom de gpo et pour ```Source Starter GPO :```
vous pouvez le laissez en ```none```

une fois créer vous le verrez lorsque vous vous rendez dans 

```Linked Group POlicy Objects```   (dans stu1601.lab)

faites un clique droit puis 

```edit```

ensuite rendez vous dans 

```Computer Configuration --> Windows Settings --> Security Settings --> Password Policy```

<img width="748" height="544" alt="image" src="https://github.com/user-attachments/assets/7e1cf1c9-0fb1-4b5b-9d9e-a01df7b7ad26" />

vous appliquer les différent règle qui doivent s'appliquer au mot de passe (longueur minimum, longueur max, etc ...)

à noter que l'age du mot de passe corresond a une période pendant laquelle le mot de passe reste valide (age min combien de temps attendre avant de changer le mdp et age max le temps maximum pour laquel il reste valable)


entrez en cmd puis entrez la commande 

```gpupdate /force```

<img width="497" height="287" alt="image" src="https://github.com/user-attachments/assets/988017ad-729d-4973-a69d-d538dac07299" />

sur la machine client par exemple (client-1601) entrez la commande 

```gpresult -r```

vous devriez voir le nom de votre gpo (note vous devez surement scroller pour le voir donc si vous voyez N/A ne vous inquiétez pas c'est surement plus haut dans une autre section Applied Group Policy Object) 

<img width="714" height="436" alt="image" src="https://github.com/user-attachments/assets/e5561106-b129-48e8-a49e-9fda36bf3b1d" />

***

Q2 ```comment migrer le FSMO PDC```

pour répondre à cette question rendez vous dans l'une des deux machines windows server (dc-1601) ou (client-1601) peut importe (dans mon cas je me rend sur dc-1601)

une fois que vous vous êtes log rendez vous sur le cmd, puis entrez la commande 

```netdom query fsmo```

et vous aurez une résultat comme ca qui va apparaitre

<img width="429" height="150" alt="image" src="https://github.com/user-attachments/assets/38d6623a-54bc-49ee-aa1f-57ec156c26eb" />

vous verrez PDC et vous verrez lequel des vm possède le role fsmo PDC ici dans notre cas on vois que DC-1601 le possède 

si par exemple je souhaite le migrer vers CLIENT-1601 on se rend sur le client 1601 (la machine qui va se voir attribuer le role)

je peux tapper netdom query fsmo et je verrai la même chose car on a pas encore migrer à mon controlleur de domain (client-1601)

ce que vous faite c'est dans la barre de menu en bas écrivez "Active directory Users and Computer" puis sur la page faite un clique droit sur le domaine "stu1601.lab" puis cliquer sur opération master

<img width="720" height="507" alt="image" src="https://github.com/user-attachments/assets/9ca94677-b349-423b-aeab-feabd4fdd686" />

rendez vous sur l'onglet PDC puis cliquez sur change 

<img width="373" height="434" alt="image" src="https://github.com/user-attachments/assets/da721e0b-c61b-483f-a7ba-70689bf05ba4" />

si vous retaper netdom query fsmo sur le terminal vous verrez que ca a changé et que ca a bien migrer ! 

<img width="425" height="146" alt="image" src="https://github.com/user-attachments/assets/7995b13f-80ce-4e2d-90f8-20e6d78319ec" />

***

Q3. ```ajouter un controlleur de domain (DC) dans active director

Pour ajouter un controlleur de domain dans active directory, on doit ajouter une ip statique dessus pour que le serveur ne change pas d'ip et recoit un en dhcp ?

On configure une adresse IP statique sur un contrôleur de domaine afin qu’il conserve toujours la même adresse, car AD/DNS/Kerberos ont besoin d’une IP stable. Un DC ne doit pas recevoir une IP dynamique via DHCP.

***

Q4. ``` COmment créer une vlan ```

Q5. ``` Ajouter un node dans un cluster ```

on créer le cluster sur l'hyperviseur  1
donc si j'ai bien compris pour qu'un hyperviseur 2 rejoin le cluster 

pour hyperviseur 1 on va dans datacenter -> cluster -> copy join information
Pour hyperviseur 2 on va dans datacaenter -> cluster -> join cluster -> coller 

le nœud qui rejoint le cluster doit être sans VM ni configuration importante, afin d’éviter des conflits (identifiants VMID, stockage, réseau) lors de l’intégration au cluster.


Q6 ```Ajouter une san```

1) **Ajouter la cible iSCSI**
- Aller dans : `Datacenter → Storage → Add → iSCSI`
- Renseigner :
  - **Portal** : `10.250.0.204` (IP du SAN)
- Activer le stockage sur les deux nœuds du cluster (si cluster).

2) **Créer le stockage LVM sur iSCSI**
Une fois la cible iSCSI détectée, on ajoute un stockage de type **LVM** :
- Aller dans : `Datacenter → Storage → Add → LVM`
- Sélectionner le volume iSCSI détecté (LUN)
- Donner un nom au stockage (ex : `vmdata`)
- Choisir le contenu autorisé : `Disk image
puis il faut ajouter LVM 

Le SAN est maintenant intégré : Proxmox peut stocker les disques des VM sur ce stockage partagé, ce qui permet notamment la migration et la haute disponibilité dans un cluster.

Pour rappel iscsi est un protocol qui permet a une san de présenter un volume, qui sera une LUN que le serveur percevra comme un disque, l'initator dans notre cas est ... et le target est le volume



***

[https://github.com/NicoHoed/Admin-III/wiki/Lab-1-‐-Proxmox-installation-and-configuration](https://github.com/NicoHoed/Admin-III/wiki/Lab-1-%E2%80%90-Proxmox-installation-and-configuration)
