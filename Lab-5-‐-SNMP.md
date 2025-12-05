# Lab 5 — SNMP & Monitoring avec LibreNMS

## 1. Introduction

Ce laboratoire a pour objectif de mettre en pratique les notions liées à la supervision d’infrastructure.  
L’exercice consiste à installer un serveur **LibreNMS**, puis à ajouter vos deux hôtes **Proxmox** afin de surveiller leur activité via le protocole **SNMP**.

Ce document décrit :
- le déploiement complet de LibreNMS,
- la configuration des hôtes Proxmox,
- les concepts fondamentaux de SNMP (OID, MIB, community, SNMPv3, traps),
- les analyses Wireshark nécessaires,
- toutes les étapes permettant à un débutant de reproduire l’infrastructure.

---

## 2. Prérequis

### Infrastructure Proxmox
- Un cluster composé de **2 hôtes Proxmox** opérationnels.
- Capacité à déployer des machines virtuelles.
- Connexion Internet pour télécharger les paquets.

### Machine pour LibreNMS
- VM Linux (Ubuntu 22.04 conseillé)  
  - 2 vCPU  
  - 2–4 Go RAM  
  - 20 Go disque  
- Accès SSH  
- Connexion Internet

---

## 3. Déploiement de LibreNMS

Il existe plusieurs méthodes (packages, Docker, OVA).  
La méthode suivante utilise **Ubuntu 22.04 + installation officielle**.

---

### 3.1 Installation du système

Créer une VM dans Proxmox avec Ubuntu Server 22.04.  
Puis mettre à jour :

```bash
sudo apt update && sudo apt upgrade -y
````

---

### 3.2 Installation des dépendances

```bash
sudo apt install -y software-properties-common \
    mariadb-server mariadb-client \
    nginx-full \
    php php-cli php-fpm php-mysql php-curl php-gd php-xml php-mbstring \
    snmp snmpd fping git unzip
```

---

### 3.3 Configuration de MariaDB

```bash
sudo mysql -u root -p
```

Dans le shell SQL :

```sql
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'motdepasse';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

### 3.4 Installation de LibreNMS

```bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
sudo chown -R www-data:www-data /opt/librenms
```

---

### 3.5 Configuration Nginx

Créer le fichier `/etc/nginx/conf.d/librenms.conf` :

```nginx
server {
    listen 80;
    server_name _;

    root /opt/librenms/html;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php-fpm.sock;
        include fastcgi.conf;
    }
}
```

Redémarrer :

```bash
sudo systemctl restart nginx php-fpm
```

---

### 3.6 Configuration SNMP sur le serveur LibreNMS

```bash
sudo nano /etc/snmp/snmpd.conf
```

Modifier :

```bash
rocommunity public
sysLocation Salle d’infra
sysContact admin@example.com
```

Puis :

```bash
sudo systemctl restart snmpd
```

---

### 3.7 Accès à LibreNMS

Ouvrir dans un navigateur :

```
http://IP_DE_LA_VM
```

Compléter l’installation via l’interface.

---

## 4. Ajout des hôtes Proxmox à LibreNMS

---

### 4.1 Activer SNMP sur Proxmox

Sur chaque hôte :

```bash
apt install snmpd
```

Éditer `/etc/snmp/snmpd.conf` :

```bash
rocommunity public
agentAddress udp:161
```

Redémarrer :

```bash
systemctl restart snmpd
```

Tester depuis LibreNMS :

```bash
snmpwalk -v2c -c public IP_PROXMOX
```

---

### 4.2 Ajouter l’hôte dans LibreNMS

Dans l’interface web :

1. **Devices → Add Device**
2. Saisir :

   * Hostname/IP : IP du nœud Proxmox
   * SNMP version : v2c
   * Community : `public`
3. Sauvegarder

Répéter pour les deux hôtes.

---

## 5. Synthèse des concepts SNMP

### 5.1 OID et MIB

Une **OID** (Object Identifier) est une adresse numérique unique pointant vers une information supervisable, par ex. :

```
1.3.6.1.2.1.1.5.0
```

Une **MIB** (Management Information Base) est un fichier qui traduit les OID en noms lisibles et organise ces informations.
Elle permet de comprendre ce que représente chaque OID.

---

### 5.2 Community et authentification

SNMPv1/v2c utilise une **community string**, comparable à un mot de passe transmis en clair.

Types :

* `rocommunity` : lecture seule
* `rwcommunity` : lecture + écriture (à éviter)

Ce mécanisme est simple, mais peu sécurisé.

---

### 5.3 Avantages de SNMPv3

* **Authentification forte** (hash)
* **Chiffrement du trafic** (AES)
* **Contrôle d’accès avancé**

SNMPv3 est la version recommandée dans un environnement sécurisé.

---

### 5.4 SNMP Traps

Contrairement aux requêtes classiques (pull), un trap est **poussé** automatiquement par l’équipement.

Use cases :

* Perte de lien
* Surcharge CPU
* Défaillance matérielle

Ils permettent une détection quasi instantanée.

---

## 6. Analyse Wireshark (à compléter avec captures)

Captures recommandées :

### 1. Requête SNMPv2c

* Montrer la community en clair
* Identifier l’OID interrogée
* Commenter la structure PDU

### 2. Requête SNMPv3

* Montrer le trafic chiffré
* Comparer avec v2c

### 3. Trap SNMP

* Montrer l’absence d’interrogation préalable
* Identifier le type de trap

---

## 7. Documentation de l’infrastructure

Inclure :

* Schéma Proxmox + VM LibreNMS
* Ports utilisés :

  * 161/UDP (SNMP)
  * 162/UDP (Traps)
  * 80/443 (Web LibreNMS)
* Étapes de déploiement
* Configuration SNMP
* Vérifications (`snmpwalk`)