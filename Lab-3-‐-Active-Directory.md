# Lab 3 - Active Directory

## Group

* Liam Gérard
* Baris Ozcelik
* Théo Mertens
* Edward Gay

Use of AI for formatting the wiki and translation.

---

## Introduction

This third laboratory will allow you to explore the Active Directory service by deploying a Windows Server 2025 domain controller and configuring a complete domain environment.

---

<img alt="Diagramme sans nom drawio" src="https://github.com/user-attachments/assets/9d2339aa-3747-4d8a-9b40-b82cae444f0a" />


## Prerequisites

### Storage Modification

As part of this lab, you will need storage space to place relatively large ISOs. We recommend that you:

* Empty the storage space previously created on the local disks of your hypervisors
* Remove the ZFS storage space on these two disks
* Create a new Directory-type storage:

  * By creating a directory on the hypervisor itself
  * Then, by creating a directory at the Datacenter level
  * **Warning**: Make sure to enable the “ISO image” content

### Windows Installation

For this lab, deploy **two virtual machines** with Windows Server 2025:

* One VM as **server** (domain controller)
* One VM as **client workstation**

**These two VMs must be in separate subnets.**

#### Important Points

* **Disk Space**: Do not allocate more than 50 GB of virtual disk
* **Virtio Drivers**: Required if you attach virtio hardware

  * Driver ISO: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso


---

## Domain Configuration

### Domain Controller Preparation (DC01)

1. **Rename the server** (e.g., `DC01`)
<img width="467" height="221" alt="image" src="https://github.com/user-attachments/assets/cc64183b-b6b4-4d2f-8fe0-89fa0536c4c6" />

2. **Set the time zone**: Brussels
3. **Configure a static IP**:

   * IP: `10.16.0.10`
   * Subnet mask: according to plan
   * DNS: `10.16.0.10` (self)

<img width="459" height="597" alt="image" src="https://github.com/user-attachments/assets/644badef-8c15-46d8-ae68-60ad7e39e54b" />


### Role Installation

Install these roles:

* **Active Directory Domain Services (AD DS)**
* **DNS Server**
* **DHCP Server**
* **File Sharing**

<img width="741" height="494" alt="image" src="https://github.com/user-attachments/assets/3f041490-3484-4db2-96d7-3492553881cd" />


#### Procedure

1. Open **Server Manager**
2. Go to **Manage > Add Roles and Features**
3. Install the above roles

### Domain Controller Promotion

1. Promote the server to Domain Controller

<img width="729" height="485" alt="image" src="https://github.com/user-attachments/assets/b7280d0e-d042-4289-aea0-beba41db8cc0" />


2. Use a domain name in `.lab` (e.g. `example.lab`)

<img width="713" height="499" alt="image" src="https://github.com/user-attachments/assets/f062c772-45d7-4f0c-8acd-bae045a4353c" />

3. Restart the server

<img width="567" height="465" alt="image" src="https://github.com/user-attachments/assets/62bbc364-4f36-4f9b-9157-907da12019ce" />

### Post-Installation Verification

Run in Command Prompt:

```
dcdiag
```

<img width="924" height="606" alt="Capture d’écran du 2025-12-01 22-32-49" src="https://github.com/user-attachments/assets/6b930d92-4e56-488c-8bf9-575938d8588b" />

```
dcdiag /test:DNS
```

<img width="656" height="493" alt="image" src="https://github.com/user-attachments/assets/27d1083c-f645-4b6a-869a-0ba4cede7c6c" />


Explore DNS and DHCP consoles.

---

## AD Management with ADUC

Open **Active Directory Users and Computers (ADUC)** in the **Tools** menu.

### Creating Organizational Units (OUs)

Create these OUs:

* `users`
* `groups`
* `computers`

<img width="190" height="166" alt="image" src="https://github.com/user-attachments/assets/34bc8a27-d8bc-41ee-9d2f-9ae26c60723f" />

### Creating Users and Groups

1. Create a **user** with your name in `users`
2. Create a **group** named `students` in `groups`
3. Add your user to the `students` group

<img width="606" height="518" alt="Capture d’écran du 2025-12-01 23-24-21" src="https://github.com/user-attachments/assets/12f7fbe8-f828-44a9-bf10-2192a53857a1" />

---

## Client Workstation Configuration

### Domain Join

1. Set the **AD server as DNS** on the client

<img width="463" height="600" alt="image" src="https://github.com/user-attachments/assets/34ab8575-719d-49e7-8221-66285d6023f8" />

2. Join the domain

Then:

3. Move the client machine into the `computers` OU

<img width="670" height="466" alt="image" src="https://github.com/user-attachments/assets/1f3f394d-cc53-438b-8f92-600a144cc559" />

<img width="670" height="466" alt="image" src="https://github.com/user-attachments/assets/7cd97c62-c378-4698-bc5a-00f6f2796262" />


4. Log in using the domain user

<img width="428" height="294" alt="Capture d’écran du 2025-12-02 00-34-13" src="https://github.com/user-attachments/assets/3345787f-1255-4c7e-bdf1-4c90d1fb14aa" />

<img width="265" height="141" alt="Capture d’écran du 2025-12-02 00-34-24" src="https://github.com/user-attachments/assets/8064e3c9-46f2-48bd-b5b5-396c9324b899" />

---

## Domain Management with GPOs

Implement Group Policy Objects for:

### 1. NTP Configuration

Configure network time synchronization.

### 2. Password Complexity Policy

Define password requirements: minimum length, complexity, etc.

### 3. RDP Authorization

Allow Remote Desktop access for the `students` group.

---

## Questions

### 1. What does “FSMO” stand for?

**FSMO = Flexible Single Master Operations**

Some AD operations must be done by **one unique Domain Controller** to avoid conflicts. These are called **FSMO roles**.

**Forest-level roles:**

1. **Schema Master**
2. **Domain Naming Master**

**Domain-level roles:**
3. **RID Master**
4. **PDC Emulator**
5. **Infrastructure Master**

---

### 2. What is a GPO?

A **Group Policy Object (GPO)** is a set of rules applied automatically to users and computers in a domain.

#### Uses:

* Security policies
* System configuration
* User experience customization
* Access control (e.g., RDP)

#### Application levels:

* Site
* Domain
* OU

---

### 3. Security Group vs Distribution Group + Scopes

#### Security Groups

* Grant permissions
* Can also be used for email

#### Distribution Groups

* **Email only**
* Cannot grant permissions

---

### Scopes of Security Groups

#### 1. Domain Local Group (DLG)

* Can contain: anyone from forest
* Permissions: local domain only

#### 2. Global Group (GG)

* Can contain: users from same domain
* Permissions: any domain

#### 3. Universal Group (UG)

* Can contain: anyone
* Permissions: any domain
* Heavy replication traffic

---

### Best Practice: **A-G-DL-P**

1. **A**ccounts → **G**lobal Groups
2. Global Groups → **DL**Gs
3. DLGs → **P**ermissions

---

## Addressing Plan

| Equipment          | IP Address                       |
| ------------------ | -------------------------------- |
| DC01               | 10.21.0.216                     |
| DNS (on DC01)      | 10.21.0.216                      |
| Client Workstation | DHCP or static in another subnet |

---

## Topology Summary

* 1 Windows Server 2025 VM (DC01)
* 1 Windows client VM
* DC static IP: `10.21.0.101`
* Server and client on **separate subnets**
* Virtio drivers installed

Comment ajotuer une ou
<img width="591" height="373" alt="image" src="https://github.com/user-attachments/assets/3e58ab17-a468-40b1-97e0-584e44414d2b" />

ADD user
<img width="644" height="601" alt="image" src="https://github.com/user-attachments/assets/c839dce4-9e9b-4c89-887e-57da38fe7f56" />
<img width="605" height="364" alt="image" src="https://github.com/user-attachments/assets/f7e77f1a-e6f1-416b-af35-ee0f14737279" />
<img width="388" height="336" alt="image" src="https://github.com/user-attachments/assets/c793c95c-13b5-4463-b603-5f751b3f4cfe" />
<img width="385" height="332" alt="image" src="https://github.com/user-attachments/assets/ef17680d-4e23-45f3-9e92-e025e7ca5771" />
<img width="600" height="591" alt="image" src="https://github.com/user-attachments/assets/afc1dce5-ede2-4a1f-9db0-af3b3a0cd661" />

Ajouyer un domain controleur

L'ajout d'un deuxième contrôleur de domaine est essentiel pour la redondance. Voici les exigences clés pour garantir une intégration réussie :

Exigence d'adresse IP statique : un contrôleur de domaine doit toujours disposer d'une adresse IP statique . L'utilisation du protocole DHCP pour un contrôleur de domaine n'est pas prise en charge, car elle entraînerait des échecs de résolution DNS pour le reste du domaine.
Installation du rôle : Avant de promouvoir le serveur, vous devez installer le rôle Services de domaine Active Directory (AD DS) ainsi que les outils de gestion nécessaires via le Gestionnaire de serveur ou PowerShell.
Configuration DNS pour l'intégration : Lors de l'intégration à un domaine existant, la carte réseau du nouveau serveur doit pointer vers le contrôleur de domaine existant comme serveur DNS principal. Cela permet au nouveau serveur de localiser les enregistrements SRV du domaine et de contacter la forêt existante.
Contraintes de version (niveaux fonctionnels) : Pour ajouter un nouveau contrôleur de domaine, sa version de Windows Server doit être égale ou supérieure au niveau fonctionnel actuel de la forêt . Par exemple, si votre forêt est configurée au niveau fonctionnel « Windows Server 2025 », vous ne pouvez pas ajouter un contrôleur de domaine exécutant Windows Server 2022. En revanche, vous pouvez toujours ajouter une version plus récente à une forêt plus ancienne.
Conseil de pro : Après la promotion, n'oubliez pas de modifier les paramètres DNS du nouveau DC afin qu'il pointe vers lui-même (127.0.0.1) comme DNS principal et l'autre DC comme secondaire pour une résolution optimale.
