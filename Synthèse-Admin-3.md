Hyperviseur:

Un hyperviseur est un logiciel ou firmware qui permet de créer, gérer et exécuter des machines virtuelles sur un ordinateur physique (hôte).
Ses fonctions principales sont :

-isolation: veille à ce que chaque machine virtuelle fonctionne de manière indépendante.

-Gestion des ressources: il contrôle et alloue les ressources matérielles de l'hôte (CPU,RAM,...) aux différentes machines virtuelles.


Il existe deux types d'hyperviseurs qui se distinguent principalement par leur relation avec le matériel physique.

Hyperviseur Type 1 (bare-metal)auss:

-S'installe directement sur le hardware sans OS hôte

-Accès direct au CPU, RAM, stockage,... ce qui permet d'optimiser l'efficacité des VM.

Exemples d'hyperviseurs de Type 1(bare-metal):

-proxmox

-vmware ESXI

-KVM


Hyperviseur Hosted


VirtIO

Dans un hyperviseur, même si on alloue des ressources physiques (CPU, RAM, stockage,...) à une machine virtuelle, celle-ci ne voit jamais le matériel réel. Elle voit uniquement du matériel présenté par l'hyperviseur.

Pour accéder correctement à ce matériel virtuel, en particulier au contrôleur de disque et à la carte réseau, VirtIO windows a besoin de drivers verlio car ce matériel n'existe pas dans le monde réel et n'est donc pas supporté nativement.

Contrairement à un PC physique ou windows reconnait automatiquement les disques Sata ou NVMe dans une VM, les disques VirtIo ne sont pas reconnus par défaut. Il faut donc installer les drivers VirtIO pour que windows puisse accéder au disque virtuel.



File storage

Stockage en mode fichier:

Le file storage consiste a stocker les données sous forme de dossiers et de fichiers, accessibles via un système de fichiers distants.
On y accède au travers de protocoles de partage de fichiers comme (SMB/CIFS pour Windows, NFS pour Linux ou encore SMB pour MacOS)
Ce type de stockage est typiquement utilisé sur les NAS (mais aussi sur les serveurs Windows, Linux, MacOS,...) car il est idéal pour stocker des fichiers photos, vidéos, PDF, ...


Stockage en mode bloc

Le bloc storage consiste à fournir à un serveur un volume brut (un disque vierge non formaté) accessible à distance comme si il s'agissait d'un disque normal.
Serveur SAN --> fournit un disque --> hyperviseur/serveur --> VM/Services

Le système client (l'hyperviseur/serveur) doit alors:

-initialiser le disque

-créer les partitions

-formater les partitions

-monter le système de fichier


Ce stockage utilise des protocoles comme ISCSI, Fibre Channel. Il est principalement utilisé par des serveurs ou des hyperviseurs (proxmox, VMware, Hyper V)

Volume

Un volume est un espace de stockage logique, créé à partir d'un ou de plusieurs disques physiques (HDD, SSD, NVMe).

Une fois créé il est indépendant de la façon dont les disques sont organisés.

Un volume peut être agrandi: on peut augmenter sa taille facilement alors qu'un disque physique est limité à sa taille réelle

Un volume peut être attribué à n'importe quel serveur. Contrairement à un disque physique.




SAN

Un SAN (Storage Area Network) est un réseau séparé, indépendant du LAN, conçu pour fournir du stockage en mode bloc via des protocoles comme Fibre Channel ou ISCSI.
Il est composé de baies de stockage contenant des disques (HDD, SSD, NVMe) regroupés dans des pools (souvent protégés par du raid)
Les volumes sont créés à partir de ces pools. Lorsque l'on donne la permission au serveur d'accéder à un volume, il devient une LU (Logical Unit) et reçoit un LU Number permettant de l'identifier dans la baie.



ISCSI(Internal Small Computer Interface) est un protocole de stockage en réseau basé sur TCP/IP. Il permet à un ordinateur d'accéder à des périphériques de stockage distants (appelés targets) comme si ils étaient connectés localement.
Il est souvent utilisé dans les environnements de virtualisation ou de datacenter pour centraliser le stockage et permettre un accès partagé entre plusieurs serveurs

Linux Bridge

Un linux bridge est un logiciel intégré au noyau linux qui émule le comportement d'un switch ethernet
Il fonctionne sur un ordinateur sous linux et doit rester allumé en permanence si l'on veut que les machines connectées puissent communiquer entre elles sur le même LAN. Le linux bridge permet de relier plusieurs interfaces réseau qu'elles soient physiques ou logiques. La grande différence avec un switch physique est que :

-Il nécessite aucune câble

-Il peut relier des interfaces virtuelles


LVM

Le logical volume manager (LVM) est un système de gestion de stockage intégré à linux qui rend le stockage flexible et modulable
Les disques physiques (physical volumes - PV) peuvent être regroupés dans un volume group qui est un regroupement de plusieurs disques physiques pour former un plus grand espace de stockage unique. 


