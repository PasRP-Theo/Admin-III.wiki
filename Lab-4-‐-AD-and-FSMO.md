Ce wiki documente les tests, observations et procédures liés aux rôles FSMO dans un environnement Active Directory réparti sur deux Domain Controllers.

---

# 📘 Table des matières
- [Introduction](#introduction)
- [1. Présentation des FSMO](#1-présentation-des-fsmo)
- [2. Préparation du laboratoire](#2-préparation-du-laboratoire)
- [3. Tests par rôle FSMO](#3-tests-par-rôle-fsmo)
  - [Schema Master](#schema-master)
  - [Domain Naming Master](#domain-naming-master)
  - [RID Master](#rid-master)
  - [PDC Emulator](#pdc-emulator)
  - [Infrastructure Master](#infrastructure-master)
- [4. Failover et transfert de rôles](#4-failover-et-transfert-de-rôles)
- [5. Synthèse des impacts](#5-synthèse-des-impacts)
- [6. Stratégies pour réduire les risques](#6-stratégies-pour-réduire-les-risques)
- [7. Procédure de transfert FSMO](#7-procédure-de-transfert-fsmo)
- [8. Conclusion](#8-conclusion)

---

# Introduction

Ce wiki contient l'ensemble des observations effectuées lors du TP sur les rôles FSMO d'Active Directory.  
L'objectif est de comprendre le comportement d'un environnement AD en cas d'indisponibilité d'un rôle critique, et d'apprendre à transférer ou reprendre ces rôles.

---

# 1. Présentation des FSMO

Active Directory repose sur 5 rôles FSMO :

| Rôle | Portée | Description |
|------|--------|-------------|
| **Schema Master** | Forêt | Gère les modifications du schéma AD |
| **Domain Naming Master** | Forêt | Gère l'ajout/retrait de domaines |
| **RID Master** | Domaine | Attribue les pools RID aux DC |
| **PDC Emulator** | Domaine | Authentification, mots de passe, Time Server |
| **Infrastructure Master** | Domaine | Met à jour les références inter-domaines |

Chaque rôle sera testé par simulation d'une panne comme demandé dans le TP.

---

# 2. Préparation du laboratoire

Pour réaliser les exercices :

- Déployer un **second contrôleur de domaine (DC2)**.  
- Créer **deux domaines** dans la forêt.  
- Vérifier les rôles FSMO via :
```powershell
netdom query fsmo
```

---

# 3. Tests par rôle FSMO

## Schema Master

### 🔧 Manipulations

- Arrêter le DC détenant le Schema Master.
- Tenter d'ajouter un attribut via ADSI Edit.

### 🔍 Observations

- Modification impossible.
- Message d'erreur indiquant que le schéma est inaccessible.

### 📌 Explication

Le schéma AD est unique dans la forêt → seul le Schema Master peut le modifier.  
Si ce DC est hors ligne, aucune modification du schéma n'est autorisée.

---

## Domain Naming Master

### 🔧 Manipulations

- Arrêter le DC possédant le rôle.
- Essayer d'ajouter un domaine via Active Directory Domains and Trusts.

### 🔍 Observations

- L'ajout du domaine échoue.
- Message indiquant l'indisponibilité du Domain Naming Master.

### 📌 Explication

Ce rôle gère l'ajout et la suppression de domaines → la forêt ne peut pas évoluer sans lui.

---

## RID Master

### 🔧 Manipulations

- Arrêter le DC RID Master.
- Créer 10 nouveaux utilisateurs.

### 🔍 Observations

- Les premiers utilisateurs se créent (pool local).
- Après épuisement du pool : échec de création + erreur SID/RID.

### 📌 Explication

Chaque DC doit demander un pool RID au RID Master.  
Sans ce rôle, plus aucun nouvel objet ne peut être créé après épuisement du pool.

---

## PDC Emulator

### 🔧 Manipulations

- Arrêter le PDC Emulator.
- Changer le mot de passe d'un utilisateur.

### 🔍 Observations

- Propagation lente voire impossible.
- Problèmes d'authentification possibles.

### 📌 Explication

Le PDC Emulator gère :

- les mots de passe prioritaires,
- la synchronisation horaire,
- l'authentification NTLM.

Son absence perturbe significativement la sécurité du domaine.

---

## Infrastructure Master

### 🔧 Manipulations

- Arrêter l'Infrastructure Master.
- Déplacer un utilisateur entre deux domaines.
- Vérifier les références via ADSI Edit.

### 🔍 Observations

- Les références inter-domaines ne sont plus mises à jour.
- Problèmes de cohérence dans les attributs.

### 📌 Explication

L'Infrastructure Master maintient les références inter-domaines.  
Dans un environnement multi-domaines, son absence cause des incohérences.

---

# 4. Failover et transfert de rôles

Deux méthodes permettent de transférer les rôles FSMO vers un autre DC.

## 🖥️ Méthode GUI (MMC)

Selon le rôle :

**Pour Schema Master :**
- Ouvrir la console Schema Admin.
- Operations Master → Change.

**Pour Domain Naming Master :**
- Active Directory Domains and Trusts.
- Operations Master → Change.

**Pour RID, PDC Emulator, Infrastructure :**
- Active Directory Users and Computers.
- Operations Master → Change.

## 💻 Méthode PowerShell
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole SchemaMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole DomainNamingMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole RIDMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole PDCEmulator
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole InfrastructureMaster
```

---

# 5. Synthèse des impacts

| Rôle FSMO | Impact en cas de panne |
|-----------|------------------------|
| Schema Master | Impossible de modifier le schéma AD |
| Domain Naming Master | Ajout/suppression de domaines impossible |
| RID Master | Création d'objets impossible après épuisement du pool RID |
| PDC Emulator | Problèmes d'authentification et de mots de passe |
| Infrastructure Master | Références inter-domaines incorrectes |

---

# 6. Stratégies pour réduire les risques

- Avoir au moins 2 DC.
- Répartir les rôles FSMO sur plusieurs machines.
- Utiliser un système de monitoring (Zabbix, WAC, Nagios).
- Effectuer des sauvegardes System State régulières.
- Utiliser un PDC Emulator sur une machine hautement disponible.
- Documenter une procédure complète de reprise FSMO.

---

# 7. Procédure de transfert FSMO

## Vérifier l'emplacement des rôles
```powershell
netdom query fsmo
```

## Transfert normal (voir section PowerShell)

Voir commandes PowerShell ci-dessus.

## Reprise forcée (Seize) en cas de panne définitive
```cmd
ntdsutil
roles
connections
connect to server DC2
quit
seize schema master
seize naming master
seize RID master
seize PDC
seize infrastructure master
```

⚠️ **Ne jamais rallumer l'ancien DC après un "seize".**

---

# 8. Conclusion

Ce wiki fournit toute la documentation nécessaire pour :

- comprendre les rôles FSMO,
- tester leur perte,
- observer l'impact réel en environnement AD,
- savoir réaliser un transfert standard ou d'urgence.