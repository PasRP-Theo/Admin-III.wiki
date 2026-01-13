## Group
- Liam Gérard  
- Théo Mertens  
- Edward Gay  
- Barish Oczelik  

Use of AI for formatting the wiki and translation.

## Introduction and Scope

This manual details the architecture implemented as well as the administrative methods for:

- A Proxmox cluster composed of two nodes
- Network separation for administration, VM migrations, and SAN storage access
- A pfSense firewall ensuring protection of the virtual machine network
- A bastion host providing access from the management network

## Network Architecture
<img alt="image" src="https://github.com/user-attachments/assets/68c54f5d-1ce8-4a7d-b573-cbf849927ec7" />


### Overview

The infrastructure is based on two Proxmox hypervisors (hyps4163 and hyps4162) organized in a cluster. Four distinct network segments have been configured:

- **StuMgm**: dedicated management and administration network  
- **StuMig**: optimized channel for live migrations and inter-cluster traffic  
- **StuSAN**: storage backbone for virtual disk access  
- **VMStuNet**: virtual machine network, secured through pfSense  

The pfSense firewall ensures segmentation and enforcement of security policies. Administrative access is performed via a bastion server located in the management network.

## IP Addressing Plan

### StuMgm Network (Management)

| Device    | IP Address      |
|----------|-----------------|
| hyps4161 | 172.31.80.16    |
| hyps4162 | 172.31.80.116  |
| hyps4163 | 172.31.80.216   |
| jmps0001 | 172.31.80.116   |

### StuMig Network (Migration)

| Device    | IP Address     |
|----------|----------------|
| hyps4163 | 10.250.1.16    |
| hyps4162 | 10.250.1.116   |

### StuSAN Network (Storage)

| Device    | IP Address      |
|----------|-----------------|
| hyps4163 | 10.250.0.16     |
| hyps4162 | 10.250.0.116    |
| SAN      | 10.250.0.205    |

## Role Definitions

- **hyps4163 & hyps4162**: Proxmox VE nodes forming the cluster  
- **fwns4163**: pfSense firewall securing the VM network  
- **jmps0001**: Bastion server providing secure administrative access  
- **zucchini & mango**: Test virtual machines  

## Administration Procedures
### Linux bridges on the hypervisor 1601

<img width="1287" height="373" alt="image" src="https://github.com/user-attachments/assets/53dd7735-97de-4731-b11d-bebba6640275" />

### Linux bridge on the hypervisor 1602

<img width="1287" height="373" alt="image" src="https://github.com/user-attachments/assets/fdfef9fe-2c12-48eb-9f9c-0617c44e9061" />


### Proxmox Cluster Configuration

1. Go to `Datacenter > Cluster > Create cluster`
2. Copy the generated configuration information
3. Connect to the second hypervisor
4. Join the cluster using the copied configuration details

### Migration Network Configuration

1. Navigate to `Datacenter > Options > Migration Settings`
2. Type: `Secure`
3. Network: `10.250.1.16/24`
4. Verify the `vmbr1` IP addresses on each node

### SAN Storage Integration

#### Adding the iSCSI Target

1. `Datacenter > Storage > Add > iSCSI`
2. Portal: `10.250.0.204`
3. Enable for both nodes

<img alt="image" src="https://github.com/user-attachments/assets/a23a9356-84d3-436f-9e1c-c8bf16e6f7e0" />


#### Configuring the LVM Volume

1. `Datacenter > Storage > Add > LVM`
2. Select the detected iSCSI volume group
3. Name the pool: `vmdata`
4. Allowed content: `Disk image`, `Container`

<img alt="image" src="https://github.com/user-attachments/assets/bfbcf2a7-68d3-44b6-ab49-d646a9a2443c" />

#### Validation Proxmox Cluster

Pour valider notre cluster Proxmox avec SAN, nous avons vérifié la connectivité réseau entre les hyperviseurs, puis nous avons migré une VM d’un hyperviseur à l’autre vers le stockage partagé LVM (vmdata). La VM a continué à fonctionner normalement, ce qui confirme que le cluster, le SAN et les Linux bridges sont correctement configurés et que la migration live est opérationnelle.

<img alt="image" src="https://github.com/user-attachments/assets/9bed8e3d-a37a-476f-a6be-3ac49e5f8cb9" />


Migrer VM
Avant d'entamer toute migration, vous devez vous assurer que toutes les ressources locales, telles que les ISO montées (lecteurs CD/DVD) ou le transfert matériel local, sont détachées de la VM.

Migration à chaud (VM allumée) : ce mode offre une flexibilité maximale. Vous pouvez migrer une VM entre différents types de stockage et systèmes de fichiers pendant que la machine est en cours d’exécution.
Migration hors ligne (machine virtuelle éteinte) : ce mode est plus restrictif en matière de stockage. En règle générale, il est impossible de migrer une machine virtuelle entre des systèmes de fichiers de types différents (par exemple, ZFS vers LVM) si la machine est hors tension ; les systèmes de stockage doivent être compatibles pour que la migration réussisse.

San
iSCSI est un protocole qui connecte des serveurs à des ressources de stockage via un réseau TCP/IP, offrant un accès bloc de bas niveau aux disques distants.
Il permet à plusieurs hyperviseurs de traiter un numéro d'unité logique (LUN) en réseau comme s'il s'agissait d'un disque physique connecté localement.
Cet accès partagé est le fondement de notre cluster, permettant aux machines virtuelles de se déplacer entre les hôtes physiques sans déplacer leurs données.

LVM gère les partitions de stockage et crée des disques virtuels pour nos machines.
C'est comme NTFS, FAT32 ou ext4... (c'est un système de fichiers = FS)

En superposant LVM à notre connexion iSCSI et en la marquant comme « partagée », les deux nœuds Proxmox peuvent gérer simultanément le même volume de stockage.
Utilisez le disque iSCSI comme stockage de base :