## Introduction
Ce laboratoire a pour objectif de comprendre le fonctionnement interne d’Active Directory, en particulier les **FSMO (Flexible Single Master Operation roles)**.  
Chaque rôle FSMO est essentiel au bon fonctionnement du domaine ou de la forêt AD.  
Dans cette série d’exercices, nous analyserons l’impact de l’arrêt du contrôleur de domaine détenant ces rôles.

---

# 1. LABORATOIRE

## Prérequis
Avant de commencer, il est recommandé de lire les articles suivants :
- *What is a Domain Controller* – Malwarebytes  
- *5 FSMO Roles in Active Directory* – Varonis  
- *Active Directory FSMO Roles in Windows* – Microsoft  

## Mise en place
Pour réaliser ce TP, vous devez :
- Déployer un **second contrôleur de domaine**.
- Posséder **deux domaines différents dans la forêt**.
- Pouvoir transférer ou tester la perte de rôles FSMO.

---

# FSMO – Tests pratiques

---

## 1. Schema Master

### **Scénario**
Le contrôleur de domaine détenant le rôle **Schema Master** est éteint.

### **Actions**
1. Éteindre le DC possédant le rôle Schema Master.  
2. Ouvrir **ADSI Edit**.  
3. Tenter d’ajouter un nouvel attribut au schéma.

### **Observations**
- L’ajout d’un attribut échoue.
- Un message d’erreur indique que la modification du schéma n’est pas possible.

### **Explication**
Le schéma AD est **unique dans toute la forêt** et seule la machine détenant le rôle **Schema Master** peut être modifiée.  
Si ce DC est indisponible, **aucune modification du schéma n’est autorisée**.

---

## 2. Domain Naming Master

### **Scénario**
Le DC détenant le rôle **Domain Naming Master** est éteint.

### **Actions**
1. Arrêter le DC propriétaire du rôle.  
2. Ouvrir **Active Directory Domains and Trusts**.  
3. Tenter d’ajouter un nouveau domaine à la forêt.

### **Observations**
- L’ajout d’un domaine échoue.
- Un message d’erreur indique l’impossibilité de contacter le Domain Naming Master.

### **Explication**
Le Domain Naming Master est le seul capable d’ajouter ou supprimer :
- des **domaines** dans la forêt,
- des **application partitions**.

Sans ce rôle, la structure de la forêt ne peut plus évoluer.

---

## 3. RID Master

### **Scénario**
Le DC détenant le rôle **RID Master** est éteint.

### **Actions**
1. Éteindre le contrôleur possédant le rôle.  
2. Tenter de créer 10 nouveaux utilisateurs dans **Active Directory Users and Computers**.

### **Observations**
- La création d’utilisateurs peut échouer après un certain nombre.  
- Message indiquant un problème d’obtention d’un nouveau pool RID.

### **Explication**
Chaque DC utilise un **pool de RID** pour générer les SID des objets.  
Quand son pool est épuisé, il doit en demander un nouveau au RID Master.  
Si le RID Master est indisponible :
- les créations d’objets finissent par échouer.

---

## 4. PDC Emulator

### **Scénario**
Le DC détenant le rôle **PDC Emulator** est éteint.

### **Actions**
1. Arrêter le DC possédant ce rôle.  
2. Tenter de modifier le mot de passe d’un utilisateur.  
3. Vérifier la propagation du changement.

### **Observations**
- Le changement de mot de passe peut échouer ou ne pas être reconnu immédiatement.  
- Certains clients peuvent indiquer des erreurs d’authentification.

### **Explication**
Le rôle PDC Emulator est responsable de :
- la synchronisation des mots de passe,
- la gestion de l’authentification prioritaire,
- la synchronisation du temps dans tout le domaine.

S’il est hors ligne : propagation lente ou erreurs d’authentification.

---

## 5. Infrastructure Master

### **Scénario**
Le DC détenant le rôle **Infrastructure Master** est éteint.

### **Actions**
1. Éteindre le DC possédant ce rôle.  
2. Déplacer un utilisateur d’un domaine A vers un domaine B.  
3. Vérifier les références croisées via **ADSI Edit**.

### **Observations**
- Certaines références inter-domaines ne sont pas mises à jour immédiatement.  
- Les attributs faisant référence à un objet déplacé peuvent être incorrects.

### **Explication**
L’Infrastructure Master s'occupe de maintenir les **références inter-domaines**.  
Si ce rôle est absent, la mise à jour de ces références ne se fait plus.

---

# Failover – Transfert de rôles FSMO

Ci-dessous, les étapes pour transférer des rôles FSMO vers un second contrôleur :

### Méthode 1 : GUI (MMC)
1. Ouvrir la console correspondant au rôle :  
   - **Schema Master** : Schema Admin MMC  
   - **Domain Naming Master** : Domains and Trusts  
   - **RID / PDC / Infrastructure** : Users and Computers  
2. Clic droit → *Operations Masters*.  
3. Cliquer sur **Change** pour transférer le rôle.

### Méthode 2 : PowerShell
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole SchemaMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole DomainNamingMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole RIDMaster
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole PDCEmulator
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole InfrastructureMaster
