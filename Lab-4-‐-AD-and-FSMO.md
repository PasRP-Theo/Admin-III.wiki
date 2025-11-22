# Administration Réseau - Travaux Pratiques : Active Directory FSMO

Ce wiki documente le **quatrième laboratoire** pratique visant à explorer le service **Active Directory (AD)** et les concepts liés aux rôles **FSMO** (Flexible Single Master Operation).

---

## 1. Préparation du Laboratoire

### Prérequis

Avant de commencer les manipulations, une lecture des ressources suivantes est essentielle pour comprendre le rôle d'un contrôleur de domaine et l'importance des rôles FSMO :

* Qu'est-ce qu'un contrôleur de domaine (Malwarebyte)
* Les 5 rôles FSMO dans Active Directory (Varonis)
* Rôles FSMO Active Directory dans Windows (Microsoft)

### Déploiement : Second Contrôleur de Domaine (DC)

Ce laboratoire nécessite la présence d'au moins **deux contrôleurs de domaine (DC)** et de **deux domaines distincts** au sein de votre forêt Active Directory.

* Déployez et promouvez un **second serveur** comme DC.
* Assurez-vous d'avoir **deux domaines différents** dans la forêt pour les manipulations inter-domaines.

---

## 2. Scénarios de Défaillance des Rôles FSMO

Les scénarios suivants consistent à simuler la **défaillance** du contrôleur de domaine (DC) détenant un rôle FSMO spécifique et à observer l'impact sur les opérations courantes d'AD.

### 2.1. Schema Master (Maître de Schéma)

| Scénario | Le DC qui détient le rôle **Schema Master** est éteint. |
| :--- | :--- |
| Actions | 1. Éteindre le DC détenteur du rôle. <br> 2. Tenter d'ajouter un nouvel attribut au schéma AD via **ADSI Edit**. |
| Observations | (À compléter : Qu'avez-vous vu ?) |
| Question (Pourquoi l'échec ?) | (À compléter : Pourquoi les modifications de schéma ne peuvent-elles pas être faites ?) |
| Résultats Détaillés | (À compléter : Étapes et résultats observés.) |

### 2.2. Domain Naming Master (Maître d'attribution des Noms de Domaines)

| Scénario | Le DC qui détient le rôle **Domain Naming Master** est éteint. |
| :--- | :--- |
| Actions | 1. Éteindre le DC détenteur du rôle. <br> 2. Tenter d'ajouter un **nouveau domaine** à la forêt en utilisant l'outil **Domaines et approbations Active Directory**. |
| Observations | (À compléter : Qu'avez-vous vu ?) |
| Question (Pourquoi l'échec ?) | (À compléter : Pourquoi la création du nouveau domaine échoue-t-elle ?) |
| Résultats Détaillés | (À compléter : Étapes et résultats observés.) |

### 2.3. RID Master (Maître d'attribution des RID)

| Scénario | Le DC qui détient le rôle **RID Master** est éteint. |
| :--- | :--- |
| Actions | 1. Éteindre le DC détenteur du rôle. <br> 2. Tenter de créer **dix nouveaux utilisateurs** via l'outil **Utilisateurs et ordinateurs Active Directory**. |
| Observations | (À compléter : Qu'avez-vous vu ?) |
| Question (Pourquoi l'échec ?) | (À compléter : Pourquoi la création des nouveaux utilisateurs pourrait-elle échouer ?) |
| Résultats Détaillés | (À compléter : Étapes et résultats observés.) |

### 2.4. PDC Emulator (Émulateur PDC)

| Scénario | Le DC qui détient le rôle **PDC Emulator** est éteint. |
| :--- | :--- |
| Actions | 1. Éteindre le DC détenteur du rôle. <br> 2. Tenter de changer le **mot de passe** d'un utilisateur et vérifier la propagation du changement. |
| Observations | (À compléter : Qu'avez-vous vu ?) |
| Question (Pourquoi l'échec ?) | (À compléter : Pourquoi les changements de mot de passe pourraient-ils échouer ?) |
| Résultats Détaillés | (À compléter : Étapes et résultats observés.) |

### 2.5. Infrastructure Master (Maître d'Infrastructure)

| Scénario | Le DC qui détient le rôle **Infrastructure Master** est éteint. |
| :--- | :--- |
| Actions | 1. Éteindre le DC détenteur du rôle. <br> 2. Déplacer un objet (par exemple, un utilisateur) entre **deux domaines différents** de la forêt. <br> 3. Vérifier les références aux objets déplacés via **ADSI Edit**. |
| Observations | (À compléter : Qu'avez-vous vu ?) |
| Question (Pourquoi l'échec ?) | (À compléter : Pourquoi les références aux objets déplacés pourraient-elles ne pas être mises à jour correctement ?) |
| Résultats Détaillés | (À compléter : Étapes et résultats observés.) |

---

## 3. Transfert de Rôles FSMO (Failover)

Cette section documente le processus de **transfert** de deux rôles FSMO vers le Second Contrôleur de Domaine (DC).

### Rôles choisis pour le transfert

* Rôle 1 : **(À compléter)**
* Rôle 2 : **(À compléter)**

### Procédure : Transfert des Rôles FSMO

Le transfert est la méthode recommandée lorsque l'ancien détenteur du rôle est **opérationnel**.

#### Méthode PowerShell

1.  Ouvrez une session **PowerShell** en tant qu'administrateur sur le DC cible.
2.  Utilisez la cmdlet `Move-ADDirectoryServerOperationMasterRole` :

    ```powershell
    Move-ADDirectoryServerOperationMasterRole -Identity "NomDuNouveauDC" -OperationMasterRole SchemaMaster, InfrastructureMaster
    ```

    * **Remplacez** `"NomDuNouveauDC"` par le nom réel du serveur.
    * **Spécifiez** uniquement les rôles à transférer.

| Rôle FSMO | Index Numérique |
| :--- | :--- |
| **PDCEmulator** | 0 |
| **RIDMaster** | 1 |
| **DomainNamingMaster** | 2 |
| **SchemaMaster** | 3 |
| **InfrastructureMaster** | 4 |

3.  **Validation :** Vérifiez que les rôles ont été transférés en exécutant :

    ```powershell
    netdom query fsmo
    ```

**Documentation des étapes et résultats :**

* (À compléter : Étapes détaillées et résultats du transfert des deux rôles choisis.)

---

## 4. Questions de Synthèse

### 1. Quels sont les impacts du crash de chaque rôle FSMO ?

| Rôle FSMO | Impact en cas de crash/défaillance du DC détenteur |
| :--- | :--- |
| **Schema Master** | Impossible de modifier le Schéma AD dans toute la forêt. |
| **Domain Naming Master** | Impossible d'ajouter ou de supprimer des domaines dans la forêt. |
| **RID Master** | Blocage de la création de nouveaux objets sur tous les DC du domaine une fois qu'ils ont épuisé leur pool de RID. |
| **PDC Emulator** | Problèmes de synchronisation de l'heure, retards dans la réplication des changements de mot de passe, problèmes d'authentification pour certaines applications. |
| **Infrastructure Master** | Références inter-domaines incorrectes (tombstones ne sont pas nettoyées correctement). |

### 2. Quelles stratégies minimisent les impacts des pannes FSMO ?

* **Haute Disponibilité du DC :** Assurer que les DC détenant des rôles critiques (PDC Emulator, RID Master) sont hautement disponibles.
* **Surveillance (Monitoring) :** Mettre en place une surveillance pour détecter rapidement la défaillance d'un DC détenteur de rôle FSMO.
* **Séparation des Rôles :** Le PDC Emulator et le RID Master sont souvent conservés ensemble. L'Infrastructure Master doit être surveillé s'il est aussi un Catalogue Global.
* **Procédures d'Urgence :** Avoir des procédures de **saisie (seizure)** de rôle claires et testées, à exécuter en cas de défaillance non récupérable.

---

## 5. Livrables

Ce wiki, une fois complété, doit être documenté sur votre dépôt Github. La procédure pour les professionnels IT est détaillée ci-dessous.

### Procédure : Transfert/Saisie des Rôles FSMO (pour Professionnels IT)

#### 5.1. Vérification des Rôles Actuels

```powershell
netdom query fsmo